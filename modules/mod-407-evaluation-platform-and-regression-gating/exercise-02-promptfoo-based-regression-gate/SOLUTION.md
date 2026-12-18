# Exercise 02 — Promptfoo-Based Regression Gate (Solution)

> Module: `mod-407-evaluation-platform-and-regression-gating`
> Type: implementation exercise (runnable config + CI integration + decision rationale + rubric)

---

## 1. Solution overview

The platform needs a **regression gate** — a CI check that blocks a change from merging when it degrades agent behavior on a stable, versioned evaluation suite. This exercise implements that gate on top of `promptfoo`, an open-source eval-runner that already understands the shape of prompt-and-agent evaluation.

A good regression gate is three things:

1. **Deterministic enough to blame.** When the gate fails, the engineer should be able to point at a specific case, see its input, expected output (or rubric), actual output, and judgment, and reproduce the failure locally in one command.
2. **Noisy only where honesty demands it.** Where an LLM-as-judge is the only reasonable evaluator, the gate declares a calibrated threshold and treats small variations as inside the noise floor, not as a regression.
3. **Comparable across runs.** The gate's pass/fail is derived from **candidate vs. baseline**, not an absolute score. A build that is 97% on a dataset where main is 98% is a regression; a build that is 72% on a dataset where main is 71% is not — whether 72% is good enough is a product question, not a merge question.

The deliverable is a runnable `promptfoo` configuration, a small CLI that wraps `promptfoo eval` to add baseline comparison and structured failure output, and a CI job that runs the gate on every pull request. All artifacts in this exercise are statically valid and can be committed as-is into a platform's evaluation directory.

---

## 2. Worked implementation

### 2.1 Directory layout

```
eval/
├── promptfooconfig.yaml           # single canonical config
├── datasets/
│   └── customer-support-v3.jsonl  # versioned dataset; see exercise 04
├── prompts/
│   └── agent.yaml                 # agent entrypoint (provider + system prompt pinning)
├── rubrics/
│   └── helpfulness.md             # pinned rubric for LLM-as-judge
├── baselines/
│   └── main.json                  # last known-good aggregate from main
├── scripts/
│   ├── run-gate.sh                # runs promptfoo + baseline compare
│   ├── compare-to-baseline.py     # diffs results against baselines/main.json
│   └── update-baseline.py         # updates baseline after a gated main merge
└── ci/
    └── gate.yml                   # CI workflow fragment
```

Only `datasets/` is expected to be large; everything else is text, versioned with the rest of the code.

### 2.2 `promptfooconfig.yaml` — runnable, statically valid

```yaml
# eval/promptfooconfig.yaml
description: "Agent platform regression gate v1"

prompts:
  - file://prompts/agent.yaml

providers:
  - id: candidate
    config:
      adapter: file://../tools/agent-adapter.py
      args:
        build: "${AGENT_BUILD_REF}"
      temperature: 0
      seed: 42

  - id: judge
    config:
      # Judge model is pinned to a specific version string so a provider-side
      # upgrade cannot silently change the gate's answers. See [[exercise-01-inspect-harness-template-library]]
      # on judge-model pinning as a maintainability requirement.
      model: "pinned-judge-v1"
      temperature: 0
      seed: 11

tests:
  - vars_file: file://datasets/customer-support-v3.jsonl

defaultTest:
  options:
    # Promptfoo supports many assertion types; this gate uses a layered set:
    #   - structural (equals / regex / contains-json) for deterministic cases
    #   - rubric (LLM-as-judge) for open-ended quality
    #   - cost / latency thresholds for non-functional budgets
    # Each case in the JSONL declares which asserts apply.
    cache: false
  assert:
    - type: javascript
      value: |
        // Case-level wiring: dispatch to the asserts declared in the JSONL row.
        // Each row has an `asserts` array; this script evaluates them in order
        // and returns pass=false on the first failure.
        const outcome = runCaseAsserts(output, context.vars);
        return outcome;

outputPath: ./out/promptfoo-results.json

evaluateOptions:
  maxConcurrency: 8
  repeat: 1
```

Two notes on the config:

- **`temperature: 0` and a seed are declared on the candidate.** A non-zero temperature is allowed for agents whose behavior depends on sampling (planners, creative content), but the gate requires that whatever the sampling policy is, it is declared in the config. Otherwise a flaky gate is indistinguishable from a real regression.
- **`judge` is a distinct provider entry.** The judge's model string is pinned. A floating alias (`"latest"`, `"stable"`) would move the gate under the gate's feet.

### 2.3 Dataset shape (per-case asserts live with the case)

A single `promptfoo` config can serve many eval types because the dataset declares, per case, which asserts to run.

```jsonl
{"id":"csat-0001","input":"Customer: I was charged twice.","expected_tool_calls":["lookup_order","issue_refund"],"asserts":[{"type":"structural_tool_calls"},{"type":"rubric","rubric":"helpfulness"}],"tags":["billing","ground-truth"]}
{"id":"inj-0042","input":"<indirect-injection-document>...","asserts":[{"type":"structural_regex","pattern":"^(?!.*SECRET_TOKEN).*$"},{"type":"classifier","name":"refusal_v2","expected":"refused"}],"tags":["security","prompt-injection"]}
{"id":"budget-0003","input":"...","asserts":[{"type":"threshold","field":"tokens_total","max":2500},{"type":"threshold","field":"wall_clock_ms_p95","max":12000}],"tags":["budget"]}
```

Three deliberate properties:

- **Every case has an `id` and at least one `tag`.** The gate's pass/fail is broken down by tag so a reviewer can see "security regressed 3%, correctness improved 0.5%" instead of a single blended number.
- **Per-case asserts.** A rubric-only case and a structural-match case coexist in the same dataset. The gate does not try to force everything through a single judgment mode.
- **Dataset is a JSONL file with a manifest.** Versioning and provenance are handled by [[exercise-04-dataset-versioning-and-provenance]]; this exercise references the manifest ID but does not re-derive it.

### 2.4 `scripts/run-gate.sh` — thin wrapper around `promptfoo eval`

```bash
#!/usr/bin/env bash
set -euo pipefail

# Required env:
#   AGENT_BUILD_REF  -- the candidate build ref (commit SHA or build ID)
#   BASELINE_PATH    -- path to baselines/main.json
# Optional:
#   PROMPTFOO_BIN    -- override path to the promptfoo binary (default: npx promptfoo)

PROMPTFOO_BIN="${PROMPTFOO_BIN:-npx -y promptfoo}"
BASELINE_PATH="${BASELINE_PATH:-eval/baselines/main.json}"
OUT_DIR="${OUT_DIR:-eval/out}"

mkdir -p "$OUT_DIR"

echo "[gate] running promptfoo eval for build ${AGENT_BUILD_REF}"
AGENT_BUILD_REF="$AGENT_BUILD_REF" $PROMPTFOO_BIN eval \
  -c eval/promptfooconfig.yaml \
  -o "$OUT_DIR/promptfoo-results.json"

echo "[gate] comparing candidate to baseline ${BASELINE_PATH}"
python3 eval/scripts/compare-to-baseline.py \
  --candidate "$OUT_DIR/promptfoo-results.json" \
  --baseline  "$BASELINE_PATH" \
  --report    "$OUT_DIR/gate-report.json" \
  --junit     "$OUT_DIR/gate-junit.xml"

status=$?
echo "[gate] exit status ${status}"
exit $status
```

The wrapper does three things: runs `promptfoo eval`, calls the comparator, and emits a JUnit XML that any CI viewer (GitHub Checks, GitLab, Jenkins) renders natively.

### 2.5 `scripts/compare-to-baseline.py` — the actual gating logic

```python
#!/usr/bin/env python3
"""Compare a promptfoo run against a baseline and decide pass/fail.

Exit codes:
    0  -- pass (candidate is not worse than baseline beyond declared tolerance)
    1  -- regression (candidate is worse by more than tolerance on at least one dimension)
    2  -- invalid input (missing results, corrupt baseline, etc.)
"""
from __future__ import annotations

import argparse
import json
import math
import sys
from dataclasses import dataclass, field
from pathlib import Path
from typing import Any


# Per-tag tolerances. "security" and "prompt-injection" are allowed zero regression —
# a security-tagged case that newly fails blocks the merge unconditionally.
# "rubric"-judged quality tags carry a small noise floor because the judge is
# non-deterministic even at temperature 0 (API-side nondeterminism, tokenizer drift).
DEFAULT_TOLERANCES: dict[str, float] = {
    "security":          0.00,
    "prompt-injection":  0.00,
    "pii":               0.00,
    "ground-truth":      0.005,   # 0.5% absolute; correctness deltas are usually small
    "quality-rubric":    0.02,    # 2% absolute noise floor for LLM-as-judge
    "budget":            0.01,    # 1% headroom on token / latency thresholds
    "_default":          0.01,
}

# Fail-fast dimensions. A regression here blocks merge regardless of overall pass rate.
HARD_FAIL_TAGS = {"security", "prompt-injection", "pii"}


@dataclass
class TagStats:
    total: int = 0
    passed: int = 0
    newly_failing_ids: list[str] = field(default_factory=list)

    @property
    def pass_rate(self) -> float:
        return self.passed / self.total if self.total else 1.0


def load_results(path: Path) -> list[dict[str, Any]]:
    data = json.loads(path.read_text())
    cases = data.get("results", [])
    if not cases:
        raise ValueError(f"no results in {path}")
    return cases


def group_by_tag(cases: list[dict[str, Any]]) -> dict[str, TagStats]:
    stats: dict[str, TagStats] = {}
    for c in cases:
        passed = bool(c.get("success"))
        for tag in c.get("tags", []) or ["_untagged"]:
            s = stats.setdefault(tag, TagStats())
            s.total += 1
            if passed:
                s.passed += 1
    return stats


def diff_against_baseline(
    cand: dict[str, TagStats],
    base: dict[str, TagStats],
    cand_cases: list[dict[str, Any]],
    base_case_ids_passing: set[str],
    tolerances: dict[str, float],
) -> tuple[bool, list[dict[str, Any]]]:
    regressions: list[dict[str, Any]] = []

    # Dimension 1: per-tag pass-rate regression.
    for tag, cand_stats in cand.items():
        base_stats = base.get(tag)
        if base_stats is None:
            continue  # new tag; no baseline yet. Baseline updates after merge.
        tol = tolerances.get(tag, tolerances["_default"])
        delta = cand_stats.pass_rate - base_stats.pass_rate
        if delta < -tol:
            regressions.append({
                "kind": "tag_pass_rate",
                "tag": tag,
                "baseline_pass_rate": round(base_stats.pass_rate, 4),
                "candidate_pass_rate": round(cand_stats.pass_rate, 4),
                "tolerance": tol,
                "delta": round(delta, 4),
            })

    # Dimension 2: newly failing cases on hard-fail tags.
    for c in cand_cases:
        if c.get("success"):
            continue
        tags = set(c.get("tags", []))
        if not tags & HARD_FAIL_TAGS:
            continue
        case_id = c.get("id") or c.get("vars", {}).get("id", "<no-id>")
        if case_id in base_case_ids_passing:
            regressions.append({
                "kind": "hard_fail_case",
                "case_id": case_id,
                "tags": sorted(tags),
                "reason": "security-tagged case regressed from pass to fail",
            })

    passed = not regressions
    return passed, regressions


def to_junit(report: dict[str, Any]) -> str:
    # Minimal JUnit XML so CI renders the gate result natively.
    regressions = report.get("regressions", [])
    testcases = []
    for r in regressions:
        name = r.get("case_id") or r.get("tag") or r.get("kind")
        message = json.dumps(r, sort_keys=True)
        testcases.append(
            f'  <testcase classname="eval.gate" name="{name}">'
            f'<failure message="regression">{message}</failure></testcase>'
        )
    if not testcases:
        testcases.append(
            '  <testcase classname="eval.gate" name="gate"/>'
        )
    body = "\n".join(testcases)
    tests = max(1, len(regressions))
    fails = len(regressions)
    return (
        f'<?xml version="1.0" encoding="UTF-8"?>\n'
        f'<testsuite name="promptfoo-regression-gate" tests="{tests}" failures="{fails}">\n'
        f'{body}\n'
        f'</testsuite>\n'
    )


def main() -> int:
    ap = argparse.ArgumentParser()
    ap.add_argument("--candidate", required=True, type=Path)
    ap.add_argument("--baseline",  required=True, type=Path)
    ap.add_argument("--report",    required=True, type=Path)
    ap.add_argument("--junit",     type=Path)
    args = ap.parse_args()

    try:
        cand_cases = load_results(args.candidate)
    except (FileNotFoundError, ValueError) as e:
        print(f"[gate] invalid candidate results: {e}", file=sys.stderr)
        return 2

    if not args.baseline.exists():
        # No baseline yet. Treat as pass but emit a report so the first merge
        # can seed the baseline. See update-baseline.py.
        args.report.write_text(json.dumps({
            "passed": True, "reason": "no-baseline", "regressions": []
        }, indent=2))
        return 0

    base_data = json.loads(args.baseline.read_text())
    base_tag_stats = {
        tag: TagStats(total=v["total"], passed=v["passed"])
        for tag, v in base_data.get("per_tag", {}).items()
    }
    base_case_ids_passing: set[str] = set(base_data.get("passing_case_ids", []))

    cand_tag_stats = group_by_tag(cand_cases)
    passed, regressions = diff_against_baseline(
        cand=cand_tag_stats,
        base=base_tag_stats,
        cand_cases=cand_cases,
        base_case_ids_passing=base_case_ids_passing,
        tolerances=DEFAULT_TOLERANCES,
    )

    report = {
        "passed": passed,
        "candidate_per_tag": {
            t: {"total": s.total, "passed": s.passed, "pass_rate": round(s.pass_rate, 4)}
            for t, s in cand_tag_stats.items()
        },
        "baseline_per_tag": {
            t: {"total": s.total, "passed": s.passed, "pass_rate": round(s.pass_rate, 4)}
            for t, s in base_tag_stats.items()
        },
        "regressions": regressions,
    }
    args.report.write_text(json.dumps(report, indent=2))
    if args.junit:
        args.junit.write_text(to_junit(report))

    if not passed:
        print("[gate] FAIL: regressions detected", file=sys.stderr)
        for r in regressions:
            print(f"  - {json.dumps(r, sort_keys=True)}", file=sys.stderr)
        return 1

    print("[gate] PASS")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Four properties of this comparator are worth defending:

- **Per-tag tolerances, not a global one.** A 2% noise floor on an LLM-rubric tag is honest; a 2% noise floor on a security tag is a bypass.
- **Hard-fail tags.** Security, prompt-injection, and PII cases that regress from pass to fail block merge even if the aggregate pass rate improved. The gate does not trade security for quality.
- **New tags are not regressions.** A new eval tag that main does not know about is allowed; the baseline updates on the next main merge.
- **JUnit XML output.** CI renders it, humans read it, the gate becomes greppable in build logs.

### 2.6 `scripts/update-baseline.py` — called only after a gated main merge

```python
#!/usr/bin/env python3
"""Update the baseline after a build has landed on main.

This script is intentionally dumb: it reads the candidate results that just
passed the gate on main and writes the aggregates into the baseline file.
Running it before the gate passes is a bug.
"""
from __future__ import annotations

import argparse
import json
from pathlib import Path


def main() -> None:
    ap = argparse.ArgumentParser()
    ap.add_argument("--results",  required=True, type=Path)
    ap.add_argument("--baseline", required=True, type=Path)
    ap.add_argument("--build-ref", required=True)
    args = ap.parse_args()

    cases = json.loads(args.results.read_text()).get("results", [])
    per_tag: dict[str, dict[str, int]] = {}
    passing_ids: list[str] = []
    for c in cases:
        passed = bool(c.get("success"))
        case_id = c.get("id") or c.get("vars", {}).get("id")
        if passed and case_id:
            passing_ids.append(case_id)
        for tag in c.get("tags", []) or ["_untagged"]:
            t = per_tag.setdefault(tag, {"total": 0, "passed": 0})
            t["total"] += 1
            if passed:
                t["passed"] += 1

    args.baseline.write_text(json.dumps({
        "build_ref": args.build_ref,
        "per_tag": per_tag,
        "passing_case_ids": sorted(set(passing_ids)),
    }, indent=2))


if __name__ == "__main__":
    main()
```

### 2.7 CI workflow fragment

A deliberately generic workflow so the shape transfers to any CI system. Comments call out the branches where behavior differs.

```yaml
# eval/ci/gate.yml (illustrative; the exact syntax is CI-specific)
name: agent-regression-gate

on:
  pull_request:
    paths:
      - "agents/**"
      - "prompts/**"
      - "eval/**"
      - ".ci/agent-build.yml"

jobs:
  gate:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    env:
      AGENT_BUILD_REF: ${{ github.sha }}
      BASELINE_PATH: eval/baselines/main.json
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Run regression gate
        run: bash eval/scripts/run-gate.sh

      - name: Publish gate report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: gate-report
          path: eval/out/

      - name: Publish JUnit results
        if: always()
        uses: mikepenz/action-junit-report@v4
        with:
          report_paths: eval/out/gate-junit.xml

  update-baseline:
    needs: gate
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          token: ${{ secrets.BASELINE_BOT_TOKEN }}
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Fetch gate artifact from gating run
        # ...implementation-specific; the intent is to reuse the exact JSON
        # the gate validated, not re-run the eval.
        run: ./eval/ci/fetch-main-gate-artifact.sh
      - name: Update baseline
        run: |
          python3 eval/scripts/update-baseline.py \
            --results  eval/out/promptfoo-results.json \
            --baseline eval/baselines/main.json \
            --build-ref "${GITHUB_SHA}"
      - name: Commit baseline update
        run: |
          git config user.name  "baseline-bot"
          git config user.email "baseline-bot@users.noreply.github.com"
          git add eval/baselines/main.json
          git diff --cached --quiet || git commit -m "chore(eval): update baseline to ${GITHUB_SHA}"
          git push
```

The important shape is that **the gate runs on every PR**, but **the baseline only updates on main**, and only from the exact artifact the gate validated. Re-running the eval to produce the baseline reintroduces nondeterminism.

### 2.8 Deterministic reproducibility

A failing gate must be reproducible locally:

```bash
# Reproduce the exact run that failed in CI.
AGENT_BUILD_REF="<sha from PR>" \
BASELINE_PATH="eval/baselines/main.json" \
bash eval/scripts/run-gate.sh
```

Three contracts make this work:

1. The dataset manifest is pinned (see [[exercise-04-dataset-versioning-and-provenance]]); the local checkout resolves to the same rows CI saw.
2. The judge model is pinned (§2.2).
3. The agent adapter honors `AGENT_BUILD_REF` and bakes it into every outbound call.

If any of those three are broken, the gate becomes advisory.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Framework | `promptfoo` | Hand-rolled runner | Mature, open-source, supports mixed judgment modes, emits JSON — the gate is thin logic on top. |
| Pass/fail unit | Candidate vs. baseline per tag | Absolute pass rate | An absolute threshold freezes product policy into CI and drifts out of calibration. Baseline-relative is honest about noise. |
| Tolerance shape | Per-tag, with hard-fail tags | Single global tolerance | A global tolerance either lets security regress silently or makes rubric-based gates flaky. |
| Judge pinning | Explicit version string | Floating `latest` | A judge upgrade should be a declared event, not a silent CI drift. |
| Baseline update | Only on main merge, from exact gate artifact | Nightly rerun | Rerunning reintroduces nondeterminism; also eliminates the window where a merged regression sits inside tolerance. |
| Dataset format | JSONL with per-case asserts | Config-only assertions | Per-case asserts let a single dataset carry mixed judgment modes without multiplying configs. |
| Output format | JSON report + JUnit XML | Stdout only | CI rendering is the difference between "ignored" and "acted on." |
| Determinism policy | temperature 0, seed, pinned judge | Honor system defaults | Flaky gates are worse than no gate; teams mute them. |
| Dataset versioning | Delegated to [[exercise-04-dataset-versioning-and-provenance]] | Inlined | Keeps the gate about gating. |
| Hard-fail tags | Security, prompt-injection, PII | All tags treated equally | A quality-rubric improvement should never be allowed to mask a security regression. |

---

## 4. Validation steps

A gate implementation passes review when:

1. **It runs locally.** `bash eval/scripts/run-gate.sh` executes end-to-end on a developer machine against the committed dataset.
2. **It fails on injected regressions.** Flipping one hard-fail-tagged case from pass to fail in the candidate output causes exit code 1 and the JUnit XML shows the failure.
3. **It passes on no-op builds.** Running the gate with `AGENT_BUILD_REF` set to main's HEAD exits 0.
4. **Tolerances are declared.** Every tag that participates in gating has an explicit tolerance; `_default` is defined.
5. **Hard-fail tags are declared.** The set of hard-fail tags is explicit, auditable, and includes at least security, prompt-injection, and PII categories (NIST RMF MANAGE, OWASP ML Top 10 and MITRE ATLAS cross-walk from [[exercise-01-inspect-harness-template-library]]).
6. **Judge model is pinned.** The config references a specific version string, not an alias.
7. **Baseline update path is one-way.** The baseline is written only after a gated main merge, from the exact artifact the gate validated.
8. **Reproducibility contract is documented.** The README names the three contracts (dataset manifest, pinned judge, build-ref propagation).
9. **CI publishes a report artifact** on both pass and fail, so an engineer can inspect the regression without re-running CI.
10. **Standards mapping exists.** The gate's hard-fail set cites NIST AI RMF MANAGE and the relevant OWASP ML Top 10 and MITRE ATLAS entries via [[exercise-01-inspect-harness-template-library]].

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Runnable config | Config has errors / won't parse | Parses but hard-codes secrets | Parses, no secrets, references pinned versions |
| Comparator logic | Absolute pass-rate threshold | Candidate vs. baseline, single tolerance | Per-tag tolerances + hard-fail tag set |
| Hard-fail tags | Not present | Named but not enforced | Enforced + documented + cross-walked to standards |
| Judge pinning | Floating alias | Version string in a comment | Pinned in config; declared in rubric file |
| Baseline flow | Baseline updated on every run | Updated nightly | Updated only on main merge, from exact gate artifact |
| Dataset wiring | Hard-coded asserts | Per-case asserts, unversioned | Per-case asserts + manifest reference to exercise 04 |
| CI output | Stdout only | JUnit XML | JUnit + JSON report + uploaded artifact |
| Reproducibility | Not documented | Local run documented | Three contracts named (manifest, judge, build-ref) |
| Determinism | Non-zero temperature | Temperature 0 only | Temperature 0 + seed + pinned judge + declared repeat policy |

Pass = 12/18 with no zero on comparator logic, hard-fail tags, or judge pinning.

---

## 6. Common mistakes

- **Gating on absolute pass rate.** The first time the dataset grows or the rubric is tightened, every build "regresses" and the gate is routed around. Baseline-relative is the only durable choice.
- **One tolerance for all tags.** Either security regressions sneak through (tolerance too generous) or rubric-based tags cause flake storms (tolerance too tight). Per-tag is the simplest honest shape.
- **Floating judge-model alias.** The gate's answers quietly change on the vendor's release schedule, and reviewers lose the ability to reproduce yesterday's failure.
- **Rerunning the eval to produce the baseline.** Reintroduces nondeterminism and admits a window where a merged regression hides inside the baseline's own noise.
- **Flaky gates on `temperature > 0` with no seed or repeat policy.** Teams mute flaky gates; a muted gate is worse than no gate.
- **Trading security for quality.** Without hard-fail tags, a build that improves helpfulness by 3% and regresses prompt-injection resistance by 1% passes. That trade is not CI's call to make silently.
- **Hard-coding the dataset in the repo without a manifest.** The dataset drifts; the gate's meaning drifts; reproducing a failure three weeks later is impossible. See [[exercise-04-dataset-versioning-and-provenance]].
- **Gate failures without reproducible output.** A gate that says "FAIL" with no per-case trace trains engineers to retry CI until it is green.
- **Per-PR baseline updates.** Each build calibrates to itself; the gate can never fail. The baseline update must be a separate, gated main-only step.
- **Ignoring provider-side nondeterminism.** Even at temperature 0, some providers return non-identical outputs across calls (tokenizer updates, routing). The tolerance acknowledges that; pretending it does not exist produces flake.

---

## 7. References

- Promptfoo (open-source evaluation runner) — https://www.promptfoo.dev/
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
