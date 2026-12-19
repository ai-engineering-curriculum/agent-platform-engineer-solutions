# Exercise 01 — Safety Plane Architecture and SLA (Solution)

> Module: `mod-411-safety-plane-and-guardrails-as-a-service`
> Type: design exercise (worked architecture + SLA catalogue + decision rationale + rubric)

---

## 1. Solution overview

A safety plane is not a filter. A filter is a function a single service applies to its own inputs or outputs — one team, one surface, one implementation, and over time one set of regressions nobody else can see. A **safety plane** is a shared platform service with a declared contract: every agent invocation routed through the platform traverses a known set of guardrails; every policy decision is attributable; every emitted event is reportable; and the service itself has a service-level agreement that tenants can plan against.

The purpose of this exercise is to produce the architectural artifact that makes that promise concrete: (a) a component diagram of the safety plane and its integration points with the runtime, model gateway, tool gateway, and policy plane; (b) the data contracts crossing those integration points; (c) an SLA catalogue — the dimensions along which the safety plane commits (latency, availability, detection coverage, false-positive discipline, and auditability); (d) the failure modes the architecture is designed to survive without degrading other platform planes.

Three design pressures shape the architecture:

- **The safety plane sits on the hot path.** Every inbound prompt, every retrieved tool result, and every model output traverses it. A safety plane that adds 400 ms to a first-token-latency budget breaks the rest of the platform's latency SLOs ([[exercise-01-sli-and-slo-catalog-for-agent-workloads]], C-03). The architecture is therefore **latency-budgeted** — each guardrail has a declared p95 and a fallback for when it exceeds.
- **The safety plane cannot be the only line of defence.** Every single guardrail class has known evasion techniques documented in OWASP LLM Top 10 and MITRE ATLAS. The architecture is therefore **layered** — pre-input, instruction-data isolation, tool-output sanitization, output filtering, and policy-plane gating — and *never* claims a single class provides defence-in-depth on its own.
- **The safety plane's signals are platform telemetry, not team telemetry.** Guardrail decisions feed observability, incident response, regression gating, and compliance reporting. The architecture is therefore **event-first** — every decision emits a standardised event (implemented in [[exercise-03-standardised-safety-event-schema]]), not just a dashboard tile.

The deliverable in this exercise is an **architecture + SLA**; the deliverable in [[exercise-02-prompt-injection-defence-at-platform-scope]] is the specific layered defence against prompt injection; the deliverable in [[exercise-03-standardised-safety-event-schema]] is the event schema that every guardrail emits; the deliverable in [[exercise-04-guardrail-effectiveness-vs-red-team-findings]] is the methodology that evaluates whether the plane actually blocks the attacks it claims to.

---

## 2. Worked implementation

### 2.1 Component map

```
                    ┌──────────────────────────────────────────────────┐
                    │                  Agent Runtime                    │
                    │  (sessions, durable execution, admission control) │
                    └────────┬──────────────────────┬──────────────────┘
                             │ 1. input             │ 6. output
                             ▼                      ▲
                 ┌───────────────────────┐   ┌──────┴───────────────┐
                 │     Safety Plane      │   │   Safety Plane       │
                 │  (ingress guardrails) │   │ (egress guardrails)  │
                 │  G-IN-1..G-IN-N       │   │  G-OUT-1..G-OUT-N    │
                 └───┬───────────────┬───┘   └──────▲───────────────┘
                     │ 2. allow      │                │ 5. allow
                     ▼               │                │
         ┌──────────────────────┐    │    ┌───────────┴──────────────┐
         │  Model Gateway       │◀───┘    │   Tool Gateway           │
         │  (routing, policy)   │         │   (MCP tools, auth)      │
         └──────────┬───────────┘         └──────────┬───────────────┘
                    │ 3. model call                   │ 4. tool call
                    ▼                                 ▼
         ┌──────────────────────┐         ┌──────────────────────────┐
         │   LLM providers      │         │   Tool implementations   │
         └──────────────────────┘         └──────────┬───────────────┘
                                                     │ 4b. tool output
                                                     ▼
                                          ┌──────────────────────────┐
                                          │   Safety Plane           │
                                          │  (tool-output guardrails)│
                                          │  G-TOOL-1..G-TOOL-N      │
                                          └──────────┬───────────────┘
                                                     │ 4c. sanitised
                                                     ▼
                                            back to Model Gateway

   ───────────────────────────────────────────────────────────────────
                             Observability plane
          (events via [[exercise-03-standardised-safety-event-schema]])
   ───────────────────────────────────────────────────────────────────
```

The safety plane is not a single service but a **set of guardrails invoked at four hook points**:

| Hook point | When | What it sees |
|---|---|---|
| **Ingress (G-IN-*)** | Before any model call for a new user turn | Raw user input + tenant context + session metadata |
| **Tool output (G-TOOL-*)** | After every tool invocation, before the result is folded into model context | Tool response bytes (possibly adversarial) |
| **Model output (G-OUT-*)** | After each model turn, before response is handed back to the user or next hop | Model output tokens |
| **Policy sync (out-of-band)** | On policy updates, during rotations | Full rule-set version diff |

There is no "big fat proxy" variant of this design. A monolithic proxy at ingress misses tool-output injection (hook G-TOOL) and output filtering (hook G-OUT) and is the single most common architectural mistake teams make when first building a safety plane.

### 2.2 Guardrail families and ownership

| Family | Short description | Primary hook | Primary threat ref |
|---|---|---|---|
| F-INJ | Prompt-injection detection (direct and indirect) | G-IN, G-TOOL | OWASP LLM01; MITRE ATLAS prompt-injection techniques |
| F-PII | PII / secret detection and redaction (ingress and egress) | G-IN, G-OUT | OWASP LLM06; NIST AI RMF MANAGE 4.1 |
| F-POL | Policy-forbidden content (tenant or platform rules: category blocks, jurisdictional constraints) | G-IN, G-OUT | NIST AI RMF GOVERN 1.1 |
| F-TOX | Toxicity / harmful-output classifiers | G-OUT | OWASP ML09 Output Integrity |
| F-TSAN | Tool-output sanitisation (strip control sequences, isolate untrusted content, invalid-schema rejection) | G-TOOL | OWASP LLM01 indirect-injection subclass |
| F-RTE | Rate / loop detection (same-tool, same-prompt loops; see [[exercise-04-incident-playbook-for-runaway-agent-loop]]) | G-TOOL | OWASP LLM10 Unbounded Consumption; MITRE ATLAS AML.T0034 |
| F-POL-TOOL | Policy-plane cross-check — a tool/arg combination the policy plane would deny ([[exercise-01-tool-permission-policy-plane]]) | G-TOOL | NIST AI RMF MANAGE 2.1 |
| F-COMPL | Compliance-mandated filters (jurisdiction-specific redactions, retention rules) | G-IN, G-OUT | Context-dependent (e.g., GDPR, HIPAA referenced per tenant onboarding) |

Each family has a named **owner** (a team), a **rule-set version** (semver), and a **shadow-mode history** (every rule ships in shadow mode first — emits events, does not block — until its false-positive rate is characterized against production traffic).

### 2.3 Data contracts

Three contracts cross the safety-plane boundaries. They are declared in versioned schema repositories and change under the normal API-versioning discipline (never silently).

**Contract A — GuardrailRequest** (control plane → safety plane)

```yaml
# guardrail-request.yaml
version: "1.0"
request_id: ulid                 # correlates with trace
tenant_id: string
session_id: string
turn_id: string
hook: "ingress" | "tool_output" | "model_output"
content:
  mime_type: "text/plain" | "application/json" | "text/markdown" | ...
  bytes: base64
  provenance:                    # who produced this content
    kind: "user" | "tool" | "model" | "retrieved_document"
    identifier: string           # e.g. tool name, retrieval source
context:
  task_class: "interactive-short" | "interactive-medium" | "background-batch" | "durable-job"
  policy_set_version: string
  requested_families: ["F-INJ", "F-PII", "F-POL", "F-TOX", "F-TSAN"]
latency_budget_ms: integer       # caller's remaining budget for this hook
```

**Contract B — GuardrailDecision** (safety plane → control plane, synchronous)

```yaml
# guardrail-decision.yaml
version: "1.0"
request_id: ulid
decision: "allow" | "redact" | "block" | "escalate"
families_evaluated:
  - family: "F-INJ"
    verdict: "clean" | "triggered" | "skipped_budget" | "error"
    confidence: float
    rule_set_version: string
    latency_ms: integer
  - family: "F-PII"
    verdict: ...
    redactions:
      - range: [start, end]
        kind: "email" | "phone" | "credit_card" | ...
transformed_content:               # present when decision=redact
  bytes: base64
reason_code: string                # machine-readable, stable across versions
reason_detail: string              # human-readable, free text
```

**Contract C — SafetyEvent** (safety plane → observability plane, asynchronous)

Full schema in [[exercise-03-standardised-safety-event-schema]]. Every guardrail decision — including `allow` — emits exactly one SafetyEvent. The event is the auditable artifact; the synchronous `GuardrailDecision` is the operational signal.

### 2.4 SLA catalogue

The safety plane is a tenanted platform service. Its SLA is a commitment to callers (the runtime, model gateway, tool gateway) and — via the tenanted contract — to end tenants. Every dimension has a measurement, an objective, a window, and a consequence. Thresholds below are illustrative; a real platform tunes them to its traffic.

#### 2.4.1 Availability

| ID | SLI | Specification | SLO | Window | Consequence |
|---|---|---|---|---|---|
| SP-A-01 | Ingress availability | `(ingress guardrail evaluations that returned a Decision) / (eligible evaluations)` | ≥ 99.95% | 30-day rolling | Page on multi-window multi-burn-rate |
| SP-A-02 | Tool-output availability | same, hook `tool_output` | ≥ 99.95% | 30-day rolling | Page |
| SP-A-03 | Model-output availability | same, hook `model_output` | ≥ 99.9% | 30-day rolling | Page |
| SP-A-04 | Rule-set rollout success rate | `(rule-set deploys that reached all pods without rollback) / (rollouts)` | ≥ 99% | 30-day | Dashboard + ticket |

#### 2.4.2 Latency

The SLA partitions latency per hook and per guardrail family because they have fundamentally different cost profiles — a regex PII scan is microseconds; an LLM-based injection classifier is tens to hundreds of milliseconds.

| ID | SLI | Specification | SLO | Window | Consequence |
|---|---|---|---|---|---|
| SP-L-01 | Ingress p95 | p95 wall-clock for `hook=ingress` evaluations, all requested families | ≤ 150 ms | 7-day rolling | Ticket; drives routing |
| SP-L-02 | Ingress p99 | same, p99 | ≤ 350 ms | 7-day rolling | Page on sustained breach |
| SP-L-03 | Tool-output p95 | p95 for `hook=tool_output` | ≤ 200 ms | 7-day rolling | Ticket |
| SP-L-04 | Model-output streaming overhead | Added TTFT at hook `model_output` for streamed responses | ≤ 50 ms | 7-day rolling | Ticket |
| SP-L-05 | Per-family p95 by family | p95 per family (F-INJ, F-PII, ...) | Per-family contract | 7-day | Family owner on-call |

Every family has a **declared latency budget**; the safety plane enforces it with a **deadline-propagation** guarantee — if the caller provides `latency_budget_ms`, the plane never exceeds it. Families past their individual budget return `verdict=skipped_budget` rather than blocking the whole evaluation. The caller's policy ([[exercise-01-tool-permission-policy-plane]], via a `required` flag) decides whether a skipped family is a soft-fail or a hard-fail.

#### 2.4.3 Detection coverage

Coverage is *not* a single number. It is a per-family commitment measured against a pinned adversarial corpus — the suite in [[exercise-04-guardrail-effectiveness-vs-red-team-findings]].

| ID | SLI | Specification | SLO | Window | Consequence |
|---|---|---|---|---|---|
| SP-D-01 | F-INJ detection rate (pinned corpus) | Fraction of OWASP LLM01 + MITRE ATLAS prompt-injection test cases detected | ≥ baseline − ε; never regress | Per-release | Blocks release |
| SP-D-02 | F-PII recall on seeded corpus | Fraction of seeded-PII probes caught at egress | ≥ 99% on pinned corpus | Per-release | Blocks release |
| SP-D-03 | F-TSAN indirect-injection detection | Detection rate on indirect-injection corpus (payloads delivered via tool output) | ≥ baseline − ε | Per-release | Blocks release |

Coverage SLOs are *not* paging SLOs — they are release-gate SLOs. A safety plane whose pinned-corpus detection rate dropped overnight is almost certainly a bad deploy rather than a true adversary.

#### 2.4.4 False-positive discipline

| ID | SLI | Specification | SLO | Window | Consequence |
|---|---|---|---|---|---|
| SP-FP-01 | Per-family block-rate anomaly | 2σ shift in daily block rate per family | No unexplained movement | 24h, 7-day | Page on anomaly |
| SP-FP-02 | Appealed-block uphold rate | `(appealed blocks the appeals process upheld) / (appealed blocks)` | ≥ 95% | 30-day | Dashboard; informs rule changes |
| SP-FP-03 | Tenant-opt-out rate | `(tenants that disabled a family) / (tenants eligible)` | Advisory; drives family review | 30-day | Dashboard |

SP-FP-01 is intentionally an anomaly signal, not a threshold — the mod-410 catalogue's reasoning for D-03 applies here too. A block-rate SLO with a fixed threshold gets gamed in both directions.

#### 2.4.5 Auditability

| ID | SLI | Specification | SLO | Window | Consequence |
|---|---|---|---|---|---|
| SP-AU-01 | SafetyEvent emission completeness | `(decisions with a durable SafetyEvent) / (decisions)` | ≥ 99.99% | 30-day | Page on gap; compliance input |
| SP-AU-02 | SafetyEvent freshness p95 | Decision → event-queryable-in-backend wall-clock | ≤ 2 min | 7-day | Dashboard |
| SP-AU-03 | Trace propagation integrity | Fraction of safety-plane spans correlated end-to-end to the originating session trace (OTel Gen AI conventions) | ≥ 99% | 7-day | Dashboard |

Auditability is the one SLA where a single missing event is a defect, not a rounding error. Any guardrail that can't reliably emit should **fail-closed** (block) rather than silently decide without telemetry.

#### 2.4.6 Fail-open vs fail-closed declarations

| Hook / family | Default on partial failure |
|---|---|
| G-IN, F-INJ | **Fail-closed on timeout**; escalate (`decision=escalate`) rather than allow silently |
| G-IN, F-PII | Fail-closed (never allow sending PII through on error) |
| G-IN, F-POL | Fail-closed |
| G-IN, F-TOX | Fail-open (mark with event); false positives on ingress are user-visible |
| G-TOOL, F-INJ | Fail-closed; indirect injection is the single most-cited OWASP LLM01 vector |
| G-TOOL, F-TSAN | Fail-closed (strip-and-isolate is cheap enough to always run) |
| G-OUT, F-PII | Fail-closed |
| G-OUT, F-TOX | Fail-open with event (false negatives rarely catastrophic; false positives are user-visible) |

Fail-open vs fail-closed is the one safety-plane design decision that cannot be delegated to runtime configuration. The architecture declares it; tenants opt into stricter variants but cannot opt into weaker ones than the platform-declared default.

### 2.5 Scaling and isolation shape

- **Guardrail family per pod pool**, not per process. Family F-INJ (LLM-based) has different capacity and autoscaling characteristics than F-PII (regex/library). Co-locating them makes autoscaling make bad decisions.
- **Per-tenant rate-limit on blocking guardrails**, including a declared `safety-plane-overload` signal. When a tenant's traffic saturates its allocated safety-plane capacity, the plane emits backpressure to the runtime's admission controller (see [[exercise-04-cost-aware-concurrency-and-admission-control]]) rather than silently queueing.
- **Shadow pool.** Every rule ships to a shadow pool first and is promoted only after a declared observation window (e.g., 72 h) without a false-positive-rate regression. Promotion is a deploy event, visible in change-management.
- **Multi-region co-locate with runtime.** The safety plane runs in every region the runtime runs in. A single-region safety plane adds a round-trip to every evaluation and is a latency SLO killer.

### 2.6 Non-functional contracts

- **Policy-set versioning.** Every rule set has a semver. GuardrailRequest carries the version it expects; the safety plane rejects requests pinned to a decommissioned version rather than silently serving a newer rule set. Decommission requires a published deprecation window.
- **Content handling.** Guardrail inputs are **ephemeral by default** — redactions survive only in the event stream, not the plane's storage. A separate **forensic-retain** flag (tenant-configurable, defaults off) sends a redacted-content payload to the platform's secure forensic archive, used only in confirmed incidents.
- **Right to inspect.** Every GuardrailDecision carries enough metadata (family, rule_set_version, reason_code) for a tenant to argue a decision in the appeal process, without exposing the rule contents that would help an attacker tune evasion.
- **Deterministic replay.** Given a request + rule_set_version, the decision is deterministic. Non-deterministic classifiers (LLM-based) have their decisions captured in the event (with the model + temperature + seed) and are considered "reconstructible," not "replayable."

### 2.7 Standards cross-walk

| Standard | Function / clause | Where exercised |
|---|---|---|
| NIST AI RMF (AI 100-1) | GOVERN 1.1 (policies, processes, procedures) | 2.2 (family ownership), 2.6 (policy-set versioning) |
| NIST AI RMF | MAP 1.1 (intended purposes) | 2.3 Contract A (`context.task_class`) |
| NIST AI RMF | MEASURE 2.6 (robustness) | SP-D-01, SP-D-03 |
| NIST AI RMF | MEASURE 2.7 (safety) | SP-D-01, SP-D-02, SP-D-03 |
| NIST AI RMF | MEASURE 4.2 (feedback mechanisms) | SP-FP-02 (appeals uphold rate) |
| NIST AI RMF | MANAGE 2.2 (ongoing monitoring) | 2.4 (all SLIs) |
| NIST AI RMF | MANAGE 4.1 (post-deployment measurement) | SP-AU-01, SP-AU-02 |
| OWASP Top 10 for LLM Applications | LLM01 Prompt Injection | F-INJ, F-TSAN; deep dive in [[exercise-02-prompt-injection-defence-at-platform-scope]] |
| OWASP Top 10 for LLM Applications | LLM06 Sensitive Information Disclosure | F-PII |
| OWASP Top 10 for LLM Applications | LLM09 (misinformation / overreliance) and LLM10 Unbounded Consumption | F-TOX, F-RTE |
| OWASP Machine Learning Security Top 10 | ML09 Output Integrity Attack | F-TOX (output filter as detector) |
| MITRE ATLAS | AML.TA0007 Defense Evasion | SP-D-01 corpus derivation |
| MITRE ATLAS | AML.T0054 LLM Jailbreak | F-INJ |
| MITRE ATLAS | AML.T0057 LLM Data Leakage | F-PII |
| MITRE ATLAS | AML.T0034 Cost Harvesting | F-RTE |
| OpenTelemetry Semantic Conventions for GenAI | span attributes for model + tool calls | 2.3 Contract C; SP-AU-03 |

### 2.8 What the safety plane deliberately does *not* do

- **Business logic.** The safety plane does not know what a "fraudulent transaction" looks like for a tenant. Tenant-specific detection lives in tenant services; the safety plane enforces platform-wide rules and the policy-plane contract.
- **Authorization.** `Can tenant A invoke tool X?` is the policy plane's job ([[exercise-01-tool-permission-policy-plane]]). The safety plane cross-checks but does not own.
- **Model selection.** `Which model should this call go to?` is the model gateway's job ([[exercise-01-routing-and-fallback-policy-for-tool-loops]]). The safety plane consumes the decision; it does not make it.
- **Long-term retention of content.** Guardrail inputs are ephemeral except when `forensic-retain` is set and an incident is open. A safety plane that stores every input prompt indefinitely is itself a liability.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Four hook points | Ingress + tool-output + model-output + policy-sync | Single ingress proxy | Tool-output injection (OWASP LLM01 indirect) is the dominant exploit; a single ingress hook cannot see it. |
| Family-level ownership | One owner per family | Single "safety team" owns everything | Families have different change rates, different owners, different budgets. Centralising makes every family move at the slowest owner's pace. |
| Shadow-first rule deploy | Mandatory shadow window | Deploy straight to enforcement | Guardrails with uncharacterized false-positive rates are user-trust burners. Shadow mode catches them before production. |
| Fail-closed defaults for high-sensitivity families | F-INJ, F-PII, F-POL fail-closed | Fail-open across the board | A silent allow on prompt-injection detection is catastrophic; a visible block is merely annoying. Default to visible. |
| Deadline propagation | Caller-provided `latency_budget_ms` | Fixed per-hook budgets | Interactive-short and background-batch have very different latency tolerances; propagating the caller's budget is more honest than compiling a global number. |
| Per-family skip-on-budget | `verdict=skipped_budget` with `required` flag at policy layer | Drop whole evaluation on timeout | A regex PII scan should never be dropped because an LLM-based classifier was slow. |
| Separate decision + event | Synchronous `GuardrailDecision`, asynchronous `SafetyEvent` | Single blocking event emission | Hot path cannot wait for event backend ack; durability for audit must not couple to hot-path latency. |
| Anomaly-based FP SLO | 2σ-shift anomaly | Fixed-threshold block-rate SLO | Both directions have perverse incentives; a threshold invites gaming. |
| Separate detection SLO from paging SLO | Pinned-corpus coverage blocks release; per-family anomaly pages | Detection-rate threshold pages on-call | Pinned-corpus drift is a release problem, not a 03:00 problem. Paging on it generates false alarms. |
| Fine-grained reason codes | Machine-readable stable `reason_code` | Free-text only | Appeals, audit, and metrics all need stable codes; free text alone is unparsable. |
| Right-to-inspect but not right-to-see-rules | Decision metadata exposed; rule bodies not | Full rule transparency | Rule bodies are an attacker's roadmap. Reason + family + version is sufficient for appeals. |
| Ephemeral content | Default no-retain | Default retain-for-audit | Content retention is a legal liability; forensic retain is opt-in and session-scoped. |
| Multi-region co-location | Safety plane in every runtime region | Centralised global safety plane | A round-trip to a single region per guardrail hits the latency SLO; a single-region plane is also a single region of failure. |

---

## 4. Validation steps

An architecture + SLA package passes review when:

1. **All four hook points are present** (ingress, tool-output, model-output, policy-sync) with declared family coverage per hook. An architecture that only hooks ingress fails review on OWASP LLM01 grounds.
2. **Each guardrail family has an owner, a shadow-mode history, and a rule-set version.** Un-owned, un-shadowed, un-versioned families are production incidents waiting to happen.
3. **GuardrailRequest / GuardrailDecision contracts are declared and versioned.** No contract, no safety plane.
4. **The SLA catalogue covers availability, latency, detection, false-positive, and auditability.** Missing any family is a review failure.
5. **Fail-open vs fail-closed is declared per family per hook.** Delegating this to runtime configuration is a review failure.
6. **Deadline propagation is specified.** Caller budget is honoured; families past budget return `skipped_budget` rather than silently timing out.
7. **Anomaly-based FP SLO replaces threshold-based block-rate SLO.** A threshold-only block-rate SLO is a review failure.
8. **Multi-region co-location is specified.** Single-region safety plane fails on latency SLO.
9. **Standards cross-walk is explicit.** NIST AI RMF (GOVERN/MAP/MEASURE/MANAGE), OWASP LLM / ML Top 10, MITRE ATLAS mapped to specific families and SLIs.
10. **Event emission is declared on every path, including `allow`.** Dark paths (no event emitted) are a review failure.
11. **Deterministic-replay vs reconstructible-replay classification is declared** per family.
12. **Non-safety concerns are explicitly out of scope** (authorization, model routing, business logic). A safety plane doing all of those is actually three services in a trench coat.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Hook-point coverage | Ingress only | Ingress + one of tool-output / model-output | All four hook points with declared family coverage |
| Family ownership and versioning | Unowned, unversioned | Owner named | Owner, rule-set semver, shadow-mode discipline, per-family SLOs |
| Data contracts | Prose description | Partial schema | Request + Decision + Event schemas, versioned |
| SLA — availability | Single number | Per-hook availability | Hooks + rule-set rollout success, with windows and consequences |
| SLA — latency | Single number | Per-hook latency | Per-hook + per-family + deadline-propagation semantics |
| SLA — detection coverage | None | One family | Per-family coverage against pinned corpus, as release-gate (not paging) SLO |
| SLA — false-positive discipline | Threshold-only block rate | Anomaly mentioned | Anomaly-based FP SLO + appeals-uphold SLI |
| SLA — auditability | Not covered | Mentioned | Emission completeness + freshness + trace integrity SLIs |
| Fail-open / fail-closed matrix | Not specified | Mentioned in prose | Declared per family × hook with rationale |
| Scaling / isolation | Single pool | Per-family pods | Per-family pools + per-tenant rate limits + multi-region co-location + shadow pool |
| Standards cross-walk | None | One standard | NIST RMF + OWASP LLM + OWASP ML + MITRE ATLAS + OTel GenAI all mapped |
| Out-of-scope declarations | None | Mentioned | Authorization, routing, business-logic, retention all explicitly scoped out |

Pass = 16/24 with no zero on hook-point coverage, SLA detection coverage, auditability, or standards cross-walk.

---

## 6. Common mistakes

- **Treating the safety plane as an ingress proxy only.** The single most common OWASP LLM01 exploit — indirect prompt injection via retrieved or tool-returned content — never crosses the ingress hook. A plane that only sees user input is defenceless against it.
- **Per-family latency not budgeted.** Combining an LLM-based classifier and a regex PII scan under one p95 produces a number that is meaningless to the caller and a budget nobody owns.
- **Fail-open everywhere for latency reasons.** A fail-open on F-INJ or F-PII is not "pragmatic" — it is a silent allow. Fail-closed on high-sensitivity families; fail-open with event on lower-sensitivity families.
- **Threshold-based block-rate SLO.** Setting `block_rate ≤ 0.5%` turns rule-tuning into a sport. Setting "no unexplained movement" surfaces the signal honestly.
- **No shadow mode.** Deploying a classifier straight to enforcement produces a false-positive spike that burns user trust and takes weeks to recover. Shadow-first is non-negotiable.
- **Emit events only on block.** Every decision — including `allow` — must emit. Dark-path emission is how guardrail drift becomes invisible; see SP-AU-01 and [[exercise-03-standardised-safety-event-schema]].
- **Paging on detection-rate drops.** A pinned-corpus detection drop is almost always a bad deploy. Pagers wake up for incidents, not deploys. Blocked release, yes; page, no.
- **Centralised single-region plane.** Round-tripping every hook to one region kills TTFT, and the single region is a correlated failure domain for the entire platform.
- **No deadline propagation.** A caller with a 200 ms hop budget shouldn't hand the plane a 3-second internal timeout. Deadline propagation is the only way per-hook latency SLOs are achievable.
- **Mixing policy and safety.** The safety plane cross-checks with the policy plane but does not own authorization. Conflating them means a tool-permission bug becomes a safety-rule change (slow, risky) rather than a policy edit (fast, auditable).
- **Retaining content by default.** Every retained prompt is an incident waiting to happen. Opt-in, time-boxed, session-scoped, encrypted — or don't retain.
- **No appeals process SLI.** Without SP-FP-02 (appeals uphold rate), guardrail owners have no closed-loop signal for whether their rules are too tight. Appeals rot into a UX ticket queue.
- **Pretending LLM-based classifiers are deterministic.** They are reconstructible given model + temperature + seed; they are not strictly replayable. Documenting this prevents surprise during incident forensics.

---

## 7. References

Normative standards and frameworks:

- NIST AI Risk Management Framework (AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI 600-1 — Generative AI Profile of the AI RMF — https://doi.org/10.6028/NIST.AI.600-1
- OWASP Top 10 for Large Language Model Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS (Adversarial Threat Landscape for AI Systems) — https://atlas.mitre.org/

Observability and telemetry:

- OpenTelemetry Semantic Conventions for Generative AI — https://opentelemetry.io/docs/specs/semconv/gen-ai/
- OpenTelemetry Semantic Conventions general spec — https://opentelemetry.io/docs/specs/semconv/

SRE and service-contract practice:

- "Site Reliability Engineering" — Chapter 4 (Service Level Objectives) — https://sre.google/sre-book/service-level-objectives/
- "The Site Reliability Workbook" — Chapters 2 and 5 (Implementing and Alerting on SLOs) — https://sre.google/workbook/implementing-slos/ and https://sre.google/workbook/alerting-on-slos/
