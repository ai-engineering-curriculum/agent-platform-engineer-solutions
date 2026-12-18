# Exercise 04 — Fleet Cost and Latency Dashboard (Solution)

> Module: `mod-408-observability-and-opentelemetry-for-agents`
> Type: implementation exercise (dashboard-as-code + SLOs + alert rules + decision rationale + rubric)

---

## 1. Solution overview

Once the fleet emits conformant OpenTelemetry GenAI telemetry (exercises 01–03), the platform owes its operators and tenants a **fleet view**: what the agents cost, how slow they are, and which combinations of tenant / agent / model / route are driving the anomalies. Without that view, the oncall is reading per-service traces; with it, the oncall can ask "what changed in the last hour" and get an answer.

The deliverable is a **fleet cost and latency dashboard**, delivered as code so it is reviewable, diffable, and version-controlled with the SDK. It includes:

- **One overview dashboard** keyed on the questions the oncall and the platform PM ask every morning (cost per tenant, p95 latency per agent, error rate by model, token spend by route, cache hit rate).
- **Drill-down dashboards** for a single tenant, a single agent, and a single model.
- **SLO definitions** for the user-facing agent latency and the internal LLM-call duration, with multi-window multi-burn-rate alerts (the pattern from Google's SRE Workbook).
- **Alert rules** for cost and error signals that do not fit the SLO model (e.g., per-tenant daily spend ceiling, model-outage indicator).
- **Cardinality guardrails** that keep the dashboards fast and prevent any panel from fanning out to a long-tail unit (end-user IDs, conversation IDs).

The panels are expressed in Prometheus Query Language (PromQL) against the metrics defined in [[exercise-01-otel-genai-attribute-mapping-for-an-agent]] §2.4 and [[exercise-03-telemetry-conformance-test-contract]] `schema/metrics.yaml`. Any Prometheus-compatible backend works: self-hosted Prometheus, Grafana Mimir, VictoriaMetrics, Amazon Managed Prometheus, or a Tempo+Mimir stack. The dashboards themselves are expressed as Grafana JSON models in the worked example, but the queries are the portable artifact.

---

## 2. Worked implementation

### 2.1 Metrics the dashboard consumes

All metrics below originate in the schema from exercise-01 §2.4 and are enforced by exercise-03.

| Metric | Instrument | Unit | Core attributes |
|---|---|---|---|
| `gen_ai.client.token.usage` | histogram | `{token}` | `gen_ai.system`, `gen_ai.request.model`, `gen_ai.operation.name`, `gen_ai.token.type` |
| `gen_ai.client.operation.duration` | histogram | `s` | `gen_ai.system`, `gen_ai.request.model`, `gen_ai.operation.name`, `error.type` |
| `agentplatform.agent.run.duration` | histogram | `s` | `gen_ai.agent.name`, `agentplatform.tenant.id`, `agentplatform.run.outcome`, `agentplatform.agent.build_ref` |
| `agentplatform.agent.cost.usd` | counter | `USD` | `gen_ai.agent.name`, `agentplatform.tenant.id`, `gen_ai.request.model`, `agentplatform.gateway.route` |
| `agentplatform.tool.calls` | counter | `{call}` | `gen_ai.tool.name`, `agentplatform.tool.outcome`, `agentplatform.tool.sandbox.profile` |

The OpenTelemetry Prometheus exporter encodes histograms as `_bucket`, `_count`, `_sum` series and replaces dots in attribute names with underscores (per the OTel/Prometheus interop spec). All PromQL below uses the transformed names (e.g., `gen_ai_request_model`).

### 2.2 Overview dashboard — "Fleet overview"

Six panels. Each panel answers one specific question that is otherwise expensive to answer.

#### Panel 1 — Agent run p95 latency by agent

**Question.** For each agent, what is the current user-perceived p95 latency?

```promql
histogram_quantile(
  0.95,
  sum by (gen_ai_agent_name, le) (
    rate(agentplatform_agent_run_duration_seconds_bucket[5m])
  )
)
```

Legend: `{{gen_ai_agent_name}}`. One line per agent. Threshold: alert when any agent's p95 is above its SLO objective (§2.4).

#### Panel 2 — Agent run success rate by agent

**Question.** For each agent, what fraction of runs are succeeding right now?

```promql
sum by (gen_ai_agent_name) (
  rate(agentplatform_agent_run_duration_seconds_count{agentplatform_run_outcome="success"}[5m])
)
/
sum by (gen_ai_agent_name) (
  rate(agentplatform_agent_run_duration_seconds_count[5m])
)
```

Legend: `{{gen_ai_agent_name}}`. Y axis percent. Use the histogram's `_count` series (every run emits one data point) as the denominator so one agent's failures do not get rolled into another's.

#### Panel 3 — Cost per tenant (24h)

**Question.** Which tenants are most expensive today?

```promql
sort_desc(
  sum by (agentplatform_tenant_id) (
    increase(agentplatform_agent_cost_usd_total[24h])
  )
)
```

`increase()` on a counter is the right aggregator over a rolling window. `sort_desc` makes the top-N scannable; a table-visualization limits the panel to the top 20 so large multi-tenant fleets do not render a thousand rows.

#### Panel 4 — Top token-consuming routes

**Question.** Which (route, model) combinations are burning tokens?

```promql
topk(
  10,
  sum by (agentplatform_gateway_route, gen_ai_request_model, gen_ai_token_type) (
    rate(gen_ai_client_token_usage_tokens_sum[5m])
  )
)
```

Legend: `{{agentplatform_gateway_route}} · {{gen_ai_request_model}} · {{gen_ai_token_type}}`. The platform's routing changes can be seen here within one scrape interval of a rollout.

#### Panel 5 — LLM call duration p99 by model

**Question.** Which models are degrading on the provider side?

```promql
histogram_quantile(
  0.99,
  sum by (gen_ai_system, gen_ai_request_model, le) (
    rate(gen_ai_client_operation_duration_seconds_bucket{gen_ai_operation_name="chat"}[5m])
  )
)
```

Legend: `{{gen_ai_system}} · {{gen_ai_request_model}}`. One line per (provider, model). A sudden regression here is a provider-side signal, not an agent-side one.

#### Panel 6 — Prompt-cache hit rate by route

**Question.** Is the prompt cache (mod-406 exercise 03) earning its keep?

```promql
sum by (agentplatform_gateway_route) (
  rate(agentplatform_gateway_cache_events_total{status="hit"}[5m])
)
/
sum by (agentplatform_gateway_route) (
  rate(agentplatform_gateway_cache_events_total[5m])
)
```

If this metric is missing, mod-406's instrumentation is incomplete — the panel degrades to "No Data" and the SLO defined in §2.4 is not valid for those routes.

### 2.3 Drill-down dashboards

The overview is scannable; drill-downs are the forensic layer. Each drill-down is a copy of the overview with a selector at the top and a different set of panels.

#### 2.3.1 Tenant drill-down (variable: `tenant`)

Grafana template variable:

```
$tenant = label_values(agentplatform_agent_run_duration_seconds_count, agentplatform_tenant_id)
```

Panels:

- **Daily spend vs. budget.** `increase(agentplatform_agent_cost_usd_total{agentplatform_tenant_id="$tenant"}[24h])` with a horizontal line at the tenant's daily budget from the quota table.
- **Run outcomes stacked.** `sum by (agentplatform_run_outcome) (rate(agentplatform_agent_run_duration_seconds_count{agentplatform_tenant_id="$tenant"}[5m]))` — stacked area, one series per outcome enum value from exercise-03.
- **Token mix by model.** `sum by (gen_ai_request_model, gen_ai_token_type) (rate(gen_ai_client_token_usage_tokens_sum{agentplatform_tenant_id="$tenant"}[5m]))`.
- **Tool error rate.** `sum by (gen_ai_tool_name) (rate(agentplatform_tool_calls_total{agentplatform_tenant_id="$tenant", agentplatform_tool_outcome!="ok"}[5m]))`.

Note on cardinality: `agentplatform_tenant_id` is a required label on the three metrics used above. The variable selector is bounded by the enforced set of tenants, not a free string.

#### 2.3.2 Agent drill-down (variables: `agent`, `build_ref`)

Panels:

- **Run-duration heatmap.** Grafana heatmap built on `agentplatform_agent_run_duration_seconds_bucket{gen_ai_agent_name="$agent"}`. A heatmap reveals bimodal distributions the p95 line hides.
- **Build comparison.** `agent.run.duration` compared across up to three `build_ref` values, selectable by the second variable. Deploys a new build at 14:03 and the oncall sees the shift at 14:04.
- **Model mix for this agent.** `sum by (gen_ai_request_model) (rate(gen_ai_client_operation_duration_seconds_count{gen_ai_operation_name="chat", agentplatform_agent_name="$agent"}[5m]))` — Wait: the chat metric does not carry `agentplatform_agent_name` by default. **Correction**: the attribute is not on `gen_ai.client.*` metrics (they are gateway-side, not agent-side). To relate chat calls to an agent, join through exemplars or through an auxiliary counter `agentplatform.agent.llm.calls` that the platform adds explicitly; the exercise-01 mapping already recommends it for this reason. In practice teams either accept the join loss or add that counter. This dashboard uses the counter; a row in `schema/metrics.yaml` captures its cardinality bounds.

#### 2.3.3 Model drill-down (variable: `model`)

Panels:

- **Per-provider p50/p95/p99 duration.** Three series over the same histogram.
- **Error-type breakdown.** `sum by (error_type) (rate(gen_ai_client_operation_duration_seconds_count{gen_ai_request_model="$model", error_type!=""}[5m]))`.
- **Token mix.** Same as the overview but filtered to the selected model.

### 2.4 SLOs

The dashboard is useful at a glance; the SLOs decide when to page. Each SLO has an SLI (the ratio being measured), an objective, a measurement window, and a multi-window multi-burn-rate alert pair (per the Google SRE Workbook chapter "Alerting on SLOs").

#### SLO 1 — Agent run availability

- **SLI.** Fraction of agent runs whose outcome is `success` over the lookback window.
- **Objective.** `99.0%` over a rolling 28-day window. Agent-platform runs include human-driven interactive calls and automation; 99% is a realistic starting point, tightened per agent after 90 days of steady-state data.
- **Error budget.** `1 - 0.99 = 1%` of runs in any 28-day window.
- **SLI query:**

  ```promql
  sum(rate(agentplatform_agent_run_duration_seconds_count{agentplatform_run_outcome="success"}[5m]))
  /
  sum(rate(agentplatform_agent_run_duration_seconds_count[5m]))
  ```

- **Fast-burn alert** (page): error rate over 1h is burning 14.4× the budget, confirmed over 5m.

  ```
  ALERT: fleet-agent-availability-fast-burn
  Expr:
    (
      1 - (
        sum(rate(agentplatform_agent_run_duration_seconds_count{agentplatform_run_outcome="success"}[1h]))
        /
        sum(rate(agentplatform_agent_run_duration_seconds_count[1h]))
      )
    ) > (14.4 * 0.01)
    AND
    (
      1 - (
        sum(rate(agentplatform_agent_run_duration_seconds_count{agentplatform_run_outcome="success"}[5m]))
        /
        sum(rate(agentplatform_agent_run_duration_seconds_count[5m]))
      )
    ) > (14.4 * 0.01)
  For: 2m
  Severity: page
  ```

- **Slow-burn alert** (ticket): error rate over 6h is burning 6× the budget, confirmed over 30m.

  ```
  ALERT: fleet-agent-availability-slow-burn
  Expr:
    (
      1 - (
        sum(rate(agentplatform_agent_run_duration_seconds_count{agentplatform_run_outcome="success"}[6h]))
        /
        sum(rate(agentplatform_agent_run_duration_seconds_count[6h]))
      )
    ) > (6 * 0.01)
    AND
    (
      1 - (
        sum(rate(agentplatform_agent_run_duration_seconds_count{agentplatform_run_outcome="success"}[30m]))
        /
        sum(rate(agentplatform_agent_run_duration_seconds_count[30m]))
      )
    ) > (6 * 0.01)
  For: 15m
  Severity: ticket
  ```

Burn-rate multipliers (14.4×, 6×) and dual-window shape come from the Google SRE Workbook recommendation for a 99% objective; adjusting the objective adjusts the multipliers.

#### SLO 2 — Agent run latency

- **SLI.** Fraction of agent runs whose `agentplatform.agent.run.duration` is at or below the per-agent latency objective.
- **Objective.** `95%` of runs ≤ 20 seconds, per agent, over a rolling 7-day window. The 20s number is per-agent-configurable and lives next to the agent's spec in the registry.
- **Implementation note.** The SLI is computed from the histogram's bucket boundary nearest the objective; the SDK is required to configure a histogram bucket at the objective exactly so the SLI is unbiased.

  ```promql
  sum(rate(agentplatform_agent_run_duration_seconds_bucket{le="20"}[5m]))
  /
  sum(rate(agentplatform_agent_run_duration_seconds_count[5m]))
  ```

- Fast/slow burn alerts: same shape as SLO 1 with the budget derived from `1 - 0.95 = 5%`.

#### SLO 3 — LLM call duration

- **SLI.** Fraction of `chat` operations whose provider-side duration ≤ provider-specific threshold.
- **Objective.** `95%` ≤ 8s for interactive-tier routes, `99%` ≤ 30s for batch-tier routes, over a rolling 7-day window.
- **Why it exists.** SLO 2 bakes in both agent-side and model-side latency. SLO 3 isolates the model side so provider issues surface without blaming the agent.

### 2.5 Standalone alerts (not SLO-driven)

Some signals are not ratios; they deserve threshold alerts.

- **Per-tenant daily spend ceiling.** Page when a tenant's 24h spend exceeds the configured ceiling.

  ```
  ALERT: tenant-daily-spend-exceeded
  Expr:
    sum by (agentplatform_tenant_id) (
      increase(agentplatform_agent_cost_usd_total[24h])
    )
    > on (agentplatform_tenant_id) group_left ()
    tenant_daily_budget_usd
  For: 10m
  Severity: ticket
  ```

  `tenant_daily_budget_usd` is a recorded metric populated from the quota configuration (mod-406 exercise 02).

- **Provider outage indicator.** Error-rate per provider jumps.

  ```
  ALERT: provider-error-rate-spike
  Expr:
    sum by (gen_ai_system) (
      rate(gen_ai_client_operation_duration_seconds_count{error_type!=""}[5m])
    )
    /
    sum by (gen_ai_system) (
      rate(gen_ai_client_operation_duration_seconds_count[5m])
    )
    > 0.10
  For: 5m
  Severity: page
  ```

- **Telemetry conformance regression.** `telemetry_conformance_findings_total{severity="error"}` increases on a deployed build. Emitted by the conformance harness ([[exercise-03-telemetry-conformance-test-contract]]) in CI; also exported from the runtime's self-check so a broken SDK upgrade lights up.

### 2.6 Cardinality guardrails

A dashboard is only useful if its queries return in bounded time. The guardrails:

1. **No high-cardinality attributes on metrics.** Exercise-03 enforces this at CI; the dashboard reinforces it by only using the labels listed in §2.1.
2. **Template variables are bounded by the schema's enum values.** `agentplatform_run_outcome` has five values; the Grafana variable uses `label_values(...)` on an actual metric, not a free text input.
3. **Top-N clamps on every per-tenant / per-route panel.** `topk(10, ...)`, `topk(20, ...)`, or a table-visualization `maxItems` keeps the display bounded even when the fleet grows.
4. **Rollup for long windows.** Panels that look back 24h or longer use recorded 1-minute rollups so the dashboard does not scan millions of samples. Example recording rule:

   ```yaml
   groups:
     - name: fleet-rollups
       interval: 1m
       rules:
         - record: fleet:agent_run_duration_seconds:rate1m
           expr: sum by (gen_ai_agent_name, agentplatform_tenant_id, agentplatform_run_outcome) (
                   rate(agentplatform_agent_run_duration_seconds_count[1m])
                 )
         - record: fleet:agent_cost_usd:rate5m
           expr: sum by (agentplatform_tenant_id, gen_ai_agent_name, agentplatform_gateway_route) (
                   rate(agentplatform_agent_cost_usd_total[5m])
                 )
   ```

5. **No drill-down panel uses `gen_ai_conversation_id`, `gen_ai_response_id`, `gen_ai_tool_call_id`, `agentplatform_policy_bundle_digest`.** Those labels are span-only. If a panel claims to need them, it is a trace query, not a metric query — rework it in Tempo / Jaeger with the trace store from `mod-407` exercise 03.

### 2.7 Dashboard-as-code

Dashboards live in the repo alongside the SDK so they version with it. Minimal Grafana JSON for the overview (abridged; the full export is checked in next to this file):

```json
{
  "title": "Agent Platform — Fleet overview",
  "uid": "fleet-overview-v1",
  "schemaVersion": 39,
  "tags": ["agentplatform", "mod-408"],
  "templating": {
    "list": [
      {
        "name": "env",
        "type": "query",
        "datasource": "prometheus",
        "query": "label_values(agentplatform_agent_run_duration_seconds_count, deployment_environment_name)",
        "refresh": 1
      }
    ]
  },
  "panels": [
    {
      "id": 1,
      "title": "Agent run p95 latency",
      "type": "timeseries",
      "datasource": "prometheus",
      "targets": [
        {
          "expr": "histogram_quantile(0.95, sum by (gen_ai_agent_name, le) (rate(agentplatform_agent_run_duration_seconds_bucket{deployment_environment_name=\"$env\"}[5m])))",
          "legendFormat": "{{gen_ai_agent_name}}"
        }
      ],
      "fieldConfig": {"defaults": {"unit": "s"}}
    },
    {
      "id": 2,
      "title": "Agent run success rate",
      "type": "timeseries",
      "datasource": "prometheus",
      "targets": [
        {
          "expr": "sum by (gen_ai_agent_name) (rate(agentplatform_agent_run_duration_seconds_count{deployment_environment_name=\"$env\", agentplatform_run_outcome=\"success\"}[5m])) / sum by (gen_ai_agent_name) (rate(agentplatform_agent_run_duration_seconds_count{deployment_environment_name=\"$env\"}[5m]))",
          "legendFormat": "{{gen_ai_agent_name}}"
        }
      ],
      "fieldConfig": {"defaults": {"unit": "percentunit", "min": 0, "max": 1}}
    },
    {
      "id": 3,
      "title": "Cost per tenant (24h)",
      "type": "table",
      "datasource": "prometheus",
      "targets": [
        {
          "expr": "sort_desc(sum by (agentplatform_tenant_id) (increase(agentplatform_agent_cost_usd_total{deployment_environment_name=\"$env\"}[24h])))",
          "format": "table",
          "instant": true
        }
      ],
      "fieldConfig": {"defaults": {"unit": "currencyUSD"}},
      "options": {"maxRows": 20}
    }
  ],
  "time": {"from": "now-6h", "to": "now"},
  "refresh": "30s"
}
```

The recording rules and alert rules ship as sibling YAML files, deployed with the Prometheus config via the standard mimirtool / Grafana-provisioning path.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Query language | PromQL on OpenTelemetry metrics via the Prometheus exporter | Vendor-native dashboard query languages | PromQL is portable across Prometheus / Mimir / VictoriaMetrics / Amazon Managed Prometheus; dashboards survive backend changes. |
| SLO shape | Multi-window multi-burn-rate (14.4× / 6×) | Static absolute-value thresholds | Burn-rate alerts page only when the budget is genuinely at risk; absolute thresholds either over-page at low volume or under-page at high volume. |
| Objectives | 99% availability, 95% latency, per-SLO explicit threshold | One blanket 99.9% | 99.9% is a lie at current fleet volumes; the Workbook's advice is to start at a reachable objective and tighten per-service over time. |
| Latency SLI | Histogram bucket at the objective | Approximate from `histogram_quantile` | Bucket-based SLI is unbiased; quantile-based SLI drifts with distribution shape. The SDK is required to add the bucket. |
| Panels | Ask-driven, not metric-driven | One panel per metric | A panel per metric produces 50 panels nobody reads. Six overview panels answer the six questions on the oncall runbook. |
| Drill-down scope | By tenant, agent, model | One dashboard per team | Three universal drill-downs cover every investigation path; per-team dashboards rot. |
| Cardinality discipline | Enforced in CI (exercise-03) + mirrored on the dashboard side | Trusted convention | Convention breaks under growth. The conformance harness fails the build; the dashboard uses only approved labels. |
| Cost attribution | Carried on the counter at emit time | Join tokens × price table at query time | Prices change; counters are immutable. The gateway stamps the cost at the call so historical spend queries do not need the price history. |
| Dashboards-as-code | Grafana JSON models checked in | Hand-edited in the UI | Review, diff, and rollback require code; UI-only dashboards drift silently. |
| Dashboard scope | Fleet overview + three drill-downs + SLO panels | Single-dashboard-does-everything | Fleet visibility and single-entity forensics have different audiences; a combined dashboard is slow and unreadable. |
| Recording rules | 1-minute rollups for 24h+ windows | Query raw series over every window | Rollups cap dashboard-load latency; without them, a 28-day SLO burn query times out on a non-trivial fleet. |

---

## 4. Validation steps

A dashboard build passes review when:

1. **Every panel's query uses only labels in §2.1.** A grep pass fails any panel that references `conversation_id`, `response_id`, `tool_call_id`, `policy_bundle_digest`, or any ad-hoc label the schema does not know.
2. **Every SLO has fast-burn + slow-burn alerts** with the recommended multipliers for its objective. Alerts without a documented burn-rate rationale are rejected.
3. **Dashboard JSON is deployed via provisioning** (Grafana `provisioning/dashboards/*.yaml` or the Terraform provider). No human-edited dashboard is allowed in a production folder.
4. **Recording rules for the 24h+ panels exist** and the dashboard references the recorded names, not the raw `rate()`.
5. **Alert routing is per-severity.** `page` alerts fire an oncall page; `ticket` alerts open a ticket in the platform backlog. No alert without both a receiver and a runbook link.
6. **Every alert has a runbook link** in annotations, pointing to a documented investigation procedure.
7. **Golden-path test.** A synthetic agent run that succeeds in <5s shows up on the overview within one refresh; a synthetic failing run shows up in the success-rate panel within one refresh; a synthetic over-budget run triggers `tenant-daily-spend-exceeded` within the alert's evaluation window.
8. **Cardinality check.** For each panel, `count(count by (<labels-used>) (<metric>))` is below a documented bound (e.g., 10k series per panel). Panels over the bound are flagged.
9. **Cross-check with the conformance harness.** The conformance harness in [[exercise-03-telemetry-conformance-test-contract]] does not report any blocking finding for the metrics the dashboard reads.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Metric sourcing | Ad-hoc / custom | Mix of standard and custom | Only `gen_ai.*` and `agentplatform.*` metrics from the schema |
| Overview panels | <3 panels | 3–5 panels | Six question-driven panels: latency, success, cost, token mix, LLM duration, cache hit rate |
| Drill-down coverage | None | One dimension | Tenant, agent, and model drill-downs |
| SLO definitions | None | Objective only | SLI + objective + window + fast/slow burn alert pair |
| Alert shape | Static thresholds | Burn-rate for some | Multi-window multi-burn-rate per SLO + documented standalone alerts |
| Cardinality guardrails | Missing | Only on some panels | Enforced labels + top-N clamps + rollups + span-only exclusions |
| Dashboards-as-code | Hand-edited UI | Partial checkin | Full Grafana JSON + rules YAML + provisioning config |
| Runbook linkage | None | On some alerts | Every alert has a runbook URL in annotations |
| Cost attribution | Derived at query time | Counter present but incomplete | Counter emitted at call time with tenant/agent/model/route; historical replay works |
| Recording rules | None | Present but unused | 24h+ panels query recorded series; rules reviewed for cardinality |
| Review-and-diff workflow | UI only | Partial code export | Changes land via code review and provisioning pipeline |

Pass = 14/22 with no zero on metric sourcing, SLO definitions, alert shape, cardinality guardrails, or dashboards-as-code.

---

## 6. Common mistakes

- **Using `histogram_quantile` with a disaggregated sum.** Quantiles must be computed on **summed** buckets (`sum by (...) (rate(..._bucket[...]))` inside `histogram_quantile`). Running `histogram_quantile` on an already-aggregated series or skipping the inner `sum by` produces garbage numbers on a multi-replica deployment.
- **Static-threshold latency alerts.** "p95 > 2s for 5m" fires every deploy and every weekly load spike. Burn-rate alerts from the SRE Workbook fire only when the budget is actually at risk.
- **Letting dashboards grow labels silently.** Adding `label_values(..., gen_ai_conversation_id)` to a Grafana variable looks harmless until the dashboard tries to render 2M series. Treat label use as a schema decision, enforced in CI.
- **Deriving cost at query time.** Tokens × price-per-token looks clean until prices change retroactively. Emit `agentplatform.agent.cost.usd` at call time so historical queries do not need the price history.
- **One dashboard per team.** Team dashboards rot the week after a reorg. A small set of role-based dashboards (overview + three drill-downs) survives because every team recognizes the view.
- **Hand-edited Grafana dashboards.** A dashboard that cannot be diffed cannot be reviewed. Check the JSON in.
- **No rollups for long windows.** A 28-day SLO query over raw series times out on any non-trivial fleet. Recording rules for the labels the dashboard actually groups on are a one-time fix with permanent payoff.
- **Mixing span-only labels into metrics.** Breaks exercise-03 conformance and Prometheus performance in one move. The dashboard reinforces the rule by never asking for those labels.
- **Alerts without runbooks.** The oncall gets paged and starts from scratch each time. Annotations with the runbook URL is a two-line change with a 10× payoff.
- **Objectives set from aspiration.** 99.99% availability for an experimental agent is a slow-motion false-page factory. Pick objectives from measured data; tighten later.

---

## 7. References

Primary standards (normative for the metric names and the SLO methodology):

- OpenTelemetry Semantic Conventions for GenAI metrics — https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-metrics/
- OpenTelemetry Prometheus exporter (naming conventions, histogram encoding) — https://opentelemetry.io/docs/specs/otel/compatibility/prometheus_and_openmetrics/
- Prometheus Query Language (PromQL) — https://prometheus.io/docs/prometheus/latest/querying/basics/
- Google SRE Workbook, "Alerting on SLOs" (multi-window multi-burn-rate) — https://sre.google/workbook/alerting-on-slos/
- Google SRE Book, "Service Level Objectives" — https://sre.google/sre-book/service-level-objectives/

Secondary (dashboard tooling):

- Grafana dashboard JSON model — https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/view-dashboard-json-model/
- Grafana provisioning — https://grafana.com/docs/grafana/latest/administration/provisioning/
- Grafana Mimir / Prometheus recording and alerting rules — https://grafana.com/docs/mimir/latest/references/architecture/components/ruler/

Risk-governance cross-walks (justify the cost ceiling and provider-outage alerts, and why the dashboard is treated as a governance surface):

- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/

Sibling exercises and modules the dashboards depend on:

- [[exercise-01-otel-genai-attribute-mapping-for-an-agent]] — the attribute and metric schema the dashboards consume.
- [[exercise-02-cross-plane-distributed-trace-propagation]] — the propagation that makes per-run attribution correct across planes.
- [[exercise-03-telemetry-conformance-test-contract]] — the CI gate that keeps the metric vocabulary stable so the dashboards do not break on every SDK release.
- `mod-406` model gateway and routing (`agentplatform.cost.*`, `agentplatform.gateway.route`, `tenant_daily_budget_usd` recording).
- `mod-407` evaluation platform and regression gating (the trace-store side of forensics when the dashboards flag an incident).
