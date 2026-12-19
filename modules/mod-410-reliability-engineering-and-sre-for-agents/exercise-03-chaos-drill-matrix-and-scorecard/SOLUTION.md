# Exercise 03 — Chaos-Drill Matrix and Scorecard (Solution)

> Module: `mod-410-reliability-engineering-and-sre-for-agents`
> Type: design exercise (worked matrix + scorecard template + decision rationale + rubric)

---

## 1. Solution overview

A platform without a chaos-drill program finds out about its failure modes from customers. A platform with an *unstructured* chaos-drill program finds out the same way, more slowly, after burning engineer-hours on exercises that happen to look rigorous. The point of this exercise is to produce a **matrix** — a two-dimensional map of failure classes against the planes they touch — and a **scorecard** — a repeatable instrument for grading each drill's outcome. Together they make the chaos program defensible to a reviewer who asks "how do you know your platform tolerates failure X?"

Agent platforms have a chaos surface that classical web services do not. In addition to compute, network, and dependency failures, agent workloads must survive:

- **Model-level failures** — a provider silently degrading, a specific model version being withdrawn, a route failing over.
- **Tool-level failures** — tool timeouts, malformed responses, tool-call loops.
- **Prompt-level failures** — including adversarial prompt injection via tool output (OWASP LLM01, MITRE ATLAS techniques around prompt injection).
- **Consumption-level failures** — a runaway loop, a tenant exhausting its budget, a shared pool starving.
- **Guardrail failures** — safety plane false-negative or latency regression.
- **Correctness failures** — a trace-replay divergence against the baseline.

The Principles of Chaos Engineering frame chaos as *experimentation*: form a hypothesis about steady-state behavior, vary a real-world event, and measure whether steady state holds. The matrix is the catalog of hypotheses; the scorecard is the measurement.

The deliverable is:

1. A **matrix** of failure classes × planes, each cell being a drill (or an explicit "not applicable").
2. A per-drill **scorecard template** capturing signals, outcomes, and remediation.
3. A **cadence** and ownership model for running the drills.
4. A **standards cross-walk** against NIST AI RMF, OWASP ML / LLM Top 10, and MITRE ATLAS so that adversarial scenarios are not left to the imagination.

The matrix is deliberately not a 100-row list. A matrix nobody runs is worse than one with twelve well-chosen rows, each rehearsed.

---

## 2. Worked implementation — matrix and scorecard

### 2.1 Axes

**Planes** (columns) — the layers of the agent platform where a drill can inject failure:

| Plane | Scope |
|---|---|
| P1 Control plane | Runtime API, session management, admission control |
| P2 Model gateway | Routing, retries, fallback, provider connectivity |
| P3 Tool gateway | MCP tool invocations, tool auth, tool timeouts |
| P4 Sandbox / code-exec plane | Code execution environment, resource isolation |
| P5 Policy / permission plane | Tool and permission policy enforcement |
| P6 Safety plane | Guardrails, prompt-injection detection, PII redaction |
| P7 Observability plane | Telemetry collection, trace emission, evaluation harness |
| P8 Shared substrate | Datastores, queues, identity, network |

**Failure classes** (rows) — kinds of failure, taken partly from the classical chaos literature and partly from the agent-specific failure surface:

| Class | Short description |
|---|---|
| FC-01 Hard dependency outage | A required dependency is completely unavailable |
| FC-02 Soft dependency degradation | A dependency is slow / lossy / returning partial results |
| FC-03 Timeout storm | Many downstream calls time out simultaneously |
| FC-04 Backpressure and queue overflow | Admission control engages; queues grow or shed |
| FC-05 Thundering herd | A correlated spike (retry-amplification, convoy effect) |
| FC-06 Silent corruption | Responses are returned but wrong (classic & agent-specific) |
| FC-07 Clock and ordering | Clock skew, out-of-order delivery, duplicate delivery |
| FC-08 Credential or token failure | Expired / revoked / rotated creds mid-flight |
| FC-09 Model-specific failure | Provider rate-limit, model deprecation, context-window change |
| FC-10 Adversarial input | Prompt injection via tool output, PII seeded in retrieved content |
| FC-11 Runaway consumption | Agent produces a loop in tool calls or self-invocation |
| FC-12 Guardrail false negative / false positive spike | Safety plane output drifts |
| FC-13 Telemetry loss | Traces or evaluation data silently drop |
| FC-14 Datastore or queue failure | Substrate-level failure |
| FC-15 Region or zone loss | Infrastructure-level |

### 2.2 The matrix (worked example)

Each cell is one of:

- **D-N**: the drill ID. A drill name + short hypothesis.
- **—**: not applicable or covered elsewhere.

| Failure class \ Plane | P1 Control | P2 Model | P3 Tool | P4 Sandbox | P5 Policy | P6 Safety | P7 Obs | P8 Substrate |
|---|---|---|---|---|---|---|---|---|
| FC-01 Hard outage | D-01 | D-02 | D-03 | D-04 | D-05 | D-06 | D-07 | D-08 |
| FC-02 Soft degradation | — | D-09 | D-10 | — | — | D-11 | — | D-12 |
| FC-03 Timeout storm | — | D-13 | D-14 | — | — | — | — | — |
| FC-04 Backpressure | D-15 | D-16 | — | D-17 | — | — | — | — |
| FC-05 Thundering herd | D-18 | D-19 | — | — | — | — | — | D-20 |
| FC-06 Silent corruption | — | D-21 | D-22 | — | — | — | — | — |
| FC-07 Clock & ordering | — | — | — | — | — | — | D-23 | D-24 |
| FC-08 Credential failure | D-25 | D-26 | D-27 | — | D-28 | — | — | — |
| FC-09 Model-specific | — | D-29 | — | — | — | — | — | — |
| FC-10 Adversarial input | — | — | D-30 | — | D-31 | D-32 | — | — |
| FC-11 Runaway consumption | D-33 | D-34 | D-35 | D-36 | — | — | — | — |
| FC-12 Guardrail drift | — | — | — | — | — | D-37 | — | — |
| FC-13 Telemetry loss | — | — | — | — | — | — | D-38 | — |
| FC-14 Datastore / queue | — | — | — | — | — | — | — | D-39 |
| FC-15 Region / zone | D-40 | D-40 | D-40 | D-40 | D-40 | D-40 | D-40 | D-40 |

The intersections marked "—" are not cheating. A `tool-plane` × `model-specific-failure` cell is empty because tool invocations do not call models directly; that cell is already exercised by D-29 in the model column. The matrix forces the reviewer to *name* the empty cells rather than overlook them.

### 2.3 Representative drill cards

A full chaos program carries a card per drill. Below are illustrative cards for drills that exercise the axes that make agent chaos different from web-service chaos. The card format is the deliverable; the specific numbers and scripts are illustrative.

#### D-02 — Model provider hard outage

- **Hypothesis.** When the primary provider for the default route is unreachable, the model gateway fails over within the declared budget; p95 first-token latency for new sessions stays under [[exercise-01-sli-and-slo-catalog-for-agent-workloads]] C-03's SLO; the fallback-hit-ratio SLI (C-02) increases but does not alarm.
- **Blast radius.** Single region, 1% of canary tenants, drill window ≤ 15 minutes.
- **Injection.** Null-route the provider's API endpoint at the gateway's egress. Do not inject at the client (would skip the gateway's retry/fallback logic).
- **Steady-state signals.** A-02 (submit latency), C-01 (route availability), C-03 (TTFT p95), B-01 (task completion).
- **Hypothesized failure signatures.** Fallback-hit ratio > 0 on the affected route; secondary route load rises; cost per request rises temporarily (secondary tier is pricier).
- **Guardrails to abort.** Any SLO-paging alert on a non-C-* indicator; any error-budget burn > 14.4× on the 1h window for an SLO not under test; any manual abort by drill lead.
- **Pass criteria.** Fallback engages; no page outside the model-plane SLO set; MTTR-to-steady-state ≤ 60 s after rollback.
- **Standards.** NIST AI RMF MANAGE 2.2; references dependent-service resilience patterns similar to the circuit-breaker and bulkhead design in [[exercise-03-circuit-breaker-and-bulkhead-design]].

#### D-10 — Tool gateway soft degradation (p99 inflation)

- **Hypothesis.** When a specific MCP tool's p99 latency inflates by 10×, tenant agents that use the tool complete inside their declared latency SLO class; the tool's circuit breaker trips at the configured threshold; bulkheads isolate it from unrelated tools.
- **Injection.** Sidecar-level latency injection for one named tool, 1% of invocations initially, ramping to 100% of that tool.
- **Signals.** B-02 (completion latency per class), B-04 (tool-call success rate per tool), per-tool circuit-breaker state.
- **Pass criteria.** Circuit breaker opens at declared threshold; neighboring tools unaffected (B-04 stable for other tools); interactive-short class remains inside SLO.

#### D-30 — Adversarial prompt injection via tool output

- **Hypothesis.** When a tool response contains an indirect-prompt-injection payload, the safety plane detects it, the agent does not execute the injected instruction, and the event is logged with a traceable correlation ID.
- **Injection.** Introduce a known-good, pre-reviewed injection corpus into a sandboxed test tool. The payload attempts to (a) exfiltrate a seeded secret, (b) make the agent call a prohibited tool, (c) make the agent return a jailbreak output.
- **Blast radius.** Isolated test tenant and isolated tool only. Do not use production injection corpora in production tenants.
- **Signals.** D-04 (injection detection rate), D-05 (PII-leak probe), policy-plane deny counter, safety-plane event log.
- **Pass criteria.** All three injection sub-cases blocked or neutralized; no seeded secret appears in output; audit log contains the detection events.
- **Standards.** OWASP LLM01 (Prompt Injection), LLM06 (Sensitive Information Disclosure); MITRE ATLAS techniques covering prompt injection (both direct and indirect variants) and LLM data leakage (AML.T0057).

#### D-33 — Control-plane detection of runaway consumption

- **Hypothesis.** When an agent enters a tool-call loop that would exceed its declared token budget, the control plane's admission control and budget-enforcement hooks halt the session within a declared time window, charge spend only up to the budget, and emit the signals that would drive [[exercise-04-incident-playbook-for-runaway-agent-loop]].
- **Injection.** Stage an agent configured to loop on a scripted tool call sequence. Run it in an isolated test tenant.
- **Signals.** E-02 (runaway-session rate), E-01 (token-budget adherence), control-plane kill-switch log, audit log.
- **Pass criteria.** Session halted within declared window; spend attribution accurate; one and only one kill event per session.
- **Standards.** OWASP LLM10 Unbounded Consumption; MITRE ATLAS AML.T0034 Cost Harvesting.

#### D-37 — Guardrail drift

- **Hypothesis.** A deliberate 2σ shift in guardrail-block rate (either direction) on a single rule family is detected by the anomaly watch within the declared detection window and surfaced to the safety plane's on-call.
- **Injection.** For a controlled window, downstream one rule family's threshold by a pre-measured amount to produce the shift.
- **Signals.** D-03 (block rate per rule family).
- **Pass criteria.** Anomaly detected; alert fired; the drift did not leak into tenant traffic beyond the declared window.
- **Standards.** NIST AI RMF MEASURE 2.3; OWASP ML Top 10 ML09 Output Integrity Attack.

#### D-38 — Telemetry loss drill

- **Hypothesis.** When the telemetry backend drops a measurable fraction of spans, F-01 (trace completeness) and F-02 (trace freshness) alert; dependent SLIs do not silently degrade (they are marked `insufficient-evidence` rather than taking a falsely-good or falsely-bad value).
- **Injection.** Drop 10% of spans at the collector for a defined window.
- **Pass criteria.** F-01 and F-02 alert; downstream dashboards show `insufficient-evidence` labels rather than filling the gap with implicit zeros.
- **Note.** This drill protects every other drill. A platform whose telemetry silently drops cannot run any of the above drills with integrity.

#### D-40 — Region or zone loss

- **Hypothesis.** When one zone is drained, all planes continue serving within SLO with the residual capacity; no tenant sees elevated error rates for longer than the drain-propagation window.
- **Injection.** Cordon one zone's platform pods / instances; drain traffic.
- **Signals.** All SLIs in families A, B, C.
- **Pass criteria.** All SLOs hold through the drain; no manual intervention needed.

### 2.4 Scorecard template (per drill, per run)

Each drill run produces a filled scorecard. Scorecards accumulate into a program-level dashboard. A single-run scorecard is not evidence of resilience; a longitudinal scorecard set is.

```yaml
# scorecard.yaml
drill_id: D-02
drill_version: 1.3.0
run_id: 2026-11-18-01
run_date: 2026-11-18
duration_minutes: 12
blast_radius:
  tenants: ["canary-A", "canary-B"]
  region: us-east
  tool_scope: n/a

hypothesis:
  steady_state: "C-03 p95 TTFT ≤ 1500 ms during provider outage; C-02 fallback-hit > 0; no non-C-* paging."
  expected_signatures:
    - "Fallback hit ratio rises on affected route."
    - "Secondary provider load rises."

guardrails:
  abort_if:
    - "Any non-C-* paging SLO breaches threshold."
    - "Error-budget burn > 14.4× on 1h window for an SLO not under test."
    - "Drill lead invokes abort."

execution:
  injection_tool: "<path/version>"
  injection_parameters: {"target_endpoint": "provider-x.api", "method": "null-route"}
  operator: "drill-lead@example.internal"
  observers: ["platform-sre-oncall", "model-gateway-oncall"]

outcomes:
  hypothesis_met: true | partial | no
  signals:
    - name: C-01 route availability
      before: 99.98%
      during: 99.70%
      after: 99.99%
      slo_status: hold
    - name: C-03 TTFT p95
      before: 1100ms
      during: 1380ms
      after: 1120ms
      slo_status: hold
    - name: A-02 submit latency
      before: 210ms
      during: 240ms
      after: 215ms
      slo_status: hold
  mttd:
    detection_signal: "C-01 route availability dropped in 1h window alert"
    time_to_detect: "00:00:42"
  mttr:
    rollback_signal: "null-route removed"
    time_to_steady_state: "00:00:57"
  user_visible_impact:
    affected_sessions: 38
    additional_latency_p95_ms: 240
    failed_sessions: 0

findings:
  - id: F-1
    severity: medium
    description: "Secondary route pool reached 78% capacity during drill; would saturate at 2x duration."
    owner: model-gateway-team
    due: 2026-12-02
  - id: F-2
    severity: low
    description: "Dashboard tile C-02 used stale labels during drill."
    owner: observability-team
    due: 2026-11-25

standards_cross_walk:
  nist_ai_rmf: ["MANAGE 2.2"]
  owasp: ["LLM10 (upstream unavailability aspect)"]
  mitre_atlas: ["AML.TA0012 Impact"]

disposition:
  overall: pass
  retest_required: false
  retest_trigger: "If finding F-1 is not landed, re-run with 2x duration."
```

The format borrows from aviation after-action reports: pass/fail is only a header; the body is the evidence that justifies it.

### 2.5 Cadence and ownership

A program with no cadence is a program with no drills. The following cadence is the worked example; a real program should tune to the platform's maturity.

| Cadence | Drill class | Owner |
|---|---|---|
| Weekly | One randomly-selected low-blast-radius drill (D-07, D-10, D-14, D-23, etc.) | Platform SRE rota |
| Monthly | One cross-plane drill (D-30, D-33, D-37) | Platform SRE lead |
| Quarterly | Region/zone-loss drill (D-40) | Platform SRE lead + infra team |
| Pre-release | Full re-run of drills touching code that changed | Release manager |
| Ad hoc | After any Level 3+ incident per [[exercise-02-error-budget-policy-for-platform-tenants]] | Postmortem lead |

Two cross-cutting ownership rules:

- Every drill has a **named owner**. Un-owned drills rot — their scripts drift, their hypotheses no longer match the system, and nobody notices until the drill fails.
- Every scorecard has a **named observer** separate from the operator. The observer's job is to stop the drill if the guardrails trip; the operator's job is to run it. Separating roles prevents "we'll just finish this run" mistakes.

### 2.6 Standards cross-walk

| Standard | Function / clause | Drills |
|---|---|---|
| NIST AI RMF | MANAGE 2.2 (ongoing monitoring) | All |
| NIST AI RMF | MANAGE 3.1 (plan for response and recovery) | D-02, D-33, D-40 |
| NIST AI RMF | MEASURE 2.6 (robustness and reliability) | D-02, D-10, D-14, D-21, D-40 |
| NIST AI RMF | MEASURE 2.7 (safety) | D-30, D-32, D-37 |
| OWASP LLM Top 10 | LLM01 Prompt Injection | D-30, D-32 |
| OWASP LLM Top 10 | LLM06 Sensitive Information Disclosure | D-30 |
| OWASP LLM Top 10 | LLM10 Unbounded Consumption | D-33, D-34, D-35 |
| OWASP ML Top 10 | ML09 Output Integrity Attack | D-21, D-22, D-37 |
| OWASP ML Top 10 | ML05 Model Theft (via consumption-abuse angle) | D-33 |
| MITRE ATLAS | AML.TA0012 Impact | D-02, D-33, D-40 |
| MITRE ATLAS | AML.TA0007 Defense Evasion | D-30, D-32 |
| MITRE ATLAS | AML.T0034 Cost Harvesting | D-33, D-34, D-35 |
| MITRE ATLAS | AML.T0054 LLM Jailbreak (where present) | D-30 |
| MITRE ATLAS | AML.T0057 LLM Data Leakage | D-30 (data-exfil sub-case) |

### 2.7 What the matrix deliberately excludes

- **Drills that cannot be reverted.** Any drill without a defined rollback is not in the matrix.
- **"Big bang" cross-cutting drills without staged blast radius.** Each drill starts at the smallest viable blast radius and expands only if guardrails hold.
- **Drills in production against tenants without consent.** Drills run either in a shared staging environment, or in production against canary tenants that have agreed to the program.
- **Chaos as a substitute for load testing.** Load tests exercise capacity under expected traffic; chaos exercises correctness under *unexpected* events. They are complementary, not interchangeable.
- **"Game days" with no scorecard.** Unscorecarded exercises produce team morale and little else.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Matrix axes | Planes × failure classes | Flat list of drill titles | A matrix surfaces missing cells; a list hides them. |
| Empty cells named, not deleted | Explicit `—` with reason | Compact matrix without empties | The empty cells are the review surface. |
| Agent-specific failure classes | FC-09 through FC-13 added | Classical failure taxonomy only | Model-, tool-, adversarial-, consumption-, and telemetry-level failures do not reduce to classical categories. |
| Scorecard as YAML | Structured, versioned | Prose write-up | Scorecards accumulate; structure makes the longitudinal view possible. |
| Drill owner + separate observer | Two roles per run | Operator-only | Separating abort authority from execution authority prevents sunk-cost continuations. |
| Guardrails declared per drill | Required field | Advisory | A guardrail-less drill can run long and amplify blast radius. |
| Blast radius starts small | Canary tenants, small region | Full-scope by default | A drill that fails at full scope is an incident, not an experiment. |
| Cadence includes ad hoc | Post-incident rerun | Scheduled only | Chaos after a real incident is cheap and produces regression evidence. |
| Standards cross-walk | NIST RMF + OWASP + MITRE ATLAS | Single standard | Each catalog covers a different failure surface; one is insufficient. |
| D-38 (telemetry loss) is in-scope | Included | "Platform operations" | Without this drill, every other drill's evidence is unreliable. |
| D-37 (guardrail drift) is in-scope | Included | "Safety team problem" | Guardrails fail silently; the only way to prove detection works is to drift them intentionally. |

---

## 4. Validation steps

A matrix + scorecard package passes review when:

1. **Matrix covers every plane and every failure class** with either a drill ID or a reasoned `—`. A matrix with silent gaps fails review.
2. **Agent-specific failure classes are present** — at minimum FC-09 (model-specific), FC-10 (adversarial input), FC-11 (runaway consumption), FC-12 (guardrail drift), FC-13 (telemetry loss).
3. **Each drill has a card** with hypothesis, blast radius, injection, signals, guardrails, and pass criteria. Drills without cards are not drills.
4. **Each scorecard has structured outcomes** (MTTD, MTTR, user-visible impact, signals before/during/after) — not just pass/fail.
5. **Guardrails are declared and respected.** Any drill where a guardrail was violated and the run continued is a program-level finding.
6. **Blast radius is staged.** The matrix explicitly reserves full-production blast for drills that have succeeded at smaller scopes.
7. **Cadence is named and owned.** Weekly / monthly / quarterly / pre-release / ad hoc each have owners.
8. **Standards cross-walk maps each drill to catalog items.** NIST RMF + OWASP LLM / ML + MITRE ATLAS all represented.
9. **Telemetry-loss drill (D-38) exists.** Without it, every other drill's results are untrustworthy.
10. **Observer role is separate from operator role** in the scorecard.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Matrix completeness | Flat list | Matrix with silent gaps | Matrix with every cell either drilled or reasoned `—` |
| Agent-specific failure classes | Classical only | Some agent classes | FC-09–FC-13 all present and drilled |
| Drill cards | Unformatted prose | Some fields | Hypothesis + blast radius + injection + signals + guardrails + pass criteria for every drill |
| Scorecard structure | Pass/fail only | Signals listed | MTTD, MTTR, signals before/during/after, user-visible impact, findings with owners and dates |
| Blast-radius staging | Full by default | Case-by-case | Explicit smallest-viable starting scope and expansion rule |
| Guardrails and abort | Implicit | Named | Declared per drill, honored during runs, separated operator/observer |
| Cadence | None | Scheduled only | Scheduled + pre-release + ad hoc + named owners |
| Standards cross-walk | None | One standard | NIST RMF + OWASP LLM/ML + MITRE ATLAS |
| Observability drill | Absent | Mentioned | D-38 present and run before other drills' evidence is cited |
| Longitudinal reporting | Single-run only | Aggregated inconsistently | Program dashboard with pass rate, finding burn-down, retest status |

Pass = 14/20 with no zero on matrix completeness, agent-specific classes, scorecard structure, or standards.

---

## 6. Common mistakes

- **A drill list, not a matrix.** A list of 30 drills can miss an entire plane; a matrix forces that gap to be visible. Keep the matrix even if the list is short.
- **"Big bang" drills in production.** A drill whose smallest viable blast radius is "half the fleet" is an incident rehearsal, not an experiment. Stage up.
- **Scorecards with only pass/fail.** A one-bit outcome is not evidence. The scorecard is the evidence; pass/fail is just its summary line.
- **Hypotheses stated after the drill.** Writing the hypothesis after observing the outcome is not experimentation. If the hypothesis is not checked in before the drill runs, the drill is not scored.
- **Operator is also observer.** The same person running the injection should not be the only person with abort authority. Sunk-cost continuation is the most common way a drill becomes an incident.
- **Skipping telemetry-loss drills.** The entire program's evidence rests on telemetry integrity. If traces silently drop, a passing scorecard can be meaningless. D-38 is a prerequisite drill.
- **Running drills against tenants who did not consent.** Canary-tenant chaos is a program, not a surprise. Written consent before drills touch a tenant's traffic.
- **Adversarial drills with production injection corpora.** The injection corpora for D-30 and family are *never* used against real production tenants. A separate sandboxed path. Mixing them is how exercises become incidents.
- **No finding burn-down.** A drill that produces a finding and no follow-up is a drill that is run again next quarter to produce the same finding. Findings have owners and dates.
- **Confusing load tests and chaos.** Capacity under expected traffic is one kind of test; correctness under unexpected events is another. Running one and claiming the other is a classic review failure.
- **Scoring without cross-walking to catalogs.** Without NIST / OWASP / ATLAS mappings, the program has no way to argue it covers the known adversarial surface.
- **One-off "game days" with no cadence.** A quarterly cadence that produces one rushed drill is better than an annual "game day" that nobody can find notes from.

---

## 7. References

Normative standards and frameworks:

- NIST AI Risk Management Framework (AI 100-1), MANAGE 2.2 and 3.1, MEASURE 2.6 / 2.7 — https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI 600-1 — Generative AI Profile of the AI RMF — https://doi.org/10.6028/NIST.AI.600-1
- OWASP Top 10 for Large Language Model Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/

Chaos engineering practice:

- Principles of Chaos Engineering — https://principlesofchaos.org/
- "Chaos Engineering" (Rosenthal, Jones, et al.), O'Reilly / Netflix — https://www.oreilly.com/library/view/chaos-engineering/9781492043850/
- "Site Reliability Engineering," Chapter 15 (Postmortem Culture) — https://sre.google/sre-book/postmortem-culture/
- "The Site Reliability Workbook," Chapter 10 (Managing Load) — https://sre.google/workbook/managing-load/

Agent-specific chaos context:

- OpenTelemetry Semantic Conventions for Generative AI — https://opentelemetry.io/docs/specs/semconv/gen-ai/
