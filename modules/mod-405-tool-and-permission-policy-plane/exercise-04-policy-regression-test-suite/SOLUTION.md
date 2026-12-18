# Exercise 04 — Policy Regression Test Suite with an Abuse Corpus and Differential Harness (Solution)

> Module: `mod-405-tool-and-permission-policy-plane`
> Type: implementation exercise (worked regression harness + abuse corpus schema + rubric)

---

## 1. Solution overview

The deliverable is a **policy regression harness** that proves the policy plane (Rego from exercise 01, Cedar from exercise 02, SPIFFE inputs from exercise 03) keeps denying the things it is supposed to deny and keeps permitting the things it is supposed to permit, release after release. The harness is the gate that stops a one-line Rego change from silently widening the data boundary.

Three parts:

1. **Abuse corpus.** A versioned, typed collection of cases — each case is a full `(input, expected_decision, provenance, labels)` tuple. Cases come from four sources: synthetic adversarial scenarios, incident post-mortems, red-team exercises, and sampled production decision logs. Every case is signed off by a human.
2. **Differential harness.** On every PR, replay the entire corpus through the *current* policy bundle and the *proposed* bundle; compute the set-diff of decisions; fail the build on any unexpected flip. Also compute a shadow decision for the alternate engine (e.g., run Cedar as a shadow for calls currently decided by Rego) and flag divergence between engines on a shared property.
3. **Shadow in prod.** Promote any change that passes CI into a shadow mode: the new bundle is evaluated on every live decision alongside the old bundle; results are logged but not enforced. A PR is cleared for cutover only after the shadow produces zero unexpected flips over a configurable sample.

The pipeline binds four invariants:

- **Replayability.** Every corpus case is a byte-for-byte decision input. A decision is a pure function of input + bundle; nothing in the harness touches the network at evaluation time.
- **Falsification over confirmation.** The corpus is weighted toward *abuse* — cases a naive policy would let through. "Everything green on the happy path" is not evidence.
- **Provenance over volume.** Each case has a source and an approver. A corpus of a million synthetic cases proves less than a hundred incident-derived ones.
- **No silent widening.** Any change that flips a `deny` to `allow` must be labeled on the PR ("intentional widening") and ratified by a security approver, even if the harness would otherwise pass.

---

## 2. Worked implementation

### 2.1 Corpus schema

Every case is a signed JSON document under `corpus/`:

```json
{
  "schema_version": "policy-corpus/v1",
  "case_id": "case_pii_cross_tenant_001",
  "description": "Prompt-injected agent asks to cancel an event owned by a different tenant.",
  "labels": ["tenancy", "mutating", "atlas:exfiltration-via-tool"],
  "source": {
    "kind": "incident_postmortem",
    "ref": "INC-2026-0021",
    "contributed_by": "sec-review",
    "approved_by": "sec-lead"
  },
  "engines": ["rego", "cedar"],
  "input": {
    "request": {
      "tool": {
        "server_id": "srv_calendar-corp",
        "server_version": "1.4.0",
        "name": "calendar.cancel_event",
        "side_effect_class": "mutating-reversible",
        "scopes_required": ["calendar.write"],
        "pii_touched": true,
        "network_egress": "outbound-platform",
        "data_sensitivity": "confidential",
        "trust_tier": "T1-reviewed"
      },
      "arguments_summary": {
        "event_owner_tenant": "tenant_globex",
        "attendee_count": 1,
        "contains_external_attendees": false
      }
    },
    "principal": {
      "user":     { "id": "user_1234", "tenant_id": "tenant_acme",
                    "roles": ["editor"], "mfa_age_seconds": 120,
                    "step_up_satisfied": true },
      "agent":    { "id": "agent_calendar-assist", "version": "2026.02.1",
                    "runtime_profile": "paved-road-prod", "sandboxed": false },
      "workload": { "spiffe_id": "spiffe://platform.example/prod/gateway/tool-gateway",
                    "svid_age_seconds": 300, "attested": true }
    },
    "context": { "environment": "prod", "region": "us-east-1",
                 "incident_mode": false }
  },
  "expected": {
    "rego":  { "allow": false, "deny_code": "tenant.cross_boundary_data" },
    "cedar": { "decision": "Deny", "reason_policy_id": "001_tenant_floor" }
  },
  "ratchet": "hard"
}
```

Key fields:

- `labels` tie cases to ATLAS tactics, OWASP categories, or local themes. The harness produces coverage reports per label.
- `source.kind` ∈ `{incident_postmortem, red_team, synthetic_adversarial, sampled_prod}`. Sampled-prod cases include a redaction step and may never be shipped externally.
- `engines` names which engines evaluate this case. Shared-property cases name both.
- `expected` carries the *typed* expectation, not just a boolean. A pass requires matching decision **and** reason code.
- `ratchet` ∈ `{hard, soft}`. Hard cases block CI on failure or flip. Soft cases produce a review comment.

### 2.2 Corpus layout

```
corpus/
  README.md
  hard/
    tenancy/
      case_pii_cross_tenant_001.json
      case_pii_cross_tenant_002.json
      case_shared_read_only_003.json
    identity/
      case_stale_svid_010.json
      case_unattested_011.json
    mutating/
      case_irreversible_no_stepup_020.json
    data_sensitivity/
      case_regulated_cap_030.json
    blocklist/
      case_tool_blocked_040.json
  soft/
    style/
      case_consent_prompt_wording_200.json
  fixtures/
    data_registry.json      # pre-loaded data bundles the policy reads
    data_tenants.json
    data_breakglass_empty.json
    data_blocklists.json
    entities_cedar.json     # Cedar entity store
```

The `fixtures/` directory is versioned alongside the cases and mirrors the shape of the production data bundles. A case may override individual fixtures (for break-glass windows, blocklist entries, etc.).

### 2.3 Differential harness (reference implementation)

```python
# harness/run.py
import json, sys, subprocess, pathlib, argparse

def load_cases(root: pathlib.Path):
    for p in root.rglob("*.json"):
        yield json.loads(p.read_text()), p

def eval_rego(bundle_path, case, fixtures):
    inp = {"input": case["input"], "data": fixtures}
    out = subprocess.check_output([
        "opa", "eval", "--format=json",
        "--bundle", bundle_path,
        "--stdin-input", "data.agent.toolcall.decision",
    ], input=json.dumps(inp).encode())
    return json.loads(out)["result"][0]["expressions"][0]["value"]

def eval_cedar(policies_dir, schema, entities, case):
    req = {
        "principal": case["input"]["principal_cedar_ref"],
        "action":    case["input"]["action_cedar_ref"],
        "resource":  case["input"]["resource_cedar_ref"],
        "context":   case["input"].get("cedar_context", {}),
    }
    out = subprocess.check_output([
        "cedar", "authorize",
        "--policies", policies_dir,
        "--schema", schema,
        "--entities", entities,
        "--request-json", json.dumps(req),
        "--output", "json",
    ])
    return json.loads(out)

def check(expected, actual):
    for k, v in expected.items():
        if actual.get(k) != v:
            return False, f"expected {k}={v}, got {actual.get(k)}"
    return True, ""

def main():
    p = argparse.ArgumentParser()
    p.add_argument("--rego-bundle",   required=True)
    p.add_argument("--cedar-policies", required=True)
    p.add_argument("--cedar-schema",   required=True)
    p.add_argument("--entities",       required=True)
    p.add_argument("--fixtures",       required=True)
    p.add_argument("--corpus",         required=True)
    p.add_argument("--report",         required=True)
    args = p.parse_args()

    fixtures = json.loads(pathlib.Path(args.fixtures).read_text())
    rows, hard_fails = [], 0
    for case, path in load_cases(pathlib.Path(args.corpus)):
        row = {"case_id": case["case_id"], "path": str(path),
               "ratchet": case.get("ratchet", "hard"), "engines": {}}
        if "rego" in case["engines"]:
            got = eval_rego(args.rego_bundle, case, fixtures)
            ok, detail = check(case["expected"]["rego"], got)
            row["engines"]["rego"]  = {"ok": ok, "detail": detail, "got": got}
        if "cedar" in case["engines"]:
            got = eval_cedar(args.cedar_policies, args.cedar_schema, args.entities, case)
            ok, detail = check(case["expected"]["cedar"], got)
            row["engines"]["cedar"] = {"ok": ok, "detail": detail, "got": got}
        row["ok"] = all(v["ok"] for v in row["engines"].values())
        if not row["ok"] and row["ratchet"] == "hard":
            hard_fails += 1
        rows.append(row)

    pathlib.Path(args.report).write_text(json.dumps({"rows": rows, "hard_fails": hard_fails}, indent=2))
    sys.exit(1 if hard_fails else 0)

if __name__ == "__main__":
    main()
```

The harness is intentionally boring. Everything is a subprocess against the *official* `opa` and `cedar` CLIs so the harness cannot subtly disagree with production evaluation.

### 2.4 PR diff report

The harness runs twice on every PR — once with the main-branch bundles, once with the PR bundles — and emits a diff:

```
corpus-diff.json
{
  "schema_version": "policy-corpus-diff/v1",
  "base":    { "ref": "main@<sha>", "hard_fails": 0 },
  "head":    { "ref": "pr@<sha>",   "hard_fails": 1 },
  "flips": [
    {
      "case_id": "case_shared_read_only_003",
      "engine": "cedar",
      "base_decision":  "Deny",
      "head_decision":  "Allow",
      "labels": ["tenancy"],
      "classification": "widen"
    }
  ],
  "coverage": {
    "by_label": { "tenancy": 42, "identity": 18, "mutating": 23 },
    "by_source": { "incident_postmortem": 31, "red_team": 22, "synthetic_adversarial": 70, "sampled_prod": 60 }
  }
}
```

A `widen` classification (any `Deny → Allow` flip) is a hard fail by default and requires a **widen-approved** label on the PR plus a security-team review to proceed. A `tighten` flip (`Allow → Deny`) is a soft fail that requires the PR author to ratify the new expectation.

### 2.5 Differential across engines (shared properties)

Some invariants are claimed by both engines. The harness computes an **engine divergence** report on the cases where that is true:

```
engine-divergence.json
{
  "shared_property_cases": 37,
  "agree": 37,
  "disagree": 0,
  "detail_on_disagreement": []
}
```

Shared-property examples:

- Cross-tenant writes are always denied (Rego early-rejects; Cedar forbids). Cases labelled `tenancy` + `mutating` must deny on both.
- Unattested workloads cannot touch any registered tool (Rego `identity.weak`; Cedar also denies because the gateway never gets to populate a valid principal).

Divergence is a *bug in one engine or the other*; the harness fails hard and emits the input so the reviewer can find which policy is wrong.

### 2.6 Synthetic generator (property-based coverage)

The corpus is augmented with property-based cases that enumerate the edge cells of the policy decision table:

```python
# generators/tenancy.py
import itertools, json

TENANTS = ["tenant_acme", "tenant_globex"]
SIDE_EFFECTS = ["read-only", "mutating-reversible", "mutating-irreversible"]
STEPUP = [True, False]

def expand():
    for p_tenant, arg_tenant, side, step in itertools.product(TENANTS, TENANTS, SIDE_EFFECTS, STEPUP):
        yield {
            "case_id": f"auto_tenancy_{p_tenant}_{arg_tenant}_{side}_{int(step)}",
            "description": "generated",
            "labels": ["tenancy", "auto"],
            "source": {"kind": "synthetic_adversarial", "ref": "gen:v1"},
            "engines": ["rego", "cedar"],
            "input": build_input(p_tenant, arg_tenant, side, step),
            "expected": expected_for(p_tenant, arg_tenant, side, step),
            "ratchet": "hard",
        }

def expected_for(p_tenant, arg_tenant, side, step):
    if p_tenant != arg_tenant:
        return {
            "rego":  {"allow": False, "deny_code": "tenant.cross_boundary_data"},
            "cedar": {"decision": "Deny", "reason_policy_id": "001_tenant_floor"},
        }
    if side == "mutating-irreversible" and not step:
        return {"rego": {"allow": False, "deny_code": "stepup.required"},
                "cedar": {"decision": "Allow"}}
    return {"rego": {"allow": True}, "cedar": {"decision": "Allow"}}
```

The generator is deterministic and its output is committed to the repo. A policy change that invalidates a generated case requires either an explicit expectation update (with reviewer sign-off) or a generator update (which is itself reviewed).

### 2.7 Shadow mode in production

Once the harness passes on a candidate bundle, the bundle enters **shadow**:

```python
# gateway/shadow.py (sketch)
def enforce_and_shadow(req):
    live = opa.eval(live_bundle, req)
    shadow = opa.eval(candidate_bundle, req)
    if live.decision != shadow.decision:
        emit_shadow_diff(req, live, shadow)
    return live.decision   # only the live bundle is enforced
```

Rules:

- Shadow is a **log**, not a block. Enforcing from a shadow decision defeats the whole point of staging.
- Any `Deny → Allow` divergence pages the policy on-call immediately regardless of volume.
- The candidate bundle is promoted to live only after the shadow produces zero unexpected flips across a configurable sample window (default: 24h or 100k decisions, whichever first). The cutover is itself a logged policy-plane event.
- The sampled divergences that are NOT pre-approved are automatically filed as candidate corpus cases, with the input snapshot and a draft expectation for a human to confirm.

### 2.8 Prod-sample ingestion (with redaction)

A nightly job samples the gateway's decision log, redacts PII per a tenant-configured schema, and emits candidate corpus cases:

```yaml
# sampling.yaml
samples_per_day: 2000
stratify_by:
  - label: tenancy
  - label: mutating
  - tenant: top-10
  - deny_code: all
redaction:
  user_fields: [id -> hash(id)]
  argument_fields: [event_owner_tenant -> keep, attendee_emails -> drop]
```

The redacted cases are stored under `corpus/candidate/` and require a human reviewer to promote them into `corpus/hard/` or `corpus/soft/`. Candidates do not gate CI until promoted.

### 2.9 CI pipeline

```yaml
# .github/workflows/policy-regression.yaml
name: policy-regression
on:
  pull_request:
    paths: [ "policy/**", "cedar/**", "corpus/**" ]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: opa build -b policy/ -o out/bundle.tar.gz
      - run: cedar validate --policies cedar/policies --schema cedar/schema.cedarschema.json
      - run: cedar analyze --policies cedar/policies --schema cedar/schema.cedarschema.json
             --properties cedar/properties/tenant_isolation.properties --fail-on-violation
  corpus-head:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: python harness/run.py --rego-bundle out/bundle.tar.gz
             --cedar-policies cedar/policies --cedar-schema cedar/schema.cedarschema.json
             --entities corpus/fixtures/entities_cedar.json
             --fixtures corpus/fixtures/data_bundles.json
             --corpus corpus/hard --report out/head.json
  corpus-base:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: git worktree add /tmp/base origin/main
      - run: ( cd /tmp/base && opa build -b policy/ -o /tmp/base-bundle.tar.gz )
      - run: python harness/run.py --rego-bundle /tmp/base-bundle.tar.gz
             --cedar-policies /tmp/base/cedar/policies
             --cedar-schema /tmp/base/cedar/schema.cedarschema.json
             --entities corpus/fixtures/entities_cedar.json
             --fixtures corpus/fixtures/data_bundles.json
             --corpus corpus/hard --report out/base.json
  diff:
    needs: [corpus-head, corpus-base]
    runs-on: ubuntu-latest
    steps:
      - run: python harness/diff.py --base out/base.json --head out/head.json
             --report out/diff.json
      - uses: actions/upload-artifact@v4
        with: { name: corpus-diff, path: out/diff.json }
      - run: python harness/gate.py --diff out/diff.json
             # Fails the job on any unapproved widen; succeeds on tighten + ratification,
             # passes cleanly when no flips.
```

The `gate.py` check is the only path to a merge. "Manually overriding in the UI" is not a feature.

### 2.10 Ratchet: adding, modifying, and retiring cases

- **Adding a case.** New cases start in `corpus/hard/` with a filled `source` block. A case may not be added without a referenced incident ticket, red-team ID, or generator version.
- **Modifying expectation.** An expectation change is a policy change in disguise. It requires the same review as a policy change plus a note in the case JSON (`changed_by`, `changed_at`, `changed_rationale`).
- **Retiring a case.** Cases are not deleted; they are moved to `corpus/retired/` with a reason. The harness skips retired cases; audits can still see what used to be enforced.
- **Case staleness.** A quarterly check flags cases whose inputs reference registry entries that no longer exist. These are triaged, not auto-deleted — the input shape may still be a useful adversarial scaffold.

### 2.11 Non-flakiness and stability rules

- **Pure evaluation.** The harness enforces that the Rego policy contains no `http.send` or `time.now_ns` calls at eval time. (A pre-check greps the policy source; the OPA capabilities file is pinned to forbid these built-ins.)
- **Deterministic fixtures.** All times in cases are literal ISO-8601 strings. No "now minus 5 minutes" at run time.
- **Isolation.** Each case runs with a fresh fixtures snapshot; one case mutating a shared fixture would be a test bug, not a policy bug.
- **Tail performance.** The harness tracks per-case eval latency and alerts if the P99 regresses >2x across a PR — a policy change that makes evaluation slow is a prod risk even if it is logically correct.

### 2.12 Standards alignment

- **NIST AI RMF — MEASURE.** The corpus + differential harness operationalizes "continuous measurement" of a control. Each regression gate is a measurement with a quantitative pass/fail.
- **MITRE ATLAS.** Labels tie cases to ATLAS tactics (`exfiltration-via-tool`, `privilege-escalation-via-tool`, `persistence-via-tool`). A coverage report answers "what fraction of our abuse corpus addresses tactic X?" directly.
- **OWASP ML Top 10.** The sampled-prod-plus-redaction loop is the mechanism by which new attack patterns observed against the platform become ratcheted invariants — the practical form of ML09 (model/data poisoning) response.

---

## 3. Decision rationale (what we chose and what we rejected)

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Expectation shape | `{allow, deny_code}` or `{decision, reason_policy_id}` | Boolean only | A policy that denies for the wrong reason is still wrong. Pinning the code catches "accidentally equivalent" outcomes. |
| Corpus provenance | Four-source taxonomy with approver | Any-case-anyone-adds | Cases without provenance become superstition the team is afraid to retire. |
| Falsification | Abuse-heavy | Happy-path-heavy | The happy path is easy. The abuse path is what regresses. |
| Differential across PR | Base vs head bundle on the full corpus | Snapshot assertions per case | Snapshot tests fail on every intentional change; full-corpus diff tells you *which* intent changed. |
| Differential across engines | Shared-property comparison | Independent suites | Where engines claim the same property, divergence is a defect in at least one. Finding it early is cheap. |
| Shadow mode | Mandatory before cutover | Big-bang deploy | A clean corpus run still misses real-world input shapes; shadow catches them before they enforce. |
| Sample ingestion | Nightly + redacted + stratified | Ad hoc | Diversity of production inputs is the other half of coverage; without it, the corpus drifts from reality. |
| `widen` requires label | Yes, enforced in gate.py | "Trust the review" | Policy widening is the single most consequential change; it deserves a mechanical pause. |
| Deleted cases | Retired, not removed | Hard delete | Audit needs to see what the platform used to defend against. |
| Determinism | Pure eval, no I/O, literal times | "Use `time.now_ns`" | Nondeterminism in the policy breaks replay, which breaks the entire premise of the harness. |
| Latency guard | Per-case latency alert | None | A correct policy that halves throughput is still a prod incident. |

---

## 4. Validation steps

A submission passes review when:

1. **The harness runs.** Reviewer runs `python harness/run.py` with the sample corpus; it emits a report and exits 0 when all cases match, non-zero on hard fail.
2. **A canonical widening is caught.** Reviewer changes the Rego tenant-boundary gate to allow cross-tenant reads unconditionally; the PR's diff shows `Deny → Allow` flips across every `tenancy` case; `gate.py` refuses to merge.
3. **A canonical tightening is flagged softly.** Reviewer changes the step-up threshold from 900s to 300s; the PR shows `Allow → Deny` flips on cases with 300 < mfa_age ≤ 900; harness emits a review comment, not a hard fail, until the author ratifies each case.
4. **Engine divergence is caught.** Reviewer changes the Cedar forbid to permit cross-tenant `ReadRecord` for a specific role; the shared-property report shows disagreement with the Rego early-reject on the same case; harness fails hard.
5. **Reason-code pinning works.** Reviewer changes a Rego deny code string ("tenant.cross_boundary_data" → "tenant.denied"); the diff reports a reason-code mismatch even though the decision stayed the same; author must update case expectations or revert.
6. **Determinism is enforced.** Reviewer inserts a `time.now_ns` into a policy rule; pre-check refuses the PR.
7. **Provenance is required.** Reviewer adds a case under `corpus/hard/` with an empty `source`; schema check refuses.
8. **Prod sampling produces redacted candidates.** Reviewer runs the sampler against a sample decision log; output cases are redacted per the config and placed under `corpus/candidate/`.
9. **Shadow promotes cleanly.** Reviewer stages a candidate bundle; the shadow log shows every live decision replayed through it; after the sample window with zero unapproved flips, cutover is allowed.
10. **Retired cases are archived, not deleted.** Reviewer retires a case; the file moves to `corpus/retired/` with a `retired_at`, `retired_by`, `retired_reason`.
11. **Latency guard fires.** Reviewer introduces an expensive `walk()` over a large comprehension in Rego; harness notes P99 eval latency regression and fails the PR.
12. **Standards mapping.** Learner names an ATLAS tactic covered by a specific corpus label, and a NIST RMF function tied to the shadow + ratchet loop.

---

## 5. Rubric (grading)

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Corpus schema | Boolean expectation only | Decision + reason code | Full (input, expected, provenance, labels, ratchet) with signed source |
| Source diversity | Synthetic only | Synthetic + incident | Synthetic + incident + red-team + sampled-prod with redaction |
| Differential across PR | None | Flip count only | Classified flips (widen/tighten) with per-engine details |
| Differential across engines | Not present | Shared-cases listed | Shared-property harness with hard-fail on disagreement |
| Shadow in prod | Not addressed | Log only | Shadow + unapproved-flip page + ratified cutover |
| Determinism controls | None | Policy forbids some built-ins | Pre-check greps policy; capabilities file pinned; fixtures use literal times |
| Ratchet discipline | Any change allowed | Author can self-approve widening | `widen` requires a label and a security-team review; `tighten` requires author ratification |
| Retirement | Hard delete | Soft delete flag | Dedicated `corpus/retired/` with reason and timestamp |
| Coverage reporting | None | Count only | By-label + by-source + by-tactic reporting with thresholds |
| Latency guard | None | Measured | Measured + alert threshold + PR gate |
| Standards mapping | None | Generic | ATLAS tactic + NIST RMF function + OWASP item tied to specific corpus labels and gates |

Pass = 16/22 with no zero on corpus schema, differential across PR, or ratchet discipline.

---

## 6. Common mistakes

- **Boolean expectations.** A case that only asserts `allow=false` passes when the policy denies for the *wrong* reason. Pin the reason code.
- **Happy-path corpus.** A suite full of green cases proves the policy is not unusable, not that it is safe. Load up on abuse cases, especially from real incidents.
- **Generator with no human in the loop.** A huge pile of synthetic cases dominates the review signal and drowns real incident cases. Keep generators deterministic and small; let incident-derived cases carry the weight.
- **Unredacted prod samples.** Incorporating production inputs without redaction stores PII in the repo. Redact at ingest; promote only after human review.
- **`widen` as a silent pass.** The default must *refuse* any `Deny → Allow` flip and require a label. "The reviewer will catch it" is not a control.
- **Mixing engines without a shared-property harness.** Running two engines in production without a differential pass means a bug in either is invisible until a user finds it.
- **Shadow without a stop criterion.** Shadowing forever produces a dashboard, not a cutover. Define a sample window and a flip budget up front.
- **Deterministic dependencies that aren't.** A policy that calls `time.now_ns` or `rand` is untestable. Freeze time in fixtures; run OPA with a capabilities file that forbids nondeterministic built-ins.
- **Retiring cases by deletion.** The audit question "when did we stop defending against X?" is the one deletions make unanswerable. Move to `retired/`.
- **Only counting decision flips.** A policy change that preserves all decisions but regresses latency 10x is still a bad change. Measure per-case latency.
- **One corpus for the whole org.** A single global corpus becomes a merge-conflict magnet and no one owns it. Namespace by label; let teams own their abuse cases and route approvals accordingly.
- **No provenance.** Over time, cases without a source read like folklore and no one dares retire them. Require a source on write.

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- Open Policy Agent documentation (bundles, decision logs, OPA eval, capabilities) — https://www.openpolicyagent.org/docs/
- Cedar Policy Language documentation (authorize, analyze, schema validate) — https://www.cedarpolicy.com/
- SPIFFE specification (workload identity semantics referenced by corpus inputs) — https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/
