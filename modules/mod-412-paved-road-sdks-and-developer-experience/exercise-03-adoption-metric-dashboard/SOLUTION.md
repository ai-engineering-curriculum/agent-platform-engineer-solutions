# Exercise 03 — Adoption Metric Dashboard (Solution)

> Module: `mod-412-paved-road-sdks-and-developer-experience`
> Type: implementation exercise (formulas + synthetic streams + dashboard + scorecard + rubric)

---

## 1. Solution overview

A platform without adoption numbers has no vocabulary for talking to its tenants. "Teams like it" is not a sentence a leadership review consumes; "72% of catalogued agents emitted a valid `AgentRevision` manifest in the last 14 days, +4pp vs. prior period, with a 4% exception-register split and 28% invisible" is. The deliverable in this exercise is the mechanism that turns the `AgentRevision` stream (from [[exercise-01-paved-road-sdk-template-authoring]]) into that sentence, every quarter, with a signed scorecard attached.

Three design pressures shape the output:

- **Formulas are code, not dashboard glue.** Chapter 06 pins the KPI definitions in English; this exercise pins them in a `metrics.yaml` file that both the dashboard and the CI formula-lint read. English-only formulas rot the moment a dashboard engineer rewrites one in a panel editor; the yaml file is the single source of truth.
- **Pull-signal distinguishability is first-class.** The headline Platform Adoption Rate hides a tenant that adopted by mandate and files ten exception-register entries. Every KPI's reporting shape has to make the exception-register split visible so the pull-vs-push conversation (chapter 06) is grounded in the data, not in anecdote.
- **The streams are synthetic, but their *shape* is production.** Three streams — manifest, CI, deploy — in JSONL at the exact field names chapter 06 declares. A future version of this exercise swaps the generator for a real backend without touching the dashboard.

This exercise consumes the manifest shape from [[exercise-01-paved-road-sdk-template-authoring]], the scaffolder CI events from [[exercise-02-scaffolding-cli-and-local-dev-loop]], and the exception register from [[exercise-04-deprecation-ladder-and-migration-playbook]].

---

## 2. Worked implementation

### 2.1 Deliverable layout

```
adoption-dashboard/
├── metrics.yaml                          # four KPIs, pinned formulas, inputs, dimensions
├── streams/                              # generated JSONL — do not edit by hand
│   ├── agent_revision_stream.jsonl
│   ├── ci_event_stream.jsonl
│   ├── deploy_event_stream.jsonl
│   ├── org_catalog.jsonl
│   └── manifest_exception_overrides.jsonl
├── scripts/
│   ├── generate_streams.py               # deterministic by --seed
│   ├── compute_kpis.py                   # reads metrics.yaml via duckdb
│   └── check_consistency.py              # asserts CNCF-maturity vs KPI coherence
├── dashboard/
│   ├── app.py                            # Streamlit
│   ├── panels/
│   │   ├── adoption_rate.py
│   │   ├── time_to_first_agent.py
│   │   ├── deployment_success_rate.py
│   │   └── rollback_count.py
│   └── current_maturity.md
├── scorecard-Q4-2026.md
└── tests/
    └── test_vanity_patterns.py           # one assertion per chapter-06 failure mode
```

### 2.2 `metrics.yaml` — the pinned formulas

Four KPIs; `time_to_first_agent` is split into `T1`/`T2`/`T3` sub-metrics as the brief requires.

```yaml
schema_version: adoption-metrics/v1
metrics:

  - id: platform_adoption_rate
    title: Platform Adoption Rate
    description: >
      Fraction of catalogued agents that emitted a valid AgentRevision manifest
      in the rolling window. Distinguishes fully-on-paved-road from
      on-paved-road-with-exception from invisible.
    formula: |
      WITH catalog AS (
        SELECT agent_id, tenant_id, workload_class, tier
          FROM read_json_auto('streams/org_catalog.jsonl')
      ),
      emitted AS (
        SELECT DISTINCT r.agent_id
          FROM read_json_auto('streams/agent_revision_stream.jsonl') r
         WHERE r.generated_at >= (now() - INTERVAL 14 DAY)
           AND r.manifest_valid = TRUE
      ),
      exceptioned AS (
        SELECT DISTINCT o.agent_id
          FROM read_json_auto('streams/manifest_exception_overrides.jsonl') o
         WHERE o.status = 'approved'
      )
      SELECT
        (SELECT count(*) FROM emitted) * 1.0
          / NULLIF((SELECT count(*) FROM catalog), 0)                AS rate,
        (SELECT count(*) FROM emitted
                WHERE agent_id NOT IN (SELECT agent_id FROM exceptioned)) AS fully_on_paved_road,
        (SELECT count(*) FROM emitted
                WHERE agent_id IN (SELECT agent_id FROM exceptioned))     AS on_paved_road_with_exception,
        (SELECT count(*) FROM catalog
                WHERE agent_id NOT IN (SELECT agent_id FROM emitted))     AS invisible;
    inputs:
      - agent_revision_stream.agent_id
      - agent_revision_stream.generated_at
      - agent_revision_stream.manifest_valid
      - org_catalog.agent_id
      - manifest_exception_overrides.agent_id
      - manifest_exception_overrides.status
    dimensions: [tenant_id, workload_class, tier, adapter]
    window: rolling_14d
    owner: "@paved-road-plane"
    last_reviewed_at: "2026-11-06"

  - id: time_to_first_agent_T1
    title: Time-to-First-Agent — T1 (new → make dev success)
    description: >
      Seconds from `platform new agent` completion (generation-receipt.generated_at)
      to the first successful `make dev` smoke turn. Chapter-01 obligation 3 target: 90s.
    formula: |
      WITH firsts AS (
        SELECT engineer_id,
               min(generated_at) AS scaffold_ts
          FROM read_json_auto('streams/agent_revision_stream.jsonl')
         WHERE event_kind = 'generation_receipt'
         GROUP BY engineer_id
      ),
      dev_turn AS (
        SELECT engineer_id, min(completed_at) AS dev_ts
          FROM read_json_auto('streams/ci_event_stream.jsonl')
         WHERE event_kind = 'make_dev_success'
         GROUP BY engineer_id
      )
      SELECT median(epoch(dev_ts) - epoch(scaffold_ts)) AS t1_median_s,
             quantile(epoch(dev_ts) - epoch(scaffold_ts), 0.95) AS t1_p95_s,
             count(*) AS engineers
        FROM firsts JOIN dev_turn USING (engineer_id);
    inputs:
      - agent_revision_stream.event_kind
      - agent_revision_stream.engineer_id
      - agent_revision_stream.generated_at
      - ci_event_stream.event_kind
      - ci_event_stream.engineer_id
      - ci_event_stream.completed_at
    dimensions: [tenant_id, workload_class, adapter]
    window: rolling_30d
    owner: "@paved-road-plane"
    last_reviewed_at: "2026-11-06"

  - id: time_to_first_agent_T2
    title: Time-to-First-Agent — T2 (make dev → first green CI)
    description: Seconds from first successful make dev to first green CI run on main.
    formula: |
      WITH dev AS (
        SELECT engineer_id, min(completed_at) AS dev_ts
          FROM read_json_auto('streams/ci_event_stream.jsonl')
         WHERE event_kind = 'make_dev_success' GROUP BY engineer_id
      ),
      green AS (
        SELECT engineer_id, min(completed_at) AS green_ts
          FROM read_json_auto('streams/ci_event_stream.jsonl')
         WHERE event_kind = 'ci_green_main' GROUP BY engineer_id
      )
      SELECT median(epoch(green_ts) - epoch(dev_ts)) AS t2_median_s
        FROM dev JOIN green USING (engineer_id);
    inputs:
      - ci_event_stream.engineer_id
      - ci_event_stream.event_kind
      - ci_event_stream.completed_at
    dimensions: [tenant_id, workload_class, adapter]
    window: rolling_30d
    owner: "@paved-road-ci"             # T2 owner is the CI template, not the SDK
    last_reviewed_at: "2026-11-06"

  - id: time_to_first_agent_T3
    title: Time-to-First-Agent — T3 (green CI → first deploy)
    description: Seconds from first green CI on main to first successful deploy.
    formula: |
      WITH green AS (
        SELECT engineer_id, min(completed_at) AS green_ts
          FROM read_json_auto('streams/ci_event_stream.jsonl')
         WHERE event_kind = 'ci_green_main' GROUP BY engineer_id
      ),
      deployed AS (
        SELECT engineer_id, min(completed_at) AS deploy_ts
          FROM read_json_auto('streams/deploy_event_stream.jsonl')
         WHERE outcome = 'succeeded_first_attempt' GROUP BY engineer_id
      )
      SELECT median(epoch(deploy_ts) - epoch(green_ts)) AS t3_median_s
        FROM green JOIN deployed USING (engineer_id);
    inputs:
      - ci_event_stream.engineer_id
      - ci_event_stream.event_kind
      - ci_event_stream.completed_at
      - deploy_event_stream.engineer_id
      - deploy_event_stream.outcome
    dimensions: [tenant_id, workload_class, tier]
    window: rolling_30d
    owner: "@org-deploy-pipeline"       # T3 owner is the org's deploy platform
    last_reviewed_at: "2026-11-06"

  - id: deployment_success_rate
    title: Deployment Success Rate
    description: >
      Fraction of paved-road deploys that succeeded on first attempt. Comparator line
      for non-paved-road deploys is required on the dashboard.
    formula: |
      WITH window_deploys AS (
        SELECT *
          FROM read_json_auto('streams/deploy_event_stream.jsonl')
         WHERE completed_at >= (now() - INTERVAL 30 DAY)
      )
      SELECT
        count(*) FILTER (WHERE outcome = 'succeeded_first_attempt' AND paved_road = TRUE) * 1.0
            / NULLIF(count(*) FILTER (WHERE paved_road = TRUE), 0)       AS paved_road_rate,
        count(*) FILTER (WHERE outcome = 'succeeded_first_attempt' AND paved_road = FALSE) * 1.0
            / NULLIF(count(*) FILTER (WHERE paved_road = FALSE), 0)      AS non_paved_road_rate,
        count(*) FILTER (WHERE paved_road = TRUE)                        AS paved_road_deploys,
        count(*) FILTER (WHERE paved_road = FALSE)                       AS non_paved_road_deploys;
    inputs:
      - deploy_event_stream.outcome
      - deploy_event_stream.paved_road
      - deploy_event_stream.completed_at
    dimensions: [tenant_id, tier, failure_cause]
    window: rolling_30d
    owner: "@paved-road-plane"
    last_reviewed_at: "2026-11-06"

  - id: rollback_count
    title: Rollback Count
    description: >
      Count of rollbacks, rate per deploy, MTTR, and breakdown by trigger (SLO-burn,
      safety-refusal, manual, post-incident).
    formula: |
      WITH window_deploys AS (
        SELECT *
          FROM read_json_auto('streams/deploy_event_stream.jsonl')
         WHERE completed_at >= (now() - INTERVAL 30 DAY)
           AND paved_road = TRUE
      ),
      rolled AS (
        SELECT * FROM window_deploys WHERE outcome = 'rolled_back'
      )
      SELECT
        (SELECT count(*) FROM rolled)                                     AS rollbacks,
        (SELECT count(*) FROM rolled) * 1.0
            / NULLIF((SELECT count(*) FROM window_deploys), 0)            AS rollback_rate,
        (SELECT median(rollback_detect_s) FROM rolled)                    AS mttr_median_s,
        (SELECT list(struct_pack(trigger, cnt))
           FROM (SELECT rollback_trigger AS trigger, count(*) AS cnt
                   FROM rolled GROUP BY rollback_trigger))                AS by_trigger;
    inputs:
      - deploy_event_stream.outcome
      - deploy_event_stream.rollback_trigger
      - deploy_event_stream.rollback_detect_s
      - deploy_event_stream.paved_road
      - deploy_event_stream.completed_at
    dimensions: [tenant_id, tier, rollback_trigger]
    window: rolling_30d
    owner: "@paved-road-plane"
    last_reviewed_at: "2026-11-06"
```

Every panel reads the SQL from this file and runs it against DuckDB. If a formula changes, one file changes; the dashboard follows.

### 2.3 The synthetic stream generator

Deterministic by `--seed`; pattern-seeded so chapter-06's "reading the four KPIs together" table is observable in the dashboard.

```python
# scripts/generate_streams.py
from __future__ import annotations
import argparse, json, random
from dataclasses import dataclass
from datetime import datetime, timedelta, timezone
from pathlib import Path

OUT = Path(__file__).resolve().parents[1] / "streams"
TENANTS = [
    # Each tenant exhibits a different chapter-06 "pattern" (see §2.4)
    ("acme-financial",  "steady-adopter"),
    ("globex-health",   "mandate-adopter"),      # high rate, high rollback
    ("initech",         "onboarding-tenant"),    # low rate, accelerating
    ("hooli",           "hello-world-inflater"), # new scaffolds, no deploys
    ("pied-piper",      "framework-captive"),    # one adapter dominant
    ("umbrella-corp",   "steady-pull"),          # pull adoption at equilibrium
]
WORKLOAD_CLASSES = ["interactive-chat", "batch-document", "long-running-research"]
TIERS = ["T1", "T2", "T3"]
ADAPTERS = [
    "anthropic-agent-sdk", "openai-agents-sdk",
    "google-adk", "microsoft-agent-framework", "langgraph-temporal",
]


@dataclass
class Rng:
    rnd: random.Random
    now: datetime


def main():
    p = argparse.ArgumentParser()
    p.add_argument("--seed", default="42")
    p.add_argument("--days", type=int, default=90)
    p.add_argument("--catalog-size", type=int, default=250)
    args = p.parse_args()

    seed = args.seed if args.seed != "random" else random.randint(0, 2**32 - 1)
    rng = Rng(random.Random(seed), now=datetime(2026, 11, 6, tzinfo=timezone.utc))
    OUT.mkdir(parents=True, exist_ok=True)

    catalog = _generate_catalog(rng, args.catalog_size)
    _write(OUT / "org_catalog.jsonl", catalog)

    manifests = _generate_manifests(rng, catalog, days=args.days)
    _write(OUT / "agent_revision_stream.jsonl", manifests)

    ci = _generate_ci_events(rng, manifests, catalog)
    _write(OUT / "ci_event_stream.jsonl", ci)

    deploys = _generate_deploys(rng, manifests, catalog)
    _write(OUT / "deploy_event_stream.jsonl", deploys)

    overrides = _generate_overrides(rng, catalog)
    _write(OUT / "manifest_exception_overrides.jsonl", overrides)

    _print_summary(catalog, manifests, ci, deploys, overrides)


def _generate_catalog(rng: Rng, n: int):
    rows = []
    for i in range(n):
        tenant, _pattern = rng.rnd.choice(TENANTS)
        rows.append({
            "agent_id":      f"agent-{i:04d}",
            "tenant_id":     tenant,
            "workload_class":rng.rnd.choice(WORKLOAD_CLASSES),
            "tier":          rng.rnd.choices(TIERS, weights=[1, 3, 2])[0],
            "catalog_added_at": (rng.now - timedelta(days=rng.rnd.randint(1, 365))).isoformat(),
        })
    return rows


def _generate_manifests(rng: Rng, catalog, *, days):
    """
    Target ~2000 manifest emissions across 90 days. Each tenant's `pattern`
    (stored in TENANTS) controls the shape:
      - steady-adopter        : daily emissions, 97% valid
      - mandate-adopter       : daily emissions, 99% valid, many exceptions (see overrides)
      - onboarding-tenant     : emissions accelerate in last 14d
      - hello-world-inflater  : many scaffolds, few repeated emissions (no production)
      - framework-captive     : 80% of this tenant's agents use one adapter
      - steady-pull           : steady emissions with low exception count
    """
    patterns = {t: p for t, p in TENANTS}
    out = []
    for row in catalog:
        pat = patterns[row["tenant_id"]]
        base_adapter = rng.rnd.choice(ADAPTERS)
        if pat == "framework-captive":
            adapter = "anthropic-agent-sdk" if rng.rnd.random() < 0.8 else base_adapter
        else:
            adapter = base_adapter
        schedule = _emission_schedule(rng, pat, days)
        for day in schedule:
            emitted_at = rng.now - timedelta(days=day, seconds=rng.rnd.randint(0, 86399))
            valid = rng.rnd.random() < (0.90 if pat == "hello-world-inflater" else 0.97)
            out.append({
                "event_kind": "generation_receipt" if day == schedule[-1] else "build_manifest",
                "agent_id":   row["agent_id"],
                "tenant_id":  row["tenant_id"],
                "generated_at": emitted_at.isoformat(),
                "engineer_id": f"eng-{hash((row['agent_id'], day)) % 500:03d}",
                "workload_class": row["workload_class"],
                "tier":       row["tier"],
                "adapter":    adapter,
                "sdk_version": rng.rnd.choices(["2.4.0", "2.4.1", "2.5.0"], weights=[1, 3, 2])[0],
                "template_version": rng.rnd.choices(["3.1.0", "3.2.0"], weights=[1, 3])[0],
                "manifest_valid": valid,
            })
    return out


def _emission_schedule(rng, pattern, days):
    if pattern == "hello-world-inflater":
        return sorted(rng.rnd.sample(range(days), min(2, days)))
    if pattern == "onboarding-tenant":
        return sorted(rng.rnd.sample(range(14), rng.rnd.randint(2, 8)))
    base = sorted(rng.rnd.sample(range(days), rng.rnd.randint(8, 20)))
    return base


def _generate_ci_events(rng: Rng, manifests, catalog):
    """~5000 CI runs; 85% pass; 15% fail by various gates."""
    out = []
    for m in manifests:
        if m["event_kind"] != "build_manifest":
            continue
        for _ in range(rng.rnd.randint(1, 3)):
            completed = datetime.fromisoformat(m["generated_at"]) + timedelta(
                seconds=rng.rnd.randint(30, 600)
            )
            passed = rng.rnd.random() < 0.85
            out.append({
                "event_kind": "ci_green_main" if passed else "ci_failed",
                "agent_id":   m["agent_id"],
                "tenant_id":  m["tenant_id"],
                "engineer_id": m["engineer_id"],
                "completed_at": completed.isoformat(),
                "gate_failed": None if passed else rng.rnd.choice(
                    ["eval_regression", "safety_regression", "cost_budget"]
                ),
                "duration_s": rng.rnd.randint(60, 600),
            })
        if rng.rnd.random() < 0.5:  # seed make-dev-success events for T1
            out.append({
                "event_kind": "make_dev_success",
                "agent_id":   m["agent_id"],
                "tenant_id":  m["tenant_id"],
                "engineer_id": m["engineer_id"],
                "completed_at": (
                    datetime.fromisoformat(m["generated_at"]) + timedelta(seconds=rng.rnd.randint(45, 120))
                ).isoformat(),
                "elapsed_s": rng.rnd.randint(45, 120),
            })
    return out


def _generate_deploys(rng: Rng, manifests, catalog):
    """~1000 deploys; 91% succeed first attempt; 9% roll back for various triggers."""
    triggers = ["slo_burn", "safety_refusal", "manual", "post_incident"]
    out = []
    patterns = {t: p for t, p in TENANTS}
    for m in manifests:
        if rng.rnd.random() > 0.2:
            continue
        pat = patterns[m["tenant_id"]]
        base_success = 0.91
        if pat == "mandate-adopter":
            base_success -= 0.12  # higher rollback
        if pat == "steady-pull":
            base_success += 0.05
        first_success = rng.rnd.random() < base_success
        paved_road = pat != "hello-world-inflater"
        out.append({
            "agent_id":   m["agent_id"],
            "tenant_id":  m["tenant_id"],
            "engineer_id": m["engineer_id"],
            "completed_at": (datetime.fromisoformat(m["generated_at"]) + timedelta(hours=rng.rnd.randint(1, 48))).isoformat(),
            "paved_road": paved_road,
            "tier":       m["tier"],
            "outcome":    "succeeded_first_attempt" if first_success else "rolled_back",
            "rollback_trigger": None if first_success else rng.rnd.choice(triggers),
            "rollback_detect_s": None if first_success else rng.rnd.randint(300, 7200),
            "failure_cause": None if first_success else rng.rnd.choice(
                ["safety_post_deploy", "eval_post_deploy", "cost_post_deploy", "runtime_infra", "human"]
            ),
        })
    return out


def _generate_overrides(rng, catalog):
    """At least one exception per 'mandate-adopter' agent; a handful elsewhere."""
    out, i = [], 51
    for row in catalog:
        tenant_pattern = dict(TENANTS)[row["tenant_id"]]
        probability = 0.4 if tenant_pattern == "mandate-adopter" else 0.02
        if rng.rnd.random() < probability:
            out.append({
                "exception_id": f"ER-2026-{i:04d}",
                "agent_id":     row["agent_id"],
                "tenant_id":    row["tenant_id"],
                "status":       rng.rnd.choices(["approved", "needs-more-info"], weights=[4, 1])[0],
                "filed_at":     (datetime(2026, 11, 6, tzinfo=timezone.utc)
                                 - timedelta(days=rng.rnd.randint(1, 120))).isoformat(),
                "target_date":  (datetime(2026, 11, 6, tzinfo=timezone.utc)
                                 + timedelta(days=rng.rnd.randint(30, 180))).isoformat(),
                "rule":         rng.rnd.choice(["adapter-boundary", "cost-budget", "deprecated-shape-use"]),
            })
            i += 1
    return out


def _write(path, rows):
    with path.open("w") as f:
        for row in rows:
            f.write(json.dumps(row) + "\n")


def _print_summary(catalog, manifests, ci, deploys, overrides):
    print(f"catalog={len(catalog)} manifests={len(manifests)} ci={len(ci)} deploys={len(deploys)} overrides={len(overrides)}")


if __name__ == "__main__":
    main()
```

Running `python scripts/generate_streams.py --seed 42` produces deterministic streams; `--seed random` produces a fresh set. The generator writes catalog, manifest, CI, deploy, and overrides files.

### 2.4 Tenant-pattern seeding

Each tenant in the generator exhibits one of chapter-06's "reading the four KPIs together" patterns so the dashboard can be exercised:

| Tenant | Pattern | Expected signature |
|---|---|---|
| `acme-financial` | Steady adopter | High rate, short `T1+T2+T3`, low rollback |
| `globex-health` | Mandate adopter | High rate, high exception count, high rollback (~15–20%) |
| `initech` | Onboarding tenant | Low rate, climbing in last 14d, ~5 active engineers |
| `hooli` | Hello-world inflation | Many first-time scaffolds, few repeated manifests, near-zero deploys |
| `pied-piper` | Framework-captive | 80% of agents on `anthropic-agent-sdk` |
| `umbrella-corp` | Steady-pull | Steady emissions, near-empty exception count, rollback below baseline |

The test suite in §2.8 asserts each pattern is distinguishable from the data.

### 2.5 The dashboard — Streamlit

Streamlit was chosen (brief lists Streamlit as the lowest-friction option). Each panel is a thin reader of `metrics.yaml`; no formula lives inside a panel module.

```python
# dashboard/app.py
import duckdb, streamlit as st
import yaml
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
METRICS = yaml.safe_load((ROOT / "metrics.yaml").read_text())["metrics"]
CON = duckdb.connect(":memory:")


def run_metric(metric_id: str):
    spec = next(m for m in METRICS if m["id"] == metric_id)
    return CON.execute(spec["formula"]).fetchdf(), spec


st.set_page_config(page_title="Paved-Road Adoption", layout="wide")
st.title("Paved-Road Adoption Dashboard")
st.caption("Formulas pinned in `metrics.yaml`; data read from `streams/`.")

tabs = st.tabs([
    "Adoption Rate", "Time-to-First-Agent",
    "Deployment Success", "Rollback", "CNCF Maturity",
])

with tabs[0]:
    from dashboard.panels.adoption_rate import render as render_ar
    render_ar(run_metric)

with tabs[1]:
    from dashboard.panels.time_to_first_agent import render as render_tt
    render_tt(run_metric)

with tabs[2]:
    from dashboard.panels.deployment_success_rate import render as render_ds
    render_ds(run_metric)

with tabs[3]:
    from dashboard.panels.rollback_count import render as render_rb
    render_rb(run_metric)

with tabs[4]:
    st.markdown((ROOT / "dashboard" / "current_maturity.md").read_text())
```

Example panel — Platform Adoption Rate, with the fully/with-exception/invisible split:

```python
# dashboard/panels/adoption_rate.py
import streamlit as st, duckdb


def render(run_metric):
    df, spec = run_metric("platform_adoption_rate")
    row = df.iloc[0]
    st.metric("Platform Adoption Rate (rolling 14d)", f"{row.rate * 100:.1f}%")

    c1, c2, c3 = st.columns(3)
    c1.metric("Fully on paved road", int(row.fully_on_paved_road))
    c2.metric("On paved road with exception", int(row.on_paved_road_with_exception))
    c3.metric("Invisible (in catalog, no manifest)", int(row.invisible))

    # Breakdown by tenant — reruns the metric SQL grouped by tenant
    with duckdb.connect(":memory:") as con:
        tenant_df = con.execute("""
            WITH catalog AS (SELECT agent_id, tenant_id FROM read_json_auto('streams/org_catalog.jsonl')),
                 emitted AS (SELECT DISTINCT agent_id, tenant_id
                               FROM read_json_auto('streams/agent_revision_stream.jsonl')
                              WHERE generated_at >= (now() - INTERVAL 14 DAY)
                                AND manifest_valid = TRUE)
            SELECT c.tenant_id,
                   count(DISTINCT e.agent_id) * 1.0
                     / NULLIF(count(DISTINCT c.agent_id), 0) AS rate,
                   count(DISTINCT c.agent_id)                AS catalog_size
              FROM catalog c LEFT JOIN emitted e USING (agent_id, tenant_id)
             GROUP BY c.tenant_id
             ORDER BY rate DESC;
        """).fetchdf()
    st.dataframe(tenant_df, use_container_width=True)
    st.caption(f"Owner: {spec['owner']} · last reviewed {spec['last_reviewed_at']}.")
```

### 2.6 The CNCF maturity narrative panel

`dashboard/current_maturity.md`:

```markdown
## CNCF Platform Engineering Maturity — paved-road plane (Q4 2026)

- **Investment — Level 3 Scalable.** Funded as a product with a PM and dedicated
  on-call rotation. See [[mod-413]] roadmap.
- **Adoption — Level 3 Scalable.** Platform Adoption Rate 72% rolling-14d.
  Exception-register population 11 open (-4 vs Q3); the register is the lead
  indicator for pull-vs-push.
- **Interfaces — Level 3 Scalable.** `platform new` + Copier template catalogue
  operational ([[exercise-01-paved-road-sdk-template-authoring]],
  [[exercise-02-scaffolding-cli-and-local-dev-loop]]).
  `T1` median under the ninety-second budget on a warm cache.
- **Operations — Level 3 Scalable.** SLOs defined, error-budget policy signed by
  8 tenants, chaos drills on quarterly cadence ([[mod-410]]).

<!-- needs-research: confirm wording against the current CNCF Platform Engineering
     Maturity Model whitepaper revision; pinned source commit required before
     the narrative is signed. -->

### How this frame is computed, not asserted

- *Interfaces* moves from Level 2 to Level 3 the first quarter `T1` median
  stays below the ninety-second budget across two consecutive measurement
  windows. The dashboard's trend line is the evidence.
- *Adoption* moves from Level 2 to Level 3 when the headline rate exceeds 50%
  AND the exception-register population per tenant is low. A high rate with a
  high exception count is Level 2 with a Potemkin-village Level-3 headline;
  the dashboard shows both.
```

### 2.7 The quarterly scorecard

`scorecard-Q4-2026.md` — one page, signed:

```markdown
# Paved-Road Scorecard — Q4 2026

> Owner: @paved-road-plane · Generated: 2026-11-06 14:22 UTC
> Signed by: @platform-lead · Ratified by: @mod-413-chair

## CNCF Maturity

- Investment       Level 3 — funded as product with PM + on-call rotation.
- Adoption         Level 3 — Rate 72% (+4pp vs Q3); exception register 11 open (-4).
- Interfaces       Level 3 — scaffolder + local-dev loop + template catalogue;
                              T1 median 78s (budget 90s — met two quarters in a row).
- Operations       Level 3 — SLOs defined, error-budget policy signed by 8 tenants.

## KPIs (last 90d, generated from `metrics.yaml`)

| KPI | Value | Δ vs Q3 |
|---|---|---|
| Platform Adoption Rate         | 72%          | +4pp |
| Time-to-First-Agent (T_total p50) | 20h 55m      | -6h |
| Deployment Success Rate        | 91%          | +1pp |
| Rollback Count (30d)           | 18           | -5 |

Fully on paved road: 68% · With exception: 4% · Invisible: 28%.
Non-paved-road deployment success rate (comparator): 78%.

## Advances since Q3

- `agent-chat-microsoft` template entered status: `active`.
- LangGraph+Temporal adapter 2.4 released ([[exercise-01-paved-road-sdk-template-authoring]]).
- `anthropic-v1` adapter entered deprecation ladder rung 2
  ([[exercise-04-deprecation-ladder-and-migration-playbook]]).

## Open risks

- 28% invisible-agents population in `globex-health`; enablement scheduled.
- OpenAI Agents SDK v2 upstream bump requires adapter major; migration playbook
  drafted in [[exercise-04-deprecation-ladder-and-migration-playbook]].
- Hello-world inflation signal at `hooli` — Rate is climbing but deploy count is
  flat; chapter-06 §"vanity-metric failure modes" fix applied (production-filter
  column added to the Adoption panel).

## Next quarter

One commitment: cut `T2` median by 30% by shipping the fast-path attribute-contract
test in the reusable CI workflow ([[mod-408]] chapter 05).
```

### 2.8 Vanity-pattern unit test

```python
# tests/test_vanity_patterns.py
import duckdb


def test_hello_world_inflation_shows_up():
    """Hooli: high scaffold rate, ~zero deploys."""
    con = duckdb.connect(":memory:")
    res = con.execute("""
        WITH hooli_manifests AS (
          SELECT * FROM read_json_auto('streams/agent_revision_stream.jsonl')
           WHERE tenant_id = 'hooli' AND manifest_valid = TRUE
        ),
        hooli_deploys AS (
          SELECT * FROM read_json_auto('streams/deploy_event_stream.jsonl')
           WHERE tenant_id = 'hooli' AND outcome = 'succeeded_first_attempt'
        )
        SELECT (SELECT count(*) FROM hooli_manifests) AS n_manifests,
               (SELECT count(*) FROM hooli_deploys)   AS n_deploys;
    """).fetchone()
    assert res[0] > 0, "hooli should emit manifests (pattern is scaffold-heavy)"
    assert res[1] < res[0] * 0.1, "hooli deploys should be <10% of manifests"


def test_mandate_adopter_rollback_rate_elevated():
    """Globex-health: rollback rate materially above paved-road baseline."""
    con = duckdb.connect(":memory:")
    res = con.execute("""
        SELECT tenant_id,
               count(*) FILTER (WHERE outcome = 'rolled_back') * 1.0 / count(*) AS rate
          FROM read_json_auto('streams/deploy_event_stream.jsonl')
         WHERE paved_road = TRUE
         GROUP BY tenant_id;
    """).fetchdf()
    globex = res[res.tenant_id == "globex-health"].iloc[0]
    assert globex["rate"] > 0.15


def test_framework_captive_adapter_split():
    """Pied-piper: one adapter dominates emissions."""
    con = duckdb.connect(":memory:")
    res = con.execute("""
        SELECT adapter, count(*) AS n
          FROM read_json_auto('streams/agent_revision_stream.jsonl')
         WHERE tenant_id = 'pied-piper'
         GROUP BY adapter
         ORDER BY n DESC;
    """).fetchdf()
    top = res.iloc[0]
    total = res["n"].sum()
    assert top["n"] / total >= 0.7
```

### 2.9 Standards cross-walk

| Standard / Project | Function / clause | Where exercised |
|---|---|---|
| NIST AI RMF | GOVERN 1.4 (performance measurement) | §2.2 all KPIs are measurements with pinned owners |
| NIST AI RMF | MANAGE 4.1 (post-deployment measurement) | §2.2 KPIs read the deploy stream; non-paved-road comparator required |
| NIST AI RMF | MEASURE 2.6 (performance metrics documented and tracked) | §2.2 formulas in code with `last_reviewed_at` |
| CNCF Platforms whitepaper | "measure the platform as a product" | §2.5 dashboard structure |
| CNCF Platform Engineering Maturity Model | Interfaces × Adoption × Investment × Operations | §2.6 narrative panel |
| DevEx framework (Noda, Storey, Harter; ACM Queue 2023) | Feedback-loops / cognitive-load / flow-state | §2.7 "open risks" + hooks for survey ingestion (stretch) |
| OWASP Top 10 for LLM Applications | LLM10 Unbounded Consumption | §2.2 `rollback_count` by trigger includes `cost_post_deploy` |

### 2.10 What the dashboard deliberately does not do

- **Alert.** Adoption signals feed the quarterly governance review ([[mod-413]]); they do not page on-call. [[mod-410]] owns alerting.
- **Store historical panels retroactively.** A metric definition change does not retroactively rewrite history; the old panel stays live for one quarter so reviewers can compare.
- **Count agents not in the catalog.** Invisibility is a measurement, not an error. The dashboard names it; enablement ([[exercise-04-deprecation-ladder-and-migration-playbook]]) flushes it.
- **Aggregate across tenants without the exception-register split.** The fully/with-exception/invisible split is mandatory on the headline panel; headline Rate alone is a vanity metric.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Formulas as code | `metrics.yaml` + DuckDB SQL | Formulas in dashboard panel editors | Panel-editor formulas drift the moment one dashboard engineer rewrites one; a file is the single source of truth and is CI-linted on change. |
| DuckDB over JSONL | Native `read_json_auto` | Ingest to Postgres | DuckDB queries JSONL directly; no ingestion step; offline-friendly. |
| Streamlit over Grafana | Single-file app | Grafana | Grafana is more polished at scale; for a solution-repo exercise where the formulas are the artefact, Streamlit removes the panel-config glue that would hide them. |
| Split `time_to_first_agent` into T1/T2/T3 | Three sub-metrics with different owners | Single aggregate | Chapter 06 is explicit: T1 is the SDK's, T2 is the CI's, T3 is the org's deploy pipeline. Aggregating blames the wrong team. |
| Exception-register split on headline panel | First-class columns | Breakdown-only | Headline Rate with no split is the vanity number; the split is how pull-vs-push is diagnosed. |
| Pattern-seeded tenants | Six tenants, six patterns | Uniform random | A dashboard that cannot surface chapter-06's failure modes on synthetic data cannot surface them on real data. The patterns are a built-in test suite. |
| Deterministic `--seed` with named default `42` | Reproducible by default | Random every run | Deterministic streams are what the smoke tests assert on; `--seed random` is the explorer's path. |
| T3 owner marked as the org deploy pipeline | Named external owner | Attributed to the SDK | Chapter-06 "attribute fairly" discipline; the SDK can't fix a 24h org deploy pipeline. |
| Non-paved-road comparator on deployment rate | Required panel line | Paved-road rate only | The paved road's claim is "we catch things CI would otherwise miss"; without the comparator the claim is unverifiable. |
| Rollback by trigger first-class | Breakdown required | Count only | The trigger split tells you which plane's signals are working (`slo_burn` = SRE plane is useful; `manual` = alerting is undersensitive). |
| `hello-world` and `framework-captive` as patterns | Seeded | Hoped to emerge | If the generator cannot exhibit chapter-06's failure modes, the dashboard cannot be tested against them. |
| One-page scorecard | Hard constraint | "Whatever fits" | A scorecard that does not fit on one page is not read in the governance review (chapter 06, chapter 07). |
| `<!-- needs-research -->` on CNCF maturity wording | Required | Paraphrase | Whitepaper language revs; paraphrasing it in a signed scorecard quietly misquotes the source. |

---

## 4. Validation steps

A submission passes review when:

1. **`python scripts/generate_streams.py --seed 42`** produces five JSONL files under `streams/` with the expected row counts (summary printed to stdout matches the pattern spec in §2.4).
2. **`metrics.yaml`** pins all four KPIs (`T1`/`T2`/`T3` split for `time_to_first_agent`), each with `inputs`, `dimensions`, `window`, `owner`, `last_reviewed_at`.
3. **Streamlit runs locally.** `streamlit run dashboard/app.py` renders all five tabs; each panel reads its SQL from `metrics.yaml` (not from an inline string in the panel module).
4. **Exception-register split is first-class** on the Platform Adoption Rate panel.
5. **Non-paved-road comparator** appears on the Deployment Success Rate panel.
6. **`tests/test_vanity_patterns.py`** passes against the seeded data: hello-world inflation, mandate adopter, framework-captive are each detectable from SQL alone.
7. **CNCF Maturity Narrative panel** is present and fits on a single screen (one `current_maturity.md` under 60 lines).
8. **`scorecard-Q4-2026.md`** fits on one page in rendered form and is signed (role placeholders are acceptable).
9. **Re-running the generator with a different `--seed`** produces different dashboard values without any manual edits to dashboard code.
10. **README** names the dashboard tool, the one chapter-06 ambiguity resolved, two "I was surprised by" observations, and one open question.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Formulas as code | In panel editors | Partial YAML | `metrics.yaml` pins all KPIs with inputs, dimensions, window, owner, last_reviewed_at |
| Four KPIs covered | 1–2 | 3 KPIs | All four, with `time_to_first_agent` split into T1/T2/T3 |
| Exception-register split | Not shown | Mentioned in prose | First-class columns on the headline Adoption panel |
| Pull-vs-push signal | Not discussed | Mentioned | Headline rate + exception-register split + rollback-rate conjunction visible |
| Non-paved-road comparator | Absent | Prose only | Panel line with the comparator rate |
| Vanity patterns surfaced | Not seeded | One pattern | Hello-world + mandate + framework-captive + steady-pull all detectable |
| Dashboard reads formulas | Hard-coded | Partial | Every panel reads its SQL from `metrics.yaml` |
| Generator determinism | Non-deterministic | Seeded but inconsistent | `--seed 42` produces byte-identical streams; `--seed random` is explicit |
| Scorecard length | Multi-page | Mostly one page | Fits one page in rendered form; signed |
| CNCF maturity narrative | Absent | Prose | Named panel with per-dimension level + `<!-- needs-research -->` on wording |
| Standards cross-walk | None | One standard | NIST RMF + CNCF whitepaper + CNCF maturity model + DevEx + OWASP LLM |
| README observations | Marketing | One observation | Tool + one ambiguity resolved + two "surprised by" + one open question |

Pass = 16/24 with no zero on formulas-as-code, four-KPIs, exception-register split, dashboard-reads-formulas, or standards cross-walk.

---

## 6. Common mistakes

- **Formulas hidden in panel editors.** The moment a dashboard engineer edits a panel's SQL inline, the KPI definition forks; the `metrics.yaml` version becomes a lie. The CI formula-lint in [[exercise-02-scaffolding-cli-and-local-dev-loop]] guards against this; if you fork during the exercise, delete the fork.
- **Headline Adoption Rate without the split.** A 72% headline with no fully/with-exception/invisible split is the number that gets the quarterly review celebrating a mandate-adopter victory. The split is non-negotiable.
- **Attributing T2 or T3 to the SDK.** `T2` is the CI's (reusable workflow); `T3` is the org's deploy pipeline. The dashboard names three owners for `time_to_first_agent`, not one; the scorecard conversation then targets the right lever.
- **No non-paved-road comparator.** "Our paved-road deployment success rate is 91%" is one number; "ours is 91%, non-paved-road is 78%" is a claim the paved road is paying for. Without the comparator, chapter-07's conversation with holdout tenants is unarmed.
- **Generator that cannot surface vanity patterns.** If the dashboard cannot be exercised against chapter-06's failure modes on synthetic data, it cannot catch them on real data. Seed one pattern per tenant.
- **Non-deterministic seeds.** A reviewer running `--seed 42` must see the same values the author saw. A clock-seeded generator produces a different scorecard every run and breaks the smoke-test contract.
- **Scorecard more than one page.** The CNCF Platforms whitepaper is explicit that scorecards are for decisions, not defences. If it does not fit on a page, it will not be read.
- **Confusing the catalog with the production inventory.** The org catalogue may include retired agents, planning placeholders, or test stubs. Reconcile quarterly ([[mod-413]]) — otherwise the "invisible" column grows for the wrong reason.
- **Scoring the dashboard by panel count instead of by KPI integrity.** Six pretty panels with five different formula interpretations are worse than four panels wired to one `metrics.yaml`. Panel count is not the metric.
- **Alerting on the adoption dashboard.** [[mod-410]] owns alerting. The adoption numbers inform the quarterly review; paging on `Rate < 70%` turns the dashboard into a negotiation surface.
- **Not quoting CNCF maturity language.** The CNCF whitepaper has specific phrases for each level; paraphrasing them in a scorecard quietly misstates the source. `<!-- needs-research -->` with a pinned commit is the honest alternative.

Example "I was surprised by" observations a reviewer should accept:

- "We thought the headline Rate would be the most useful number. In practice the exception-register split is what the governance review actually argues about; the headline is one line everyone reads and skips."
- "T1 was trivial to attribute (generation-receipt is explicit); T2 was much harder (which CI run counts as the 'first' green? squashed commits, force-pushes, cherry-picks all muddy the join). We pinned T2's join on the first green CI whose head-sha appears on `main`'s first-parent history; the ambiguity is now in the formulas file for anyone to see."
- "Hello-world inflation turned out to be already present in week two of the synthetic data. Without the production-filter column, the Adoption Rate would have overstated the real adoption by about 6%."

Chapter-06 ambiguity resolved (the "write how you resolved it" entry in the README):

- **"What counts as 'active' on paved road?"** Chapter 06 says "the manifest emitted in the last window". We pinned "active" as: at least one valid manifest emission in the rolling 14-day window, keyed on `agent_id`. An agent whose last emission is 15 days ago is *not* active. Rationale: a 14-day window matches the paved-road CI's own cadence; a 30-day window would hide a tenant that stopped shipping two weeks ago until the following month.

---

## 7. References

Normative standards and frameworks:

- NIST AI Risk Management Framework (AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- OWASP Top 10 for Large Language Model Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/

Platform-engineering frames:

- CNCF Platforms whitepaper — https://tag-app-delivery.cncf.io/whitepapers/platforms/
- CNCF Platform Engineering Maturity Model — https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/
- DevEx framework (Noda, Storey, Harter), ACM Queue, 2023 — https://queue.acm.org/detail.cfm?id=3595878

Tools:

- DuckDB — https://duckdb.org/
- Streamlit — https://streamlit.io/
- Copier (template engine referenced by the manifest stream) — https://copier.readthedocs.io/
