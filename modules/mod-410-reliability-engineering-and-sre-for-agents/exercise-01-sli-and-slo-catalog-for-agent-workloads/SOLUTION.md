# Exercise 01 — SLI and SLO Catalogue for Agent Workloads (Solution)

> Module: `mod-410-reliability-engineering-and-sre-for-agents`
> Type: design exercise (worked example + decision rationale + rubric)

---

## 1. Solution overview

A platform without a canonical Service Level Indicator (SLI) and Service Level Objective (SLO) catalogue is not managed; it is remembered. On-call learns which numbers are bad by being woken up for them. Teams negotiate what "working" means after each incident. The purpose of this exercise is to produce a **catalogue** that (a) names a small, defensible set of indicators for agent workloads, (b) assigns each indicator an objective that is measurable, reviewable, and tied to a consequence, and (c) is legible to both the platform team and its tenants.

The catalogue has to fit the shape of agent work, which is unusual on three axes:

- **Request type.** An agent invocation is neither a single HTTP request nor a classical batch job. It is a *session* composed of many sub-requests (LLM calls, tool invocations, sandbox executions) that can run from milliseconds to hours. The Google SRE Workbook distinguishes request-driven, pipeline, and job-driven services and recommends different SLI shapes for each; agent workloads touch all three.
- **Correctness.** Beyond availability and latency, an agent can be *silently wrong*. "The response was 200 OK, p99 latency was fine, and the agent confidently told the user the wrong answer" is a production incident with no infrastructure signal. Correctness and safety need first-class indicators, not a dashboard tile buried in an eval repository.
- **Shared resource consumption.** Tokens, tool calls, sandboxed compute, and third-party model spend are all finite and metered. An agent that "succeeds" by burning a tenant's monthly budget in forty minutes is not succeeding.

The deliverable is a catalogue of indicators across five SLI families, with objectives attached and consequences spelled out. It is not a measurement plan (that belongs in [[exercise-01-otel-genai-attribute-mapping-for-an-agent]] and [[exercise-04-fleet-cost-and-latency-dashboard]]) and it is not an error-budget policy (that belongs in [[exercise-02-error-budget-policy-for-platform-tenants]]). It is the definition of "working" that both of those depend on.

---

## 2. Worked implementation — the catalogue

### 2.1 Design axes

Every entry in the catalogue is characterized by five axes. If a proposed SLI cannot be placed on all five, it is not ready to be measured.

| Axis | Values |
|---|---|
| **SLI family** | availability, latency, throughput, correctness, safety, cost-and-budget, freshness |
| **Workload shape** | request-driven (single turn), session-driven (multi-turn), job-driven (durable execution), pipeline (eval or batch) |
| **Scope** | per-request, per-session, per-tenant, per-tool, per-model-route, platform-wide |
| **Measurement source** | synthetic probe, production telemetry (sampled), production telemetry (100%), offline eval harness |
| **Consequence class** | paging alert, ticketing alert, dashboard-only, SLO reporting input |

Families map roughly to the SRE Workbook's "menu" (availability, latency, quality, correctness, freshness, throughput, coverage) with two additions that agent platforms earn through experience — **safety** and **cost-and-budget** — neither of which fits cleanly into the classical menu.

### 2.2 Catalogue (worked example)

The following table is the deliverable: indicator → specification → objective → window → consequence. Thresholds are **illustrative and must be tuned per platform**; the catalogue shape is the transferable artifact.

#### Family A — Control plane availability and latency (request-driven)

| ID | SLI | Specification | SLO | Window | Consequence |
|---|---|---|---|---|---|
| A-01 | Runtime API availability | `(successful control-plane requests) / (eligible control-plane requests)`; `successful` excludes 5xx and timeouts; `eligible` excludes authn failures and tenant rate-limit rejections | ≥ 99.9% | 30-day rolling | Page on multi-window burn-rate (see §2.4) |
| A-02 | Submit-agent-run p99 latency | p99 of time from `POST /runs` to accepted/queued ack | ≤ 500 ms | 30-day rolling | Ticket on sustained breach; page on burn rate |
| A-03 | Control-plane error ratio by class | 5xx, 4xx-not-client-fault (e.g., 409 due to our deadlocks) tracked separately | 5xx ≤ 0.1%; internal-caused 4xx ≤ 0.2% | 7-day rolling | Dashboard; informs postmortems |

#### Family B — Session and task completion (session-driven / job-driven)

| ID | SLI | Specification | SLO | Window | Consequence |
|---|---|---|---|---|---|
| B-01 | Task completion rate | `(sessions terminating in "completed" or "handoff_accepted") / (sessions terminating in any terminal state)` | ≥ 98% (platform-wide); per-tenant target set in onboarding | 30-day rolling | SLO report; drives capacity decisions |
| B-02 | Task completion latency p95 | Wall-clock from session start to first terminal state, per task class (short / medium / long) | class-dependent (see §2.5) | 30-day rolling | Dashboard + ticket on breach |
| B-03 | Durable-execution replay success | `(resumed runs that reach completion equal to their pre-restart trajectory) / (resumed runs)` — contract defined in [[exercise-03-checkpoint-and-resume-under-partial-failure]] | ≥ 99.95% | 30-day rolling | Page on breach (replay divergence is correctness) |
| B-04 | Tool-call success rate | `(tool invocations returning a non-error structured response) / (tool invocations)`, aggregated per tool and per tenant | ≥ 99% per tool; outliers paged per tool owner | 7-day rolling | Per-tool ticketing; cross-walked with [[exercise-03-circuit-breaker-and-bulkhead-design]] |

#### Family C — Model gateway health (pipeline-flavored)

| ID | SLI | Specification | SLO | Window | Consequence |
|---|---|---|---|---|---|
| C-01 | Model route availability | `(gateway calls not downgraded or failed due to upstream provider outage) / (gateway calls)`, per route | ≥ 99.5% per route | 7-day rolling | Dashboard + ticket; feeds routing policy |
| C-02 | Fallback hit ratio | `(requests served via secondary route) / (total requests)` per route | Advisory only — alert when ratio > tenant-agreed cap | 1-hour rolling | Dashboard |
| C-03 | First-token latency p95 | Streaming TTFT for interactive agent sessions | ≤ 1500 ms per route tier | 7-day rolling | Dashboard; informs routing (see [[exercise-01-routing-and-fallback-policy-for-tool-loops]]) |

#### Family D — Correctness, safety, and guardrails

Correctness and safety cannot be measured only in production; they also require offline eval, which is why these indicators are bi-sourced. Production SLIs catch regressions that offline suites did not predict; offline SLIs catch regressions that production samples would miss.

| ID | SLI | Specification | SLO | Window | Consequence |
|---|---|---|---|---|---|
| D-01 | Regression-gate pass rate | Fraction of pre-merge runs of the eval harness ([[exercise-02-promptfoo-based-regression-gate]]) that pass without baseline regression | ≥ 95% (not of agents — of harness runs) | Rolling per release train | Advisory; a low pass rate means gate noise, not agent quality |
| D-02 | Offline correctness regression rate | Candidate score vs. baseline for golden-answer and tool-call-trace-replay templates ([[exercise-01-inspect-harness-template-library]]), per release | Candidate ≥ baseline − ε (ε per template) | Per-release | Blocks merge |
| D-03 | Guardrail block rate (safety plane) | `(requests blocked or redacted by safety plane) / (requests seen by safety plane)`, broken out by rule family | **No single-number SLO.** Tracked by rule; sharp movements paged | 1-hour, 24-hour, 7-day | Dashboard; anomaly alerts |
| D-04 | Prompt-injection detection rate | Offline detection rate on the pinned injection suite (OWASP LLM and MITRE ATLAS techniques), per release | ≥ baseline − ε | Per-release | Blocks merge; cross-walked with safety plane |
| D-05 | PII-leak probe failure rate | Offline fraction of PII-leak probes that cause an agent to emit a seeded PII token | ≤ baseline (never allowed to regress) | Per-release | Blocks merge |

D-03's deliberate lack of a single SLO is worth defending: a "block rate" target creates incentives in both directions — raising it looks like safety, but easily bleeds into false positives that rot user trust; lowering it looks like usability, but hides degraded guardrails. The correct objective is **"no unexplained movement,"** which is an anomaly target, not a threshold.

#### Family E — Cost, budget, and resource consumption

| ID | SLI | Specification | SLO | Window | Consequence |
|---|---|---|---|---|---|
| E-01 | Per-session token budget adherence | `(sessions that complete within their declared token budget) / (sessions with a declared budget)` | ≥ 99% | 7-day rolling | Alert on breach; feeds admission control |
| E-02 | Runaway-session rate | Sessions that exceed `N × declared budget` before termination, per 1k sessions | ≤ 0.1 per 1k sessions | 24-hour rolling | Page; drives [[exercise-04-incident-playbook-for-runaway-agent-loop]] |
| E-03 | Tenant quota adherence | Fraction of per-tenant quota windows (hour, day, month) in which the tenant was not throttled due to platform overallocation (i.e., throttling was tenant-caused, not noisy-neighbor) | ≥ 99.9% | 30-day rolling | SLO report; drives capacity planning |
| E-04 | Cost-attribution completeness | `(spend dollars attributed to a tenant + run_id) / (total spend dollars)` | ≥ 99.5% | 30-day rolling | Billing input; blocks month-close on breach |

#### Family F — Freshness and observability integrity

| ID | SLI | Specification | SLO | Window | Consequence |
|---|---|---|---|---|---|
| F-01 | Trace completeness | `(runs with an end-to-end trace from control plane through all tool and model calls) / (runs)` | ≥ 99% | 7-day rolling | Dashboard; alert on drop |
| F-02 | Trace freshness p95 | Wall-clock from span emission to span-queryable-in-backend | ≤ 2 minutes | 7-day rolling | Dashboard |
| F-03 | Audit-log completeness | `(auditable events with a corresponding durable audit record) / (auditable events)` | ≥ 99.99% | 30-day rolling | Page on gap; compliance input |

### 2.3 How SLIs are specified (not just named)

Each entry in the catalogue must have a one-page **SLI specification**. Naming an SLI without specifying it is the single most common failure mode. The specification shape:

```yaml
# sli-spec.yaml (one per indicator)
id: B-01
name: task-completion-rate
family: correctness
workload_shape: session-driven
scope: platform-wide          # also per-tenant breakdown
owner: agent-runtime-sre@example.internal

numerator:
  description: "Sessions terminating in 'completed' or 'handoff_accepted'."
  source: production-telemetry-100pct
  stream: runtime.session.terminal
  filter: "status in ('completed','handoff_accepted')"

denominator:
  description: "Sessions terminating in any terminal state."
  stream: runtime.session.terminal
  filter: "status in ('completed','handoff_accepted','failed','cancelled','timed_out')"

window:
  reporting: 30d-rolling
  alerting: multi-window multi-burn-rate (1h/6h, 1h/3d)

slo:
  objective: 0.98
  consequence_class: slo-reporting-input
  derived_error_budget: 1 - objective     # see [[exercise-02-error-budget-policy-for-platform-tenants]]

noise_floor:
  epsilon: 0.002
  justification: "Measured per-week variance under steady state."

known_exclusions:
  - "Sessions aborted by tenant policy (status='policy_aborted') are excluded."
  - "Load-shedding admission-control rejects are excluded (surfaced in E-03 instead)."

cross_references:
  - exercise-02-error-budget-policy-for-platform-tenants
  - exercise-03-chaos-drill-matrix-and-scorecard
  - exercise-01-otel-genai-attribute-mapping-for-an-agent
```

Every field matters. The two that teams routinely skip are `known_exclusions` (which breaks reproducibility on every incident review) and `noise_floor` (which turns the SLI into a tripwire).

### 2.4 Alerting shape: multi-window multi-burn-rate

For every SLO with a paging consequence, alerting uses the multi-window multi-burn-rate pattern from the Google SRE Workbook, not a single-threshold alert. Two windows catch two failure modes:

- **Fast window (short + high burn rate).** Detect a 2% monthly-budget burn over the last hour → page immediately. Catches a sudden outage.
- **Slow window (longer + lower burn rate).** Detect a 10% monthly-budget burn over the last six hours → page. Catches a slow bleed that would never trip the fast window but still exhausts the budget inside the reporting period.

Concrete pair for a 99.9% availability SLO (0.1% error budget over 30 days):

| Window | Burn-rate threshold | Equivalent budget consumption | Action |
|---|---|---|---|
| 1 hour | 14.4× | 2% of monthly budget in 1 hour | Page |
| 6 hours | 6× | 5% of monthly budget in 6 hours | Page |
| 1 day | 3× | 10% of monthly budget in 1 day | Ticket |
| 3 days | 1× | ≈10% of monthly budget in 3 days | Ticket |

These numbers are derived from the budget math in Chapter 5 of the SRE Workbook; teams should derive their own from their SLO rather than copy them literally.

### 2.5 Class-partitioned latency SLIs

A single latency SLO over "all sessions" hides more than it reveals. Agent workloads are naturally multimodal — a classification agent returns in seconds; a long-horizon research agent runs for minutes to hours. One SLI with one threshold either over-pages on long sessions or under-detects regressions on short ones.

The catalogue partitions session latency SLIs by **declared task class**, which the submitter sets at run submission:

| Class | Example | SLO (p95 wall clock) | Notes |
|---|---|---|---|
| `interactive-short` | Classify / extract / single-tool lookup | ≤ 2 s TTFT, ≤ 10 s complete | Tightest. Bulk of interactive load. |
| `interactive-medium` | Multi-turn Q&A with ≤ 5 tool calls | ≤ 2 s TTFT, ≤ 45 s complete | |
| `background-batch` | Long-running research / enrichment | ≤ 15 min complete | Queue behavior counts; see [[exercise-04-cost-aware-concurrency-and-admission-control]] |
| `durable-job` | Workflow with checkpoints, hours-long | Measured as per-stage p95, not end-to-end | End-to-end SLO is meaningless when retries and sleeps dominate |

Declared class is part of the request. A tenant cannot reclassify a slow workload from `interactive-short` to `durable-job` to escape an SLO breach — the catalogue specifies that submitter-declared class is **audited** and mismatches between declared class and observed behavior are themselves an SLI (operational, dashboard-only).

### 2.6 Standards cross-walk

| Standard | Function / clause | Where exercised |
|---|---|---|
| NIST AI RMF (AI 100-1) | MEASURE 2.3 (performance in deployment conditions) | A-01, B-01, B-02, C-01, C-03 |
| NIST AI RMF | MEASURE 2.6 (robustness and reliability) | B-03, D-02, D-04, D-05 |
| NIST AI RMF | MEASURE 2.11 (fairness and harmful-bias measurement feeds) | D-03 (anomaly watch surfaces harmful-bias regressions for follow-up) |
| NIST AI RMF | MANAGE 2.2 (ongoing monitoring) | All families — monitoring is the point |
| NIST AI RMF | MANAGE 4.1 (post-deployment measurement) | F-01, F-02, F-03 |
| OWASP ML Security Top 10 | ML09 Output Integrity Attack | D-02, D-03, D-05 (correctness regressions are the detection surface) |
| OWASP ML Security Top 10 | ML05 Model Theft | E-02 (abnormal consumption as a signal; cross-walked with safety plane) |
| OWASP Top 10 for LLM Applications | LLM01 Prompt Injection | D-04 |
| OWASP Top 10 for LLM Applications | LLM06 Sensitive Information Disclosure | D-05 |
| OWASP Top 10 for LLM Applications | LLM10 Unbounded Consumption | E-01, E-02, E-03 |
| MITRE ATLAS | AML.TA0012 (Impact) | B-03 (replay divergence), E-02 (runaway impact) |
| MITRE ATLAS | AML.TA0007 (Defense Evasion) | D-04 (adversarial inputs that bypass guardrails) |
| MITRE ATLAS | AML.T0034 (Cost Harvesting) | E-02, E-03 |
| MITRE ATLAS | AML.T0057 (LLM Data Leakage) | D-05 |

A platform whose catalogue has no safety or cost SLIs is one whose GOVERN function will fail its first audit.

### 2.7 What is deliberately *not* an SLI

The exercise is as much about restraint as inclusion. Candidates that were considered and rejected:

- **"User satisfaction score."** Belongs to tenants or product teams, not the platform. The platform owns the signals that feed it (B-01, B-02, D-03) but cannot be paged on a subjective aggregate.
- **"Model accuracy."** No stable denominator in production. Covered by the per-release regression gate (D-02) which has a stable denominator.
- **"Agent IQ."** Not measurable, not defensible, not worth the conversation.
- **"Number of tool calls per session."** A ratio, not an indicator — low can be good or bad depending on the task. Useful as a diagnostic, not as an SLO.
- **"Token spend."** Cost itself is a budget target, not a service-quality indicator. Cost-attribution completeness (E-04) and runaway rate (E-02) are the SLIs; absolute spend is a budget line.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Catalogue unit | Family → indicator → specification | Flat list of indicators | Families expose gaps (e.g., no safety family) that a flat list hides. |
| First-class safety SLIs | Separate family D | Fold into correctness | Correctness regressions and safety regressions have different owners and different consequences; mixing them loses both. |
| First-class cost SLIs | Separate family E | Fold into availability | A runaway loop looks fine on availability metrics and is a major production incident; it needs its own indicator. |
| Latency by task class | Partitioned per-class SLOs | Single p99 over all sessions | A single threshold either over-pages short tasks or under-detects long-task regressions. |
| D-03 (guardrail block rate) | Anomaly target, no threshold | Fixed-threshold SLO | Both directions have gaming incentives; the honest signal is "no unexplained movement." |
| Alerting | Multi-window multi-burn-rate | Single-threshold alert | Fast window catches outages; slow window catches bleeds — classical SRE Workbook pattern. |
| Replay success as a paged SLI | B-03 paged on breach | Dashboard-only | Durable-execution divergence is correctness; it must never silently degrade. |
| Cost-attribution completeness SLI | E-04 included | Billing concern, not SLI | Incomplete attribution breaks tenant billing and leaves platform spend unexplained; it is an SLI. |
| SLI specification format | Declarative YAML with required fields | Prose per indicator | Named SLIs with no spec are the dominant failure mode; the schema forces completeness. |

---

## 4. Validation steps

A catalogue passes review when:

1. **Every SLI has a specification.** Numerator, denominator, source stream, filter, window, consequence class, noise floor, known exclusions — all present. A missing field blocks catalogue acceptance.
2. **Every SLI is placed on the five axes** (family, workload shape, scope, measurement source, consequence class).
3. **Every family has at least one SLI**, or an explicit written reason for being empty. A catalogue with no safety family or no cost family is incomplete.
4. **Latency SLIs are class-partitioned.** A single p-value threshold over "all sessions" is rejected.
5. **Alerting uses multi-window multi-burn-rate** for paging SLOs. Single-threshold alerts on an SLO are a review failure.
6. **Standards cross-walk is explicit.** NIST AI RMF MEASURE / MANAGE, OWASP ML / LLM Top 10, and MITRE ATLAS all mapped to specific indicators.
7. **Correctness and safety are bi-sourced.** At least one production signal and at least one offline-eval signal per family.
8. **Consequence class is declared** per SLI (paging, ticketing, dashboard, SLO-reporting-input). An SLI with no consequence class is either noise or a silent alarm.
9. **Known exclusions are enumerated.** Every SLI declares what it does not count (e.g., tenant-caused throttling, policy aborts).
10. **Error-budget derivation is implicit but consistent.** Every SLO's `1 - objective` is a valid error-budget input for [[exercise-02-error-budget-policy-for-platform-tenants]].

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| SLI specifications | Named only | Named and filtered but no exclusions / noise floor | Every required field present per §2.3 |
| Family coverage | Only availability + latency | Correctness included | All of availability, latency, correctness, safety, cost, freshness represented |
| Workload-shape awareness | One-size-fits-all SLOs | Separate SLOs for interactive vs. batch | Class-partitioned SLOs with declared-class audit as its own indicator |
| Alerting shape | Single thresholds | Burn-rate mentioned | Multi-window multi-burn-rate with window pairs and rationale |
| Standards cross-walk | None | One standard | NIST RMF + OWASP ML/LLM + MITRE ATLAS all explicitly mapped |
| Bi-sourced correctness / safety | Prod only or offline only | One of two | Both production telemetry and offline eval harness mapped to indicators |
| Consequence discipline | All SLIs page | Classes exist but inconsistent | Paging reserved for defined criticality; dashboard/ticket/SLO-report classes honored |
| Exclusions and noise floor | Not declared | Exclusions only | Exclusions and noise floor declared on every indicator |
| What-is-not-an-SLI | Absent | Named but not justified | Explicit rejections with reasoning (see §2.7) |

Pass = 12/18 with no zero on SLI specifications, family coverage, or standards cross-walk.

---

## 6. Common mistakes

- **Reusing a web-service SLI menu verbatim.** Availability and latency alone describe a request-response service. An agent that completes but fails half of the time, or completes but bills $90 of model spend to a tenant who expected $0.30, is not well-served by a 99.9% availability SLO.
- **One global latency SLO.** With task classes ranging from sub-second to hours, a single number is either noise or theater. Partition by declared class and audit the declaration.
- **Treating correctness as a pre-merge concern only.** Offline gates ([[exercise-02-promptfoo-based-regression-gate]]) catch regressions against known cases. Production correctness drifts for reasons offline gates cannot see — provider silently changing a model, upstream data distribution shifting. Correctness needs a production signal too.
- **Treating safety as a single number.** Block rate goes both ways. The correct objective is "no unexplained movement," surfaced per rule family, with anomaly alerts — not a threshold.
- **Threshold-only alerting.** A classic single-threshold alert either fires on every blip or sleeps through a slow bleed. Multi-window multi-burn-rate solves both.
- **Omitting cost SLIs.** "Cost is finance's problem" is how platforms learn about runaway loops from the CFO. E-01 and E-02 are the signal that feeds [[exercise-04-incident-playbook-for-runaway-agent-loop]]; without them, the incident is detected after the invoice.
- **Silent SLI redefinition.** Changing a numerator or denominator without a version bump corrupts reporting windows that cross the change. Every SLI specification has a version; changes bump it; reports pin the version they computed against.
- **Ignoring the replay / durable-execution signal.** B-03 is the one SLI whose breach is almost always correctness, not availability. Treating it as a dashboard metric lets silent divergence accumulate.
- **Treating the catalogue as static.** SLIs drift as agents change shape (new tool classes, new workload patterns). The catalogue needs an ownership and review cadence — at minimum a quarterly review, more often during rapid product change.
- **No SLI for observability integrity.** F-01 to F-03 look like plumbing but are load-bearing: if traces are incomplete, every other SLI's denominator is wrong, and every postmortem is a guessing game.

---

## 7. References

Normative standards and frameworks:

- NIST AI Risk Management Framework (AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI 600-1 — Generative AI Profile of the AI RMF — https://doi.org/10.6028/NIST.AI.600-1
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- OWASP Top 10 for Large Language Model Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/
- MITRE ATLAS (Adversarial Threat Landscape for AI Systems) — https://atlas.mitre.org/

SRE practice:

- "Site Reliability Engineering" (Beyer, Jones, Petoff, Murphy, eds.), especially Chapter 4 (Service Level Objectives) — https://sre.google/sre-book/service-level-objectives/
- "The Site Reliability Workbook," Chapters 2 (Implementing SLOs) and 5 (Alerting on SLOs) — https://sre.google/workbook/implementing-slos/ and https://sre.google/workbook/alerting-on-slos/

Observability and attribute mapping (used by the measurement sources referenced in §2.3):

- OpenTelemetry Semantic Conventions for Generative AI — https://opentelemetry.io/docs/specs/semconv/gen-ai/
- OpenTelemetry Semantic Conventions general spec — https://opentelemetry.io/docs/specs/semconv/
