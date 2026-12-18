# Exercise 02 — Per-Tenant Quota and Burst Budget (Solution)

> Module: `mod-406-model-gateway-and-routing`
> Type: design exercise (worked example + decision rationale + rubric)

---

## 1. Solution overview

The gateway serves many tenants against a shared pool of upstream model capacity. Without a per-tenant quota layer, one tenant's background batch job can drain the pool and brown out every interactive user; a single buggy agent in a tool loop can emit thousands of requests before anyone notices. The deliverable is a **quota and burst budget design** that guarantees:

1. **Isolation.** A tenant cannot consume more than its declared capacity on average, even when upstream capacity is temporarily plentiful.
2. **Burst.** A tenant can briefly exceed its steady-state rate for interactive spikes, bounded by a declared burst size.
3. **Fairness under pressure.** When the shared pool is saturated, tenants are affected in proportion to their reservations and priorities, not in the order their requests happened to arrive.
4. **Backpressure, not failure.** The gateway degrades requests with structured 429s and `Retry-After`, surfaces quota state to clients, and never fails silently.
5. **Attribution.** Every admission or rejection is attributed to a tenant, project, and agent run — the same identifiers that feed cost attribution (exercise 04).

The design is a two-layer limiter: an **admission layer** at request ingress (short interval, per-tenant GCRA token buckets) and an **accounting layer** that reconciles **actual token usage** (reported by the router after the upstream response) against daily and monthly budgets. This split matters because an LLM gateway cannot reliably predict token cost at admission time; counting requests is a poor proxy for cost (see exercise 04).

---

## 2. Worked implementation

### 2.1 What is rate-limited, and why multiple dimensions

A single "requests per second" limit is not enough. Four dimensions are limited independently; a request must pass **all** of them.

| Dimension | Why it is needed |
|---|---|
| Requests per second (RPS) | Protects the gateway's own control plane and per-tenant queue depth. |
| Input + output tokens per minute (TPM) | The real upstream currency; a tenant with low RPS but 100k-token prompts can exhaust capacity. |
| Concurrency (in-flight requests) | A tool loop that fans out tool calls can issue many concurrent requests; concurrency isolates long-running calls. |
| Daily / monthly spend budget | Business-level cap. Prevents an incident from becoming a six-figure invoice overnight. |

Different tenants get different limits on different dimensions. A batch-ETL tenant may have high TPM, low RPS, high concurrency. An interactive-chat tenant may have high RPS, moderate TPM, low concurrency.

### 2.2 Algorithm — GCRA for admission, token accounting for budgets

#### Admission (per tenant, per dimension)

Each dimension uses a **Generic Cell Rate Algorithm (GCRA)** limiter, which is a token bucket with the state collapsed into two scalars per key:

- `tat` — "theoretical arrival time" of the next conforming request.
- `emission_interval = 1 / rate`.
- `burst = burst_size × emission_interval`.

On a request with weight `w` (e.g., `w = 1` for RPS, `w = estimated_tokens` for TPM):

```
now = clock()
tat_new = max(tat, now) + w * emission_interval
if tat_new - now <= burst:
    tat = tat_new                       # admit
    return ADMIT
else:
    retry_after = (tat_new - now) - burst
    return REJECT(retry_after)
```

GCRA is chosen over a counting window because it is O(1) state per key, admits bursts up to exactly the declared size, and gives a precise `Retry-After` that a well-behaved client can respect.

For RPS: `w = 1`.
For TPM: `w = prompt_tokens + max_output_tokens` (a conservative pre-admission estimate; corrected later — see §2.4).
For concurrency: a counting semaphore `in_flight[tenant]` with a declared `max_concurrent`.

#### Budgets (daily and monthly)

Budgets are **post-hoc**, settled from actual usage reported by the router's `RouteDecision` events (exercise 01) and the billing events (exercise 04):

- `spent_today[tenant]`, `spent_month[tenant]`.
- `budget_daily[tenant]`, `budget_monthly[tenant]`.
- Admission is **gated** by a cheap pre-check: `estimated_cost(request) + spent_today ≤ budget_daily + safety_slack`.
- When `spent_today > 0.9 × budget_daily`, the gateway enters **soft budget mode** for that tenant: non-interactive priorities are rejected; interactive requests get a reduced TPM cap.
- When `spent_today ≥ budget_daily`, only `break-glass` priority is admitted (requires an explicit override header signed by the policy plane).

### 2.3 Priority classes (fairness under pressure)

A tenant's traffic is partitioned into priority classes. Each tenant declares, per class, a reservation and a weight:

| Class | Example traffic | Admission behavior under pressure |
|---|---|---|
| `interactive` | Chat turns a human is waiting on | Highest priority; last to be shed |
| `tool-call` | Model turns inside a tool loop started by `interactive` | Inherits the parent's class via `run_id` (see §2.5) |
| `background` | Scheduled agent runs, nightly evals | First to be shed; may be queued |
| `batch` | Offline bulk inference | Only served from headroom; preemptible |
| `break-glass` | Incident response | Bypasses tenant caps but is logged and billed at a punitive rate |

Within a class, scheduling is **weighted fair queuing (WFQ)**: when the global pool is saturated and multiple tenants have queued requests, the limiter dequeues in proportion to their declared weights. WFQ is chosen over strict priority because strict priority allows a high-priority tenant to fully starve others.

### 2.4 The "estimate vs settle" problem

Tokens are the real currency, but you cannot know the output token count at admission time. Three mitigations:

1. **Admission estimate.** Use `prompt_tokens + max_output_tokens` (clamped by model limits). This over-counts — which is the safe direction for a limiter.
2. **Post-call reconciliation.** When the upstream response is settled, the router emits an `actual_tokens` figure. The TPM limiter's `tat` is **not** rewritten backward (that would allow race exploitation), but `spent_today` is updated with the real number.
3. **Correction loop.** If `actual_tokens` consistently exceeds the admission estimate for a tenant, the gateway inflates its estimate factor for that tenant until the drift closes. If it consistently under-runs, the factor relaxes. The correction is bounded (never below 1.0× prompt tokens, never above a hard ceiling).

### 2.5 Interaction with tool loops (why run-scoped admission matters)

If each turn of a tool loop is admitted independently at a per-request RPS limit, a loop that has already won admission on turn 1 can starve itself out on turn 3 and lose the entire run's work. Three rules prevent that:

- **Run-scoped reservation.** When turn 1 of a `run_id` is admitted at `interactive` priority, the gateway reserves a small **continuation budget** (e.g., 10 extra admissions over the next N seconds) tagged to that `run_id`. Later turns of the loop consume the continuation budget before they hit the tenant's global limit. This is bounded so a stuck loop cannot abuse it.
- **Priority inheritance.** Turns 2..N of a loop inherit the class of turn 1. A tool-call turn spawned from an interactive loop is `interactive`, not `background`.
- **Rejection timing.** If a loop must be rejected mid-run, the rejection is returned on a turn boundary, not mid-stream, and the `Retry-After` is large enough that the runtime (mod-402) will re-enter as a new run rather than retry-in-place.

### 2.6 Backpressure — what the client sees

Every rejection returns:

- HTTP `429 Too Many Requests`.
- `Retry-After: <seconds>` — honest, derived from the GCRA state or the budget wall.
- A structured body:

```json
{
  "error": "quota_exceeded",
  "dimension": "tpm | rps | concurrency | daily_budget | monthly_budget",
  "tenant_id": "tenant_acme",
  "project_id": "proj_support_bot",
  "retry_after_ms": 1250,
  "current_usage": { "tpm": 118420, "limit": 120000 },
  "class": "interactive",
  "advice": "wait_and_retry | downgrade_class | request_quota_increase"
}
```

The gateway also exposes per-tenant quota **headers on every response** (admitted or not):

```
X-Quota-RPS-Remaining: 3
X-Quota-TPM-Remaining: 1580
X-Quota-Concurrency-Remaining: 2
X-Quota-Budget-Day-Remaining-Cents: 4421
X-Quota-Reset-RPS: 2026-12-17T18:42:11Z
```

These let a well-behaved client throttle itself and a human operator reason about why a tenant was slow.

### 2.7 Quota declaration (what a tenant configures)

Quota is declared by a `TenantQuota` record, versioned and approved by the platform:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://platform.example/quota/tenant-quota.v1.json",
  "title": "TenantQuota",
  "type": "object",
  "required": ["tenant_id", "version", "limits", "budgets", "classes"],
  "properties": {
    "tenant_id":   { "type": "string" },
    "version":     { "type": "string", "pattern": "^\\d+\\.\\d+\\.\\d+$" },
    "effective_from": { "type": "string", "format": "date-time" },
    "limits": {
      "type": "object",
      "required": ["rps", "tpm", "concurrency"],
      "properties": {
        "rps": {
          "type": "object",
          "required": ["rate", "burst"],
          "properties": {
            "rate":  { "type": "number", "minimum": 0.01 },
            "burst": { "type": "integer", "minimum": 1 }
          }
        },
        "tpm": {
          "type": "object",
          "required": ["rate", "burst"],
          "properties": {
            "rate":  { "type": "integer", "minimum": 1000 },
            "burst": { "type": "integer", "minimum": 1000 }
          }
        },
        "concurrency": {
          "type": "object",
          "required": ["max"],
          "properties": {
            "max":  { "type": "integer", "minimum": 1 }
          }
        }
      }
    },
    "budgets": {
      "type": "object",
      "properties": {
        "daily_cents":   { "type": "integer", "minimum": 0 },
        "monthly_cents": { "type": "integer", "minimum": 0 },
        "hard_stop":     { "type": "boolean" }
      }
    },
    "classes": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["name", "weight"],
        "properties": {
          "name":   { "enum": ["interactive", "tool-call", "background", "batch", "break-glass"] },
          "weight": { "type": "integer", "minimum": 1 },
          "reserved_fraction": { "type": "number", "minimum": 0, "maximum": 1 }
        }
      }
    },
    "per_project_overrides": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["project_id"],
        "properties": {
          "project_id": { "type": "string" },
          "limits":     { "type": "object" },
          "budgets":    { "type": "object" }
        }
      }
    },
    "notes": { "type": "string", "maxLength": 1000 }
  }
}
```

### 2.8 Storage and consistency

- GCRA state is kept in a shared low-latency store (e.g., Redis-like) keyed by `(tenant_id, project_id, class, dimension)`. Access uses an atomic server-side script (CAS-free is required because the GCRA update is read-then-write).
- Concurrency semaphores are kept in the same store, acquired at admission and released (with a TTL as a dead-man's switch) on response.
- Budget spend is a separate counter updated by the billing emitter (exercise 04). The admission check reads the counter at request time; a stale read is acceptable because the budget wall is a soft gate until `hard_stop` is reached, at which point the write path (billing) and read path (admission) are reconciled with a short grace.
- Quota config changes are applied **at the next request**; existing in-flight requests are not retroactively rejected.

### 2.9 Observability

Required metrics per tenant and per dimension:

- `gateway_admissions_total{tenant, class, dimension, outcome}`
- `gateway_tpm_used`, `gateway_tpm_limit`
- `gateway_concurrency_in_flight`, `gateway_concurrency_max`
- `gateway_budget_spent_cents`, `gateway_budget_limit_cents`
- `gateway_rejection_retry_after_ms` (histogram)
- `gateway_wfq_queue_wait_ms` (histogram)
- `gateway_estimate_vs_actual_tpm_ratio` (histogram; feeds the correction loop in §2.4)

Dashboards must include: tenants at >80% of any dimension; top rejecting dimensions in the last hour; estimate drift per tenant.

### 2.10 Reference admission pseudocode

```python
def admit(request):
    tenant   = request.tenant_id
    project  = request.project_id
    cls      = classify_priority(request)        # includes run-scope inheritance
    weight   = estimate_token_weight(request, tenant)

    # 1. budget wall (cheap pre-check)
    daily_left = budget.daily_remaining_cents(tenant, project)
    if budget.hard_stop(tenant) and daily_left <= 0 and cls != "break-glass":
        return reject("daily_budget", retry_after=seconds_until_midnight_utc())

    # 2. concurrency
    if not concurrency.try_acquire(tenant, project, cls):
        return reject("concurrency", retry_after=concurrency.hint_ms(tenant))

    # 3. RPS (GCRA)
    rps_decision = gcra.admit(tenant, project, cls, "rps", w=1)
    if not rps_decision.admitted:
        concurrency.release(tenant, project, cls)
        return reject("rps", retry_after=rps_decision.retry_after)

    # 4. TPM (GCRA)
    tpm_decision = gcra.admit(tenant, project, cls, "tpm", w=weight)
    if not tpm_decision.admitted:
        concurrency.release(tenant, project, cls)
        return reject("tpm", retry_after=tpm_decision.retry_after)

    emit_admission(tenant, project, cls, weight)
    return admit_ok(on_complete=lambda actual_tokens: (
        concurrency.release(tenant, project, cls),
        budget.record(tenant, project, actual_tokens, cost_of(actual_tokens)),
        estimate_model.observe(tenant, weight, actual_tokens),
    ))
```

Important ordering: the budget wall is cheapest and most catastrophic to miss; check it first. The concurrency semaphore is acquired early and must be released on every rejection path (hence the explicit release calls).

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Limiter algorithm | GCRA | Fixed window / sliding window | O(1) state, exact burst control, precise `Retry-After`. Fixed windows allow 2× burst at window edges. |
| Rate dimensions | RPS + TPM + concurrency + budget | RPS only | RPS is uncorrelated with cost; a single big prompt dwarfs 1000 small ones. All four are independently abusable. |
| Admission weight | Pre-call estimate, post-call reconciliation of budget | Actual tokens at admission (impossible) | You cannot know output tokens until you have them; estimate safely high and reconcile. |
| Fairness | Weighted fair queuing | Strict priority | Strict priority allows starvation; WFQ preserves isolation while respecting intent. |
| Classes | 5 named classes with inheritance | Single priority | Interactive, batch, and break-glass have fundamentally different scheduling requirements. |
| Run-scoped continuation budget | Yes, bounded | None | Without it, a tool loop can be rejected mid-run on turn 3 even though it was admitted on turn 1; that's rude and wastes work. |
| Rejection signal | 429 + typed body + headers + honest `Retry-After` | Opaque 503 | Clients need enough signal to self-throttle and operators need enough signal to debug. |
| Budget enforcement | Soft mode at 90%, hard at 100% (configurable) | Hard stop only | A hard cliff ruins interactive users; soft mode gives time to request increase or shed batch. |
| Per-project overrides | Supported | Tenant-wide only | Projects within a tenant have very different quota profiles (e.g., prod chatbot vs dev scratchpad). |
| Config change semantics | Apply at next request, no retroactive reject | Instant preempt | Preempting in-flight work loses state and surprises users. |

---

## 4. Validation steps

A design passes review when:

1. **Four dimensions enforced.** RPS, TPM, concurrency, and budget are independently checked; a worked example shows a request admitted on three dimensions and rejected on the fourth.
2. **GCRA (or equivalent token bucket) state is defined** per `(tenant, project, class, dimension)` and the admission pseudocode is deterministic.
3. **Estimate-vs-actual story exists.** The design names the admission weight, the settlement path, and a drift-correction loop.
4. **Priority classes and WFQ are declared.** A worked example shows two tenants under contention being served in proportion to their weights, not FIFO.
5. **Run-scoped continuation is present.** A tool loop started at `interactive` is not blocked mid-run by a global cap when it has continuation budget.
6. **Rejection UX is complete.** 429 with `Retry-After` and a typed body; quota headers on every response (admit or reject).
7. **Budget state is linked to billing.** The design names that the budget counter is updated by exercise-04 events, and that admission reads a (possibly stale) counter with a reconciliation path.
8. **Config change semantics are stated.** No retroactive preemption; new limits apply at next request.
9. **Standards mapping is present.** NIST AI RMF (GOVERN / MANAGE / MEASURE) functions are tied to specific policy fields (e.g., budget caps as risk-management controls, class weights as fairness controls). MITRE ATLAS is referenced for abuse scenarios the quota prevents (e.g., tactics that abuse amplified cost or availability).

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Dimensions enforced | RPS only | RPS + TPM | RPS + TPM + concurrency + budget, all independent |
| Limiter algorithm | Fixed window | Token bucket, informal | GCRA with declared `rate`, `burst`, precise `Retry-After` |
| Estimate / settle | Request-count only | Pre-call estimate, no reconciliation | Pre-call estimate + post-call settle + bounded drift correction |
| Fairness | FIFO | Priority classes, strict | Classes + WFQ with declared weights |
| Tool-loop interaction | Not addressed | Mentioned | Run-scoped continuation + priority inheritance + turn-boundary rejection |
| Backpressure UX | Opaque 429 | 429 + Retry-After | 429 + Retry-After + typed body + quota headers on every response |
| Storage / consistency | Not defined | Shared store named | Shared store + atomic update + concurrency release-on-reject + budget reconciliation |
| Config semantics | Not stated | Hot reload | Apply at next request, in-flight untouched, versioned record |
| Standards mapping | None | Generic mention | NIST RMF function + ATLAS tactic tied to specific policy fields |

Pass = 12/18 with no zero on dimensions enforced, limiter algorithm, or backpressure UX.

---

## 6. Common mistakes

- **RPS-only limiting.** A 50-RPS cap looks reasonable until one tenant sends 200k-token prompts and drains TPM.
- **Admission weight = 1 for TPM.** Counting requests for a token limit is a cost footgun. Estimate with prompt + max_output; reconcile after.
- **Fixed-window counters.** Admit a double-burst at the window edge; GCRA avoids this.
- **Strict priority.** Interactive starves batch forever; batch jobs with hard deadlines fail silently.
- **Mid-stream rejection.** Rejecting a loop on turn 3 after admitting turns 1–2 corrupts the agent state and wastes everything. Reject on turn boundaries; prefer upfront reservations for predictable loops.
- **Silent 503s instead of 429.** Clients cannot distinguish "the gateway is down" from "I am over my quota" and will not self-throttle.
- **Preempting in-flight on config change.** Silent and surprising; users see request IDs that were accepted suddenly 429 before the stream completes.
- **No budget signal until hard stop.** The user discovers at midnight that their chatbot has been off since 11pm. Soft mode at 90% + visible counters at 50% is the minimum useful signal.
- **Attributing by API key only.** Two projects on one key become indistinguishable. Attribute to (tenant, project) at the minimum; exercise 04 requires it.
- **Forgetting to release concurrency on error.** Slow but steady leak until the tenant is permanently "full."

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
