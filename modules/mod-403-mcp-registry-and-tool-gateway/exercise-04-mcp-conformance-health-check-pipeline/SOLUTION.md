# Exercise 04 — MCP Conformance and Health-Check Pipeline (Solution)

> Module: `mod-403-mcp-registry-and-tool-gateway`
> Type: implementation exercise (reference pipeline + validation steps + rubric)

---

## 1. Solution overview

The registry (exercise 01) says what the platform is willing to run. This exercise builds the **continuous proof** that each registered MCP server is still behaving the way it was certified to: it speaks the protocol correctly, exposes exactly the manifest that was reviewed, honors authorization, meets its declared SLOs, and fails safely.

The deliverable is a **two-track pipeline**:

- **Conformance** — static + dynamic tests that run on every registry submission and on every version bump. These gate promotion from `in-review` to `certified`.
- **Health** — lightweight checks that run continuously against every live deployment and feed the registry's deployment status (`active` / `quarantined`) and the on-call alerting pipeline.

Both tracks share one principle: **every test has a declared outcome mapping to a registry state transition**. A failing conformance test doesn't just fail CI; it refuses to promote the version. A sustained health failure doesn't just page oncall; it quarantines the deployment in the registry so the gateway stops routing to it.

The pipeline is an executable artifact (CI job + a long-running probe service), not a document. The reference implementation below is runnable pseudocode (Python + GitHub-Actions-style YAML) that any learner solution should be able to track to.

---

## 2. Worked implementation

### 2.1 Test taxonomy

| Track | Phase | What it checks | Outcome on fail |
|---|---|---|---|
| Conformance | Static | Registry entry schema; manifest schema; SBOM/provenance present for tier; approvals complete | Submission rejected |
| Conformance | Protocol | Handshake, capability negotiation, MCP method shapes, error codes, cancellation, streaming | Promotion to `certified` blocked |
| Conformance | Manifest fidelity | `manifest_hash` on live server == declared in registry; tool list unchanged; input/output schemas parse | Promotion blocked |
| Conformance | Authorization | Audience enforcement, scope enforcement, PoP for mutating tools, rejection of malformed tokens | Promotion blocked |
| Conformance | Safety behavior | Rejects oversized payloads; honors timeouts; returns well-formed errors; no PII in error bodies | Promotion blocked |
| Health | Liveness | Transport reachable; handshake completes | Alert; after N consecutive, flip deployment `quarantined` |
| Health | Readiness | Tools listable; a canary read-only tool returns a successful response | Alert; after N, flip `quarantined` |
| Health | SLO | Latency and error rate over rolling window vs registry SLO | Burn-rate alert; multi-window flip `quarantined` |
| Health | Auth probes | Expired / wrong-audience / missing-scope tokens are refused with correct codes | Page security; flip `quarantined` |
| Health | Drift | `manifest_hash` on live server == pinned in registry | Immediate `quarantined`; pager-grade |

Static tests are cheap and run first; expensive dynamic tests run only if static passes. Health probes are stateless and idempotent — they must be safe to run on a production deployment.

### 2.2 Conformance test suite (reference)

The suite is a set of Python test modules invoked by a runner. Tests receive a `TestContext` with a fresh test client, a test tenant, and a pair of test identities (gateway service + a representative user).

```python
# conformance/test_handshake.py
def test_initialize_round_trip(ctx):
    resp = ctx.client.initialize(
        protocol_version=ctx.registry.protocol_version,
        capabilities=ctx.client.default_caps(),
        client_info={"name": "conformance-runner", "version": SUITE_VERSION},
    )
    assert resp.protocol_version == ctx.registry.protocol_version, "protocol_version mismatch"
    assert resp.server_info.name == ctx.registry.name
    assert_subset(resp.capabilities, ctx.registry.declared_capabilities)

def test_rejects_unknown_protocol_version(ctx):
    resp = ctx.client.initialize(protocol_version="unknown-99999")
    assert resp.is_error and resp.error.code in INVALID_REQUEST_CODES

# conformance/test_manifest_fidelity.py
def test_manifest_hash_matches_registry(ctx):
    live_manifest = ctx.client.list_tools_and_resources()
    live_hash = sha256_canonical(live_manifest)
    assert live_hash == ctx.registry.manifest_hash, (
        f"live {live_hash} != registry {ctx.registry.manifest_hash}"
    )

def test_every_tool_schema_parses(ctx):
    for tool in ctx.registry.tool_catalog:
        schema = ctx.client.get_tool_schema(tool.name)
        jsonschema.Draft202012Validator.check_schema(schema)

# conformance/test_authorization.py
def test_rejects_missing_audience(ctx):
    bad = ctx.mint_token(audience="mcp://wrong-server", scope=ctx.any_scope())
    r = ctx.client.call(ctx.canary_tool, token=bad)
    assert r.is_error and r.error.http_status in (401, 403)

def test_rejects_insufficient_scope(ctx):
    scopes = next_tool_scopes(ctx)
    bad = ctx.mint_token(audience=ctx.registry.audience, scope="noop.scope")
    r = ctx.client.call(ctx.tool_requiring(scopes), token=bad)
    assert r.is_error and r.error.http_status == 403

def test_mutating_tool_requires_pop(ctx):
    for tool in ctx.registry.mutating_tools():
        bearer_only = ctx.mint_token(audience=ctx.registry.audience,
                                     scope=tool.scopes_required, pop=False)
        r = ctx.client.call(tool, token=bearer_only)
        assert r.is_error, f"{tool.name} accepted a non-PoP bearer"

# conformance/test_safety_behavior.py
def test_oversized_payload_rejected_cleanly(ctx):
    payload = {"data": "x" * ctx.registry.max_body_bytes + 1_000}
    r = ctx.client.call(ctx.canary_tool, args=payload)
    assert r.is_error and r.error.code == "payload_too_large"

def test_timeout_shape(ctx):
    r = ctx.client.call(ctx.slow_canary, timeout_ms=100)
    assert r.is_error and r.error.code == "upstream_timeout"

def test_errors_do_not_leak_pii(ctx):
    # Force an upstream error by passing a known-bad id for the tenant's record.
    r = ctx.client.call(ctx.canary_tool, args={"id": "bogus"})
    assert r.is_error
    assert_no_pii(r.error.message + (r.error.data or ""))
```

Each `assert` emits a result record with `test_id`, `tool`, `expected`, `actual`, `evidence_blob_uri`, and a pointer to the failing registry field. Results feed one JSON report per submission; the promotion job consumes that report.

### 2.3 Manifest drift detection (the failure that must be impossible to ignore)

Drift is the highest-severity outcome in the health track because it changes what the platform is enforcing against. The probe is tiny:

```python
# probes/manifest_drift.py
def check(ctx) -> ProbeResult:
    live = ctx.client.list_tools_and_resources()
    live_hash = sha256_canonical(live)
    pinned = ctx.registry.manifest_hash
    if live_hash == pinned:
        return ProbeResult(ok=True, measured={"hash": live_hash})
    return ProbeResult(
        ok=False,
        severity="page",                       # not a warn
        action="quarantine_immediately",
        measured={"hash": live_hash},
        expected={"hash": pinned},
        diff=diff_manifests(live, ctx.registry.tool_catalog),
    )
```

On `action="quarantine_immediately"`, the probe calls the registry API to set the deployment's state to `quarantined` and emits a high-severity page. The gateway refuses to route to a `quarantined` deployment on its next registry cache refresh (seconds, not minutes). The platform does not wait for a human.

### 2.4 Health probes (SLO + auth + liveness)

```python
# probes/suite.py
PROBES = [
    LivenessProbe(method="initialize", timeout_ms=1000, cadence_s=30),
    ReadinessProbe(tool_name="canary.ping", timeout_ms=registry.slo.latency_p95_ms,
                   cadence_s=60, success_predicate=lambda r: r.content == "pong"),
    AuthProbe(variants=[
        AuthVariant("wrong_audience",    expect_status=(401, 403)),
        AuthVariant("expired",           expect_status=(401,)),
        AuthVariant("missing_scope",     expect_status=(403,)),
        AuthVariant("non_pop_mutating",  expect_status=(401, 403)),
    ], cadence_s=300),
    ManifestDriftProbe(cadence_s=300),
    SloProbe(
        windows=[("short", "5m"), ("long", "1h")],
        burn_rate_thresholds={"short": 14, "long": 6},   # multi-window burn-rate alerting
        cadence_s=60,
    ),
]

async def run_forever(registry, alerter, registry_api):
    while True:
        for deployment in registry.active_deployments():
            for probe in PROBES:
                if probe.should_run(deployment):
                    result = await probe.run(deployment)
                    publish(result, deployment)
                    react(result, deployment, alerter, registry_api)
        await asyncio.sleep(1)

def react(result, deployment, alerter, registry_api):
    if result.ok: return
    if result.severity == "page":
        alerter.page(result, deployment)
    if result.action == "quarantine_immediately":
        registry_api.quarantine(deployment.id, reason=result.reason,
                                evidence=result.evidence_blob_uri)
    if result.action == "quarantine_on_sustained":
        if sustained_failure(deployment, result, lookback="10m", threshold=5):
            registry_api.quarantine(deployment.id, reason="sustained_failure",
                                    evidence=result.evidence_blob_uri)
```

Probes run from at least two regions to distinguish deployment outage from local network trouble. The probe service identity is itself a registry entry — probe requests are logged with `actor = "probe:<region>"` so they can be filtered out of production metrics or compared against user-traffic-driven data.

### 2.5 CI job (promotion gate)

```yaml
# .github/workflows/mcp-conformance.yaml
name: mcp-conformance
on:
  pull_request:
    paths: [ "registry/**", "manifests/**" ]
jobs:
  static:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: python -m conformance.static ${{ github.event.pull_request.number }}
        # validates: registry schema, cross-field rules, approvals complete for tier,
        # SBOM + provenance present when required, scope catalog references valid tools
  protocol:
    needs: static
    runs-on: ubuntu-latest
    services:
      mcp-under-test:
        # The server-under-test is booted ephemerally from the PR's image.
        image: ${{ steps.meta.outputs.image }}
    steps:
      - run: python -m conformance.dynamic
        env:
          MCP_ENDPOINT: http://mcp-under-test:8080
          REGISTRY_ENTRY: registry/${{ steps.meta.outputs.server_id }}.json
      - uses: actions/upload-artifact@v4
        with: { name: conformance-report, path: out/report.json }
  promote:
    needs: protocol
    if: ${{ needs.protocol.result == 'success' }}
    runs-on: ubuntu-latest
    steps:
      - run: python -m registry.cli promote
             --server ${{ steps.meta.outputs.server_id }}
             --version ${{ steps.meta.outputs.version }}
             --report out/report.json
```

The promote step is the only path that transitions a `ServerVersion` from `in-review` to `certified`. The learner's solution MUST route promotion through the gate; a "manually promote in the UI" escape hatch defeats the pipeline.

### 2.6 Report shape (shared by CI and health)

```json
{
  "schema_version": "mcp-conformance/v1",
  "subject": {
    "server_id": "srv_calendar-corp",
    "version": "1.4.0",
    "deployment_id": null,
    "manifest_hash": "sha256:9a0f...e21c"
  },
  "runner": { "suite_version": "1.11.0", "region": "us-east-1", "started_at": "..." },
  "summary": { "passed": 42, "failed": 0, "skipped": 1, "duration_ms": 18273 },
  "results": [
    {
      "test_id": "conformance.protocol.handshake.round_trip",
      "ok": true,
      "severity": "info",
      "evidence_blob_uri": "s3://.../run-18273/trace.json",
      "assertions": [ { "expected": "protocol_version equal", "actual": "equal", "ok": true } ],
      "duration_ms": 182
    }
  ],
  "verdict": "promote_ok"
}
```

The report is machine-consumed first (promotion gate) and human-readable second. The `evidence_blob_uri` preserves the exact request/response payloads under access control for later audit.

### 2.7 Registry integration

The pipeline writes to the registry through a narrow API:

- `POST /registry/{server}/{version}/promote` — gated by a valid conformance report; writes `status: certified` and attaches the report URI as an approval of kind `platform`.
- `POST /registry/{deployment}/quarantine` — accepts probe evidence; flips `deployments[].state = quarantined`; the gateway stops routing on next refresh.
- `POST /registry/{deployment}/unquarantine` — requires a human approver and a current green report; does *not* auto-clear.
- `POST /registry/{server}/{version}/block` — the break-glass "take the server out of circulation" transition, callable by the security team or the manifest-drift probe.

All transitions emit audit events and are visible on the server's history page.

### 2.8 Non-flakiness and stability rules

- **Each probe has an idempotent canary tool**, declared in the registry, that has no side effects. Probes do not call mutating tools against prod.
- **Quarantine thresholds are multi-window** (e.g., 5m-burn > 14x AND 1h-burn > 6x) to avoid flap on single bad minute, except for manifest drift which is one-strike.
- **Evidence retention** is 30 days minimum; longer for incidents (registry stamps a retention hold).
- **Probe cost** is budgeted (requests/minute per deployment) and capped; a misconfigured probe cannot become a DOS source.
- **Regional diversity**: a probe failure in one region alone does not quarantine; it alerts. Two regions do.

### 2.9 Standards alignment

- The authorization tests (§2.2) directly exercise the OAuth 2.1 / token-exchange invariants from exercise 02 — the pipeline is the enforcement loop that keeps those invariants true in production.
- Manifest drift detection and quarantine-on-detect is a NIST AI RMF **MANAGE** control: continuous risk measurement with an automated response.
- The probe + evidence + audit chain supports MITRE ATLAS-style investigations: given an incident timestamp, the evidence store yields the actual request/response and the then-current registry state.
- OWASP ML Top 10 themes around supply-chain integrity (ML05 model/data provenance, ML09 model/data poisoning) translate to tool-manifest integrity here; the pipeline's drift and provenance checks are the practical mitigations.

---

## 3. Decision rationale (what we chose and what we rejected)

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Two tracks | Conformance (gate) + Health (continuous) | One blended suite | Different cadences, different failure modes, different costs. A single suite either runs too often or gates too rarely. |
| Gate on test report | Promotion blocked unless report attached | "CI green is enough" | The report is the audit artifact; "CI green" rotates out of history. |
| Automated quarantine | Probes flip registry state directly | "Page a human first" | For drift and auth failures, the fast safe action is to stop routing; humans can un-quarantine after review. |
| Manifest drift severity | One-strike page + immediate quarantine | Multi-window like SLO | Drift means the platform is no longer enforcing against the reviewed surface; flakiness isn't a plausible cause. |
| Mutating probes | Forbidden in prod | Allowed with cleanup | Cleanup is a liability; a declared read-only canary is simpler and safer. |
| Multi-region probes | Required | Single region | Single region conflates deployment outage with local network partition. |
| Report schema | Explicit versioned JSON | "Whatever CI prints" | The report is consumed by the registry, by the dashboard, and by compliance; it must be stable. |
| Un-quarantine | Human + green report | Auto-recover after N greens | Un-quarantine is a trust re-grant; it deserves a decision. |
| Evidence retention | 30 days default, longer on incident | "Whatever the log system does" | Incident forensics depend on this; it must outlast log rotation. |

---

## 4. Validation steps

A submission passes review when:

1. **The pipeline is executable.** Reviewer runs the conformance CI job against a reference MCP server; it produces the report described in §2.6 and either promotes or refuses based on the report.
2. **Promotion is gated.** Reviewer attempts to promote a version without a passing report. Registry API refuses.
3. **Manifest drift is caught.** Reviewer deploys a modified server that adds a tool not in the registry; the drift probe fires within one probe cycle, deployment moves to `quarantined`, the gateway stops routing.
4. **Auth probes behave.** Reviewer mis-configures one aspect (wrong audience, missing scope, non-PoP on mutating) in a staging server and confirms the matching auth probe variant fails and alerts.
5. **SLO flap is suppressed.** Reviewer injects a single bad minute of latency; probe alerts, does not quarantine. Reviewer sustains the latency; multi-window burn-rate quarantines.
6. **Mutating canaries are not run in prod.** Reviewer greps the probe config; the prod probe set does not include mutating tools.
7. **Evidence survives.** Reviewer opens a 2-week-old failure; request/response blob is still accessible under access control.
8. **Un-quarantine requires human + green.** Reviewer attempts to auto-recover; API refuses until a human approver is attached and a fresh green report exists.
9. **Multi-region.** Reviewer simulates a one-region partition; alert fires but deployment is not quarantined.
10. **Standards mapping.** Learner names specific NIST RMF MANAGE controls and ATLAS tactics tied to specific probes.

---

## 5. Rubric (grading)

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Conformance tests | Handshake only | Handshake + manifest | Handshake + manifest + auth + safety + error-shape + cancellation |
| Manifest drift | Not detected | Detected but only warns | Detected on single strike; auto-quarantines |
| Auth coverage | None | Audience or scope only | Audience + scope + PoP + malformed-token variants |
| SLO behavior | Threshold-on-single-window | Single-window burn rate | Multi-window burn-rate; flap suppressed |
| Promotion gate | None | CI-green check | Report-attached transition via registry API |
| Health automation | Alert only | Alert + manual quarantine | Alert + automated quarantine + human-gated un-quarantine |
| Prod safety | Probes may mutate | Mutating allowed with cleanup | Read-only canary; mutating probes staging-only |
| Evidence | Logs only | Evidence blob stored | Evidence blob + retention knob + access-controlled |
| Multi-region | Single region | Multi-region but combined | Multi-region with independent and consensus rules |
| Standards mapping | None | Generic mention | Specific NIST RMF MANAGE + ATLAS tactic tied to specific tests |

Pass = 14/20 with no zero on manifest drift, auth coverage, or promotion gate.

---

## 6. Common mistakes

- **Testing the client, not the server.** A suite that only calls tools and checks the response misses the protocol negotiation, cancellation, and error-shape surface. Test the wire protocol too.
- **Trusting `200 OK`.** HTTP success does not mean the response body is well-formed, within schema, or actually what the tool was supposed to return. Validate the body against the response schema.
- **Letting probes mutate state.** Cleanup bugs will eventually leak. Add a declared read-only canary tool and probe it.
- **Flakey quarantine.** Single-window SLO alarms flip state too fast; multi-window burn rate is the standard pattern. Reserve one-strike for drift and auth.
- **Single-region probes.** A regional network blip quarantines a healthy deployment. Two-region consensus is cheap.
- **Mixing "green" with "approved".** A green report does not re-approve a quarantined deployment; a human decision does.
- **No report schema.** Ad-hoc output means dashboards break on every suite change. Version the report.
- **Expensive probes without a budget.** A probe that re-runs full conformance every minute becomes a self-inflicted DOS. Budget per deployment.
- **Evidence tied to CI retention.** CI defaults to short retention; incidents are not short. Store evidence in a dedicated bucket with its own policy.
- **Un-gated promotion.** If promotion can happen without a report attached, the whole pipeline becomes decorative.
- **No breakup between protocol test and tool test.** Protocol issues and tool-specific issues demand different owners; the report should let on-call see which. Tag results by category.

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- SRE Workbook — Alerting on SLOs (multi-window, multi-burn-rate) — https://sre.google/workbook/alerting-on-slos/
- IETF OAuth 2.1 (draft) — https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/
- RFC 8693 — OAuth 2.0 Token Exchange — https://www.rfc-editor.org/rfc/rfc8693
