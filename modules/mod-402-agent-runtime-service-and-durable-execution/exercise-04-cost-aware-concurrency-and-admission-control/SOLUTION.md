# Exercise 04 — Cost-Aware Concurrency and Admission Control (Solution)

> Module: `mod-402-agent-runtime-service-and-durable-execution`
> Type: implementation exercise (runnable pseudocode + validation steps + rubric)

---

## 1. Solution overview

Agent runs consume resources on multiple axes at once — **concurrency slots**, **tokens**, **dollars**, and **downstream rate (model + tool RPS)**. A single scalar ("requests per second") does not model them. The job of this exercise is to produce an **admission controller** that sits in front of the runtime and decides, for each incoming run or step, one of: `admit`, `queue`, `shed`, or `degrade`.

Three design decisions define the solution:

1. **Model cost in a currency that composes.** Use a normalized "cost unit" per run derived from projected token count × price tier × tool fan-out, so one knob trades off against another in the same ledger.
2. **Separate *per-tenant quotas* from *global safety limits*.** Quotas are business policy; safety limits are system survival. Both deny, but they deny for different reasons and page different people.
3. **Backpressure, not failure, by default.** Queue admitted-but-unready work; reject only when the queue is full or the cost ceiling is hit; prefer *degradation* (cheaper model, smaller context) over *shedding* where the agent contract allows it.

The controller is implemented as a token-bucket-per-resource plus a priority queue, with a small pre-call estimator and a post-call ledger that reconciles estimated vs actual spend. It is designed to interoperate with the resume logic from exercise 03 (admission is per-step, not only per-run) and the session contract from exercise 01 (tenant identity is already carried by `session_id`).

---

## 2. Worked implementation

### 2.1 Resource model

| Resource | Unit | Replenishes | Who owns the limit |
|---|---|---|---|
| **Concurrency slots** | integer (concurrent runs or active workers) | on run/step completion | platform (global) + tenant (per-tenant cap) |
| **Model tokens** | input + output tokens per model tier | per-minute bucket | platform (provider rate limit) + tenant (daily budget) |
| **Spend** | USD-equivalent "cost units" | per-day bucket | tenant (billing) + platform (anomaly ceiling) |
| **Tool RPS** | requests-per-second, per tool | per-second bucket | tenant (soft) + per-tool (hard) |

Every admission decision checks *all four* buckets. The first bucket to deny wins; the decision carries the reason code.

### 2.2 Cost estimator

Before admitting a step, estimate cost. For a model call:

```python
def estimate_cost(call: ModelCall) -> CostEstimate:
    # Input tokens are known; output tokens are a projection with an uncertainty band.
    in_tok  = count_tokens(call.prompt, model=call.model)
    out_p50 = call.max_output_tokens or default_p50(call.model, call.task_hint)
    out_p99 = min(call.max_output_tokens_hard_cap, out_p50 * 2)   # bounded
    price   = price_table[call.model]                              # $/MTok in, $/MTok out
    return CostEstimate(
        in_tokens   = in_tok,
        out_tokens  = Range(out_p50, out_p99),
        usd_p50     = in_tok/1e6*price.in_ + out_p50/1e6*price.out_,
        usd_p99     = in_tok/1e6*price.in_ + out_p99/1e6*price.out_,
    )
```

For a tool call, estimate `rps=1` plus a flat "steps-remaining" allowance derived from the orchestration graph. Agent authors supply a `cost_hint` (e.g., "this run usually makes 3 model calls"), which the controller uses but does not trust — it reconciles against actuals in the post-call ledger (§2.5).

### 2.3 Admission decision

```python
def admit(request: AdmissionRequest) -> AdmissionDecision:
    tenant = request.tenant
    est    = estimate_cost(request.next_call)

    # 1. Global safety first — if the platform is over its ceiling, reject.
    for b in GLOBAL_BUCKETS:
        if not b.has_capacity(est):
            return Deny(code="platform_safety", bucket=b.name)

    # 2. Per-tenant quota — reject or degrade based on tenant policy.
    for b in tenant_buckets(tenant):
        if not b.has_capacity(est):
            if can_degrade(request, b):
                degraded = degrade(request, b)                      # e.g., cheaper model
                return Admit(degraded_request=degraded, reason=f"degrade:{b.name}")
            if can_queue(request, b):
                return Queue(priority=priority_of(request), reason=b.name)
            return Deny(code="tenant_quota", bucket=b.name)

    # 3. Downstream guard — concurrency and tool RPS.
    if not concurrency_slot_available(tenant):
        return Queue(priority=priority_of(request), reason="concurrency")
    if request.next_call.is_tool and not tool_rps_available(request.next_call.tool):
        return Queue(priority=priority_of(request), reason="tool_rps")

    reserve_all(tenant, est)                                        # reserves on all buckets
    return Admit(reason="ok")
```

Key properties:

- **Reservations, not post-hoc deductions.** We debit on admit (based on p99 or configured percentile), then settle on the post-call ledger. This prevents a thundering herd of parallel admissions that each individually looked under limit.
- **Deny reasons are first-class.** Every denial carries a `code` and `bucket`; metrics and logs expose both so SREs can triage a surge.

### 2.4 Priority queue and backpressure

- Queue is bounded per tenant and globally; overflow triggers shed with a 429-equivalent response.
- Priority classes (illustrative): `interactive`, `batch`, `maintenance`. Within a class, FIFO. A per-tenant weight prevents one noisy tenant from starving others.
- Age-based promotion: a run queued longer than `promote_after` moves up one class, bounded by `max_class`, to avoid indefinite starvation.
- Shed policy: when queue is full, reject the *lowest* priority item (either the incoming request or the queue tail), and emit a specific metric so the SRE playbook can respond.

```python
class PriorityQueueByTenant:
    def push(self, req): ...
    def pop(self) -> Optional[Request]:
        # Weighted-fair across tenants, FIFO within class, age-promoted.
        ...
    def shed(self):
        # Called when global capacity is exhausted; pops lowest-value tail.
        ...
```

### 2.5 Post-call ledger (actual spend reconciliation)

```python
def on_call_complete(record: CallRecord):
    actual = CostEstimate(in_tokens=record.in_tokens,
                          out_tokens=Range(record.out_tokens, record.out_tokens),
                          usd_p50=record.usd, usd_p99=record.usd)
    settle_reservation(record.reservation_id, actual)    # may refund or debit extra
    update_estimator_stats(record.model, record.task_hint, actual)  # improves future p50/p99
```

The estimator improves over time; the ledger prevents under-counting. Both feed a per-tenant dashboard.

### 2.6 Graceful degradation

When admit returns a `degrade` decision, the controller mutates the request before admitting:

- Swap the model for a cheaper tier within the same family (tenant must have opted in).
- Shrink `max_output_tokens` to the p50 projection.
- Reduce parallel tool fan-out (sequential instead of concurrent).

Degradations are always logged with reason and never change *correctness* behavior (same tools, same final step contract) — only cost and latency.

### 2.7 Interaction with exercise 03

Admission control runs at every *step*, not only at *run start*. A run that was admitted an hour ago may be denied a new step today if the tenant hit its daily ceiling. The orchestrator from exercise 03 handles this as:

- `Deny(code="tenant_quota")` → persist a `commit` step of type `terminated_by_quota` with a next-reset timestamp. The run resumes after reset, or the tenant is notified.
- `Queue` → the orchestrator holds and polls (or awaits a signal) until admission fires. The step log records a `queued` observation step so resume behavior is unchanged.
- `Admit(degraded_request=...)` → the orchestrator records the degradation in the step log (so replay is deterministic — see exercise 03's purity requirements).

### 2.8 Metrics (non-optional)

- `admission_decision_total{outcome, code, tenant, class}` — counter
- `admission_queue_depth{tenant, class}` — gauge
- `admission_queue_wait_seconds{tenant, class}` — histogram
- `admission_reservation_delta_usd{tenant}` — histogram (actual − estimated), signed
- `admission_degradation_total{from_model, to_model, tenant}` — counter
- `admission_shed_total{code, tenant}` — counter

These feed a per-tenant and per-platform dashboard; the shed and queue-wait metrics are the SRE indicators that admission is doing its job (and when it needs tuning).

---

## 3. Mapping to standards and risks

| Concern | Reference |
|---|---|
| Resource-exhaustion / model-DoS as a security concern — unbounded agent concurrency is an attack surface, not only a cost surface | OWASP Machine Learning Security Top 10 (resource-exhaustion class). |
| Adversary techniques that abuse agent loops to drive cost or exhaustion | MITRE ATLAS (tactics around resource development and impact) — admission control is a mitigating control at the ingress boundary. |
| Managing AI system resource allocation and operational boundaries | NIST AI RMF — MANAGE function (allocation and prioritization of risk resources). |

Admission control is not only a cost mechanism; it is a safety control. Treat shed, degrade, and queue as policy decisions the platform owner signs off on.

---

## 4. Validation steps

### 4.1 Required scenarios

| # | Scenario | Pass condition |
|---|---|---|
| S1 | Steady traffic under limits | All admitted; no queueing; `ledger.delta` has mean ≈ 0 over a full day |
| S2 | One tenant bursts past its per-minute token bucket | Burst traffic queues, then sheds or degrades per tenant policy; other tenants unaffected |
| S3 | One tenant hits daily spend ceiling | Further runs `Deny(code="tenant_quota")`; exercise 03 orchestrator records terminal step and resumes at reset |
| S4 | Platform-wide model provider rate limit tripped | All tenants observe `platform_safety` denies; weighted fairness prevents full starvation of low-share tenants |
| S5 | Starvation check | A low-priority run older than `promote_after` is promoted; queue-wait histogram tail is bounded |
| S6 | Thundering herd (N parallel admissions in <1 ms) | Reservations prevent over-admission; actual spend ≤ configured ceiling + settlement tolerance |
| S7 | Estimator drift | After injecting a 3× output-token surprise for a model, the estimator's p50 adapts within configured window; `ledger.delta` returns toward zero |
| S8 | Degradation path | Tenant opted into degradation; admission swaps model; step log records swap; downstream behavior still terminates |
| S9 | Admission at run-time (step-level) | A mid-run step is denied due to tenant quota; run terminates cleanly per §2.7 |

### 4.2 Static checks

- Every call site that bills a resource must go through the controller — reviewers grep for direct provider SDK imports outside `platform/` to catch bypasses.
- Every `Deny` has a non-empty `code`.
- Every priority class has a documented SLO (`queue_wait_p99`) and a documented shed policy.

### 4.3 Reference test harness (pseudocode)

```python
def test_admission(scenario):
    sim = AdmissionSimulator(policy=scenario.policy)
    for e in scenario.events:                      # events: admit requests + call completions
        sim.feed(e)
    sim.advance_to(scenario.horizon)

    assert sim.admitted() == scenario.expected_admits
    assert sim.shed()     <= scenario.expected_shed_ceiling
    assert sim.p99_queue_wait() <= scenario.slo_queue_wait
    assert abs(sim.ledger_delta_usd() / sim.total_usd()) < scenario.settlement_tolerance
```

---

## 5. Rubric (grading)

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Resource model | Single RPS knob | Two axes (concurrency + tokens) | Four axes (concurrency, tokens, spend, tool RPS) composed into one decision |
| Cost estimator | Fixed per-call | Static p50 | p50 + p99 band, task-hint aware, learns from actuals |
| Admission decision | Admit/deny only | Admit/queue/deny | Admit/queue/degrade/deny with typed reasons |
| Tenant isolation | None | Per-tenant counter | Weighted fair-share + per-tenant ceilings + shared platform ceiling |
| Backpressure | Returns 429 | Bounded queue | Priority queue with age-based promotion and documented shed policy |
| Reservations vs post-hoc | Deducts after call | Reserves on admit, no settle | Reserves + settles with actuals; drift metric exposed |
| Step-level enforcement | Run-level only | Step-level denies exist | Step-level + integrated with exercise-03 resume semantics (terminal/queue step types) |
| Observability | None | Admit counter | Full metric set from §2.8 + dashboards |
| Standards mapping | None | Generic | OWASP ML / ATLAS / NIST clauses tied to specific admission behaviors |

Pass = 12/18 with no zero on resource model, admission decision, reservations, or step-level enforcement.

---

## 6. Common mistakes

- **One scalar controller ("just 50 RPS").** Agents are not uniform: one run might be a 5-token health check, another might be a 500k-token research task. A single RPS limit either starves small work or lets one tenant bankrupt the platform.
- **Deducting cost only after the call returns.** Parallel admissions all see "under limit," all run, and the ledger goes negative. Reserve on admit, settle after.
- **Trusting the agent-supplied cost hint.** Hints are useful priors; they are not authority. Always reconcile against actuals.
- **Per-tenant limits without a global ceiling.** A fleet-wide incident (e.g., provider outage, retry storm from exercise 03) requires a kill switch above tenant quotas.
- **Queueing without promotion or weighted fairness.** The first real incident makes everyone experience worst-case latency simultaneously.
- **Treating degradation as always safe.** Degradation that changes the tool set or data contract is a correctness change, not a cost change. Only degrade on cost-equivalent axes (model tier within same family, output-token caps, fan-out), and only with tenant opt-in.
- **No step-level admission.** A run admitted once that then explodes in cost mid-run is how runaway bills happen. Check every step.
- **Burying `Deny` reasons behind generic 429s.** SREs cannot triage without typed reasons.
- **Ignoring the security framing.** Unbounded admission is an abuse vector (prompt-driven infinite tool loops, adversary-induced retry storms). Treat admission limits as a safety control as well as a cost control — admission control sits at the same risk layer as the runtime-side mitigations discussed in NIST AI RMF's MANAGE function and the resource-exhaustion class in OWASP ML Top 10.

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
