# Exercise 03 — Circuit Breaker and Bulkhead Design (Solution)

> Module: `mod-409-agent-to-agent-routing-and-service-mesh`
> Type: design exercise (worked example + decision rationale + rubric)

---

## 1. Solution overview

Agent-to-agent calls look like HTTP calls but behave worse. One A2A call may hold a connection for seconds while an LLM thinks, may stream artifacts for minutes, may itself fan out to more A2A calls, and may burn significant model spend per attempt. When the callee degrades, naive retries stack on top of each other, caller queues fill with stalled tasks, and a single sick agent takes down the fleet it is embedded in. The classic resilience primitives — **circuit breakers** and **bulkheads**, as defined in Michael Nygard's *Release It!* and adopted widely across service meshes — are the correct starting point, but they have to be adapted for A2A's streaming lifecycle, its per-task cost profile, and its tool-loop context (see also [[mod-406-model-gateway-and-routing/exercise-01-routing-and-fallback-policy-for-tool-loops]]).

The deliverable is a **resilience design** with four parts:

1. **Error classification** — the taxonomy used by the breaker's trip logic and the policy applied to each class (open, don't open, retry, no retry, escalate).
2. **Circuit breaker** — keyed scope, thresholds, states (closed, open, half-open), trip and recovery logic, and the behavior clients see when the breaker is open.
3. **Bulkheads** — isolation pools for concurrency, in-flight tokens, and cost, keyed so one caller or callee cannot exhaust another's capacity.
4. **Composition with A2A specifics** — streaming (SSE), push webhooks, long-running tasks, tool loops, and the AgentCard's `capabilities` surface.

The design keeps three principles in sight:

- **Fail fast, not silent.** When a dependency is sick, the correct behavior is to stop sending it work and tell the caller immediately, not to time out eventually.
- **Isolate by what can go wrong together.** Bulkhead boundaries follow failure correlation; two callers that share a model binding share a bulkhead because they will fail together.
- **The breaker is a load-shedding device, not a correctness device.** It drops requests to protect the system. Correctness (did the call reach the right agent with the right identity?) belongs to exercises 01 and 02.

---

## 2. Implementation — worked example of resilience design

### 2.1 Error classification (shared with routing policy)

The breaker's trip logic depends on which errors count as failure. Reusing the taxonomy from [[mod-406-model-gateway-and-routing/exercise-01-routing-and-fallback-policy-for-tool-loops]] keeps router and mesh behavior coherent.

| Class | Examples (A2A surface) | Counts toward trip? | Retry policy | Open-circuit response |
|---|---|---|---|---|
| Transient network | TCP reset, TLS handshake fail, read timeout before stream | yes | jittered backoff, bounded | immediate `UnsupportedOperationError` / `503` back to caller |
| Provider 5xx | 500/502/503/504 from the callee | yes | bounded retry, then fallback | fail-fast with reason |
| Rate-limit (429) | callee throttling or quota pressure | **no** — treated as backpressure, not fault | respect `Retry-After` | bulkhead tightens (see §2.3); breaker does not trip |
| Mid-stream disconnect | SSE close after frames started | partial — counts if no `final:true` emitted | **no blind retry** (artifacts may have shipped) | caller gets partial-result event + reason |
| Timeout at the task deadline | A2A client deadline hit | yes | depends on idempotency declaration | fail-fast; `tasks/cancel` sent to callee |
| Content policy refusal | 4xx from safety layer | no | no retry | surface to caller; audit to safety plane (mod-411) |
| Authn / authz failure | 401 / 403 | no | no retry | page oncall; break-glass; **never** auto-fallback to a different identity |
| Invalid A2A shape | bad `TaskState`, non-enum values, undeclared method | yes (counts as "server bug" class) | no retry | fail-fast; also trips the conformance log (exercise 01) |
| Task `rejected` / `failed` with semantic reason | callee returned a terminal error state | no | caller-dependent | passthrough; not a transport fault |

Three classes are treated specially:

- **Rate-limit (429) is backpressure, not fault.** Opening a breaker on 429s amplifies the problem (callers pile on when it closes). The bulkhead absorbs the signal instead.
- **Content policy and authn failures are not transport faults.** They are correct answers from the callee's point of view and should never cause a trip.
- **Invalid A2A shape is a fault.** The callee is advertising A2A but not speaking it; treating it as an outage until it is fixed is the correct protection.

### 2.2 Circuit breaker — keying, state machine, and behavior

**Keying.** The breaker is keyed by the tuple:

```
breaker_key = (caller_workload, callee_agent, method, model_binding?, context_shard?)
```

- `caller_workload` prevents one caller's bad behavior from opening the breaker for another.
- `callee_agent` is the A2A target.
- `method` separates `message/send` from `message/stream` from `tasks/*`; a server that is unhealthy for streaming can still answer `tasks/get` fine.
- `model_binding` is included when the callee's health correlates with the backing model (a `docs-qa` callee swapping from a sick provider should get a fresh breaker).
- `context_shard` is included when the callee is multi-tenant and tenants have independent failure modes.

Keying too broadly (just `callee_agent`) hides per-caller abuse; keying too narrowly (per `taskId`) makes the breaker statistically useless. The tuple above is a defensible default; the owner of each callee may declare a stricter key on its AgentCard metadata.

**State machine (Nygard-style, adapted for streaming).**

```
                 window: last 20s, min_samples: 20, error_rate_threshold: 0.5
     ┌─────────────────────────────────────────────────────────────────────┐
     │                                                                     │
     ▼                                                                     │
┌────────┐   error_rate ≥ 0.5 OR hard-trip signal    ┌──────────┐          │
│ CLOSED │─────────────────────────────────────────▶│   OPEN    │          │
└────────┘                                           └────┬──────┘          │
     ▲                                                    │ after cool-down │
     │                                                    │ (jittered)      │
     │      half-open probes all succeed                  ▼                 │
     │                                           ┌───────────────┐          │
     └───────────────────────────────────────────│  HALF-OPEN    │──────────┘
                                                 │ allow 3 probes │  any probe fails
                                                 └───────────────┘
```

- **CLOSED** — calls pass through. The breaker records outcomes in a rolling window (20-second default, min 20 samples before any trip decision).
- **OPEN** — calls fail-fast with a structured error (see §2.5). No request reaches the callee. Cool-down is jittered (randomized within a bounded range) to prevent fleet-wide synchronized retries.
- **HALF-OPEN** — after cool-down, a small number of probes (3 is a defensible default) are allowed through. If all succeed the breaker closes; a single failure returns it to OPEN with the cool-down doubled, bounded at a cap.

**Hard-trip signals** jump straight to OPEN without waiting for the rolling window:

- Repeated invalid A2A shape in a short window (10 consecutive responses).
- Repeated TLS handshake failures (certificate rotation gone wrong).
- Any 5xx from a callee that advertises `capabilities.streaming: true` on a `message/stream` call where SSE headers never arrive.

**Streaming rule.** A `message/stream` call that has emitted any artifact frame is not counted as a failure even if the stream ends abnormally — partial progress is still progress. It records a `partial` outcome used for observability but not for trip math. A stream that never emits `final: true` on a terminal `TaskState`, however, counts as a failure (the server is not speaking A2A correctly; see exercise 01 §S5).

**Long-running task rule.** When a task's lifetime exceeds the breaker window, the breaker's view of health is dominated by tasks that have not yet terminated. The implementation records breaker outcomes on *per-hop* observable events (initial response accepted, stream establishment succeeded, `final:true` emitted) rather than on task completion. This prevents a long but healthy task from suppressing the breaker.

**Call budget check.** Because A2A calls can be expensive, the breaker also tracks an **in-flight cost ceiling** (see §2.3 "cost bulkhead"). When the ceiling is reached the breaker reports `cost-throttled`, not an outage. Callers see a distinct reason and may choose to retry later or re-plan.

### 2.3 Bulkheads — isolation by correlated failure

A bulkhead is a capacity pool with a hard cap; exceeding the cap rejects the request immediately. The platform runs three bulkhead layers, each keyed to a different correlation.

**Concurrency bulkhead (per callee per caller).**

```yaml
# bulkhead: concurrent A2A calls
key: (caller_workload, callee_agent)
max_in_flight: 32                      # hard cap on concurrent requests
queue_depth: 0                         # no queueing; fail-fast on overflow
on_overflow:
  response: "bulkhead_full"
  retry_hint: respect caller deadline  # callee has no view into caller deadline
```

Zero queue depth is deliberate. Queueing concurrent agent calls stalls callers that could have gone elsewhere; failing fast surfaces the decision to the caller's routing logic.

**Token bulkhead (per callee per model binding).**

```yaml
# bulkhead: prompt + completion tokens in flight
key: (callee_agent, model_binding)
max_tokens_in_flight: 200_000          # ceiling across concurrent calls
rejection_reason: "token_bulkhead_full"
```

Model-token in-flight is the single resource most likely to correlate with provider-side rate limits. The token bulkhead protects the mesh from issuing requests the provider will 429 on; failing early is cheaper than being rate-limited mid-stream.

**Cost bulkhead (per tenant per hour).**

```yaml
# bulkhead: dollars spent on A2A calls
key: (tenant, hour_bucket)
dollar_ceiling_per_hour: 500
on_overflow:
  response: "cost_bulkhead"
  escalate_to: cost-governance@example.internal
```

Cost bulkheads are the only bulkhead the policy plane can consult synchronously ([[mod-405-tool-and-permission-policy-plane]]). Attempting an A2A call against a tenant whose cost bulkhead is tripped returns a `cost_bulkhead` response before the call is placed.

**Bulkheads and the breaker are orthogonal.** A breaker protects against a *sick callee*; a bulkhead protects against a *greedy or expensive caller*. A tripped bulkhead does not open the breaker; an open breaker does not consume bulkhead capacity. Both appear in the structured error returned to the caller (§2.5).

### 2.4 Hedging, retries, and interaction with tool loops

| Interaction | Rule |
|---|---|
| Retries while CLOSED | Allowed per the routing policy (mod-406 ex-01) — bounded, jittered, only on retriable classes (§2.1). |
| Retries while OPEN | **Forbidden.** The breaker exists to stop retries. A retry loop that bypasses the breaker is the most common cause of outages the breaker should have prevented. |
| Hedged requests (speculative duplicates) | Allowed only against a different `model_binding` for the same `callee_agent`, and only inside a single turn — never spanning turns of a tool loop (loop pin, mod-406 ex-01 §2.1). |
| Half-open probes | Count against the concurrency bulkhead. A callee that is probed while its caller's bulkhead is full gets fewer probes; this is intentional — the caller has no capacity to use the recovery anyway. |
| Push-notification retries (exercise 01 §S6) | Governed by a separate webhook-retry policy, not the breaker. Webhook target health is decoupled from upstream A2A health. |
| Stream reconnection (`tasks/resubscribe`) | Half-open probes do not use resubscribe; a resubscribe reaching the breaker in OPEN state fails fast with an unambiguous reason so the client surfaces it. |

### 2.5 What the caller sees

A fail-fast response carries a structured reason so the caller (and the observability plane) can tell *why* the mesh refused to forward.

```json
{
  "jsonrpc": "2.0",
  "id": "c1f8…",
  "error": {
    "code": -32032,
    "message": "mesh_fail_fast",
    "data": {
      "cause": "circuit_open",           // circuit_open | bulkhead_full | token_bulkhead_full | cost_bulkhead | shape_invalid_probe
      "scope": "caller->docs-qa:message/stream",
      "rolling_window": "20s",
      "observed_error_rate": 0.62,
      "retry_after_ms": 4200,
      "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736"
    }
  }
}
```

Fields that matter:

- `cause` is machine-readable; callers decide whether to drop, re-plan, or wait.
- `retry_after_ms` is the breaker's cool-down remainder with jitter smeared across callers — not a wall-clock deadline.
- `trace_id` ties the fail-fast to the identity and observability chains (exercises 01, 02, and [[mod-408-observability-and-opentelemetry-for-agents]]).

Error code `-32032` is a platform-reserved code inside the JSON-RPC 2.0 server-reserved range `[-32099, -32000]`. It does not collide with A2A's reserved codes (exercise 01 §S7). Alternative transports (gRPC, REST) carry the same structure under their native error shapes.

### 2.6 Observability contract

Every breaker and bulkhead decision emits a structured span in the observability plane with these attributes:

| Attribute | Example | Purpose |
|---|---|---|
| `mesh.decision` | `fail_fast` / `pass` / `half_open_probe` | Core outcome |
| `mesh.cause` | `circuit_open` | Null when `decision=pass` |
| `mesh.breaker_key` | `caller->docs-qa:message/stream:model-A` | Debuggable scope |
| `mesh.breaker_state` | `OPEN` / `HALF_OPEN` / `CLOSED` | Current state at decision time |
| `mesh.observed_error_rate` | `0.62` | Snapshot of window at decision |
| `mesh.rolling_window_s` | `20` | Fixed per config |
| `mesh.inflight_calls` | `17` | Concurrency bulkhead usage |
| `mesh.inflight_tokens` | `142000` | Token bulkhead usage |
| `mesh.cost_hour_bucket_pct` | `0.74` | Cost bulkhead usage |
| `mesh.cool_down_ms_remaining` | `4200` | Only set in OPEN / HALF_OPEN |
| `trace_id` | `4bf92f…` | Cross-plane join key |

An operator should be able to answer, for any failed call: *was it the callee, the caller, the model, the tenant, or the cost?* — in one query against this schema.

### 2.7 Configuration surface

```yaml
# mesh-resilience.yaml
breaker_defaults:
  rolling_window_seconds: 20
  minimum_samples: 20
  error_rate_threshold: 0.50
  cool_down_seconds: 5
  cool_down_cap_seconds: 60
  half_open_probes: 3
  key_fields: [caller_workload, callee_agent, method, model_binding, context_shard]
  hard_trip:
    consecutive_shape_invalid: 10
    consecutive_tls_errors: 5
    stream_never_started_5xx_in_row: 3

bulkheads:
  concurrency:
    key: [caller_workload, callee_agent]
    max_in_flight: 32
    queue_depth: 0
  tokens:
    key: [callee_agent, model_binding]
    max_tokens_in_flight: 200000
  cost:
    key: [tenant, hour_bucket]
    dollar_ceiling_per_hour: 500

retry:
  retriable_classes: [transient_network, provider_5xx, invalid_a2a_shape]
  max_attempts_per_turn: 3
  jitter_ms_range: [50, 400]

streaming:
  partial_progress_counts_as_failure: false
  terminal_final_flag_required: true
  resubscribe_during_open: fail_fast

webhook:
  delivery_breaker: separate      # not tied to upstream breakers
  verified_before_delivery: true
```

Every field above is a dial. The defaults are defensible starting points; the owner of a particular callee may pin different values in its AgentCard metadata and the mesh applies the stricter of the two.

### 2.8 Degenerate cases

- **Flapping breaker (open/close/open rapid cycle).** The cool-down doubles on each probe failure, capped at `cool_down_cap_seconds`. The cap prevents permanent OPEN during a slow recovery; the doubling prevents thrash.
- **Breaker opens during a tool loop.** The loop pin (mod-406 ex-01) does not override the breaker. The gateway returns `circuit_open` to the agent; the agent either re-plans or asks the user. Silently continuing to a different callee is forbidden — loop pins exist precisely to prevent that.
- **Downstream maintenance window.** Callees publish maintenance windows in their AgentCard metadata (optional extension). During the window, the breaker treats failures as expected and does not count them toward the window stats; see §2.9 for the extension shape.
- **Thundering herd on close.** The cool-down jitter is per-caller, not global. When a breaker closes, concurrent callers are not synchronized.
- **Cold start.** Below `minimum_samples` the breaker does not trip on error rate (it may still hard-trip on shape invalidity or TLS). This prevents a lucky pair of early failures from locking out a healthy callee.
- **Multi-mesh deployment.** Two meshes fronting the same callee compute error rates independently; a shared breaker is tempting but introduces a cross-mesh coupling that is harder to reason about than two per-mesh breakers.
- **Degraded breaker telemetry.** If the observability pipeline is itself failing, the breaker continues to function from in-process state. It does not block on telemetry emission; emission is best-effort.

### 2.9 AgentCard metadata extension

Callees may declare stricter resilience hints in AgentCard metadata; the mesh applies the stricter of the caller default and the callee hint.

```yaml
# excerpt of AgentCard metadata
metadata:
  urn:example:extension:mesh-resilience:
    recommended_breaker:
      rolling_window_seconds: 10
      minimum_samples: 50
      error_rate_threshold: 0.30
    recommended_bulkheads:
      concurrency.max_in_flight: 16
      tokens.max_tokens_in_flight: 120000
    maintenance_windows:
      - start: "2026-12-22T02:00:00Z"
        end:   "2026-12-22T04:00:00Z"
        kind:  "capacity-downgrade"
```

The extension is declared on the card per exercise 01 §S9 so a conformance walkthrough can audit it as an extension, not a repurposed field.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Breaker scope key | Tuple `(caller, callee, method, model_binding, context_shard)` | Per-callee only | Hides per-caller abuse; a streaming-only outage opens the breaker for `tasks/get` and loses signal. |
| 429 handling | Backpressure, not fault | Count toward trip | Breaker-driven retries amplify rate-limit storms. Bulkhead absorbs the signal; routing policy retries elsewhere. |
| Half-open probe count | 3 | 1 | One success can be luck; three jittered probes require a small amount of actual health. |
| Cool-down jitter | Per-caller | Global | Prevents fleet-wide synchronized retries at the moment the breaker closes. |
| Partial stream handling | Not counted as failure | Counted | A stream that delivered any artifact made progress; penalizing it pushes callers toward non-streaming and hides partial success. |
| Breaker vs. bulkhead responsibility | Breaker = sick callee; bulkhead = greedy caller | One mechanism | Confusing the two causes flapping or starvation; keeping them separate makes dashboards and oncall intuitions tractable. |
| Zero queue depth on concurrency bulkhead | Fail-fast on overflow | Queue | Queueing stalls callers that could route elsewhere; stalling is worse than failing fast. |
| Token bulkhead scope | Per callee per model binding | Per callee only | Different model bindings have independent provider quotas; collapsing them causes false rejections. |
| Cost bulkhead scope | Per tenant per hour | Per caller per hour | Tenant is the billing boundary; "per caller" leaks cost noise across tenant lines. |
| Retries during OPEN | Forbidden | Allowed with soft caps | Retries during OPEN defeat the breaker's purpose; the single most common root cause of post-breaker outages. |
| Hedging | Different `model_binding`, same turn only | Across turns, same binding | Hedging in a tool loop breaks the loop pin and silently changes grammar across turns. |
| Streaming terminal check | `final:true` required on terminal `TaskState` | Soft | A spec-level requirement from exercise 01; leaking it here would let non-conforming callees evade the breaker. |
| Fail-fast error shape | JSON-RPC `-32032` in server-reserved range | Reuse A2A code | Reusing A2A codes confuses the conformance log; a reserved-range platform code is unambiguous. |
| Breaker telemetry | Best-effort emission | Required for breaker to function | The breaker must work when the observability plane does not. |
| Maintenance windows | Declared on AgentCard extension | Out-of-band toggles | Keeps the knob visible to the mesh; auditable in the conformance walkthrough. |

---

## 4. Validation steps

A resilience design passes review when:

1. **Every breaker key field is justified.** Removing any field would conflate failure modes; keeping extras would make the breaker statistically useless.
2. **The error classification in §2.1 is grounded in observable A2A responses** — not inferred from provider-side state the mesh cannot see.
3. **The state machine is drawn or specified** with thresholds, sample minimums, cool-down formula, and hard-trip triggers.
4. **A soak test demonstrates breaker behavior** on each triggering class: induced 5xx, TLS failure, shape invalidity, mid-stream disconnect. Each either opens the breaker or does not, per the policy.
5. **Bulkheads reject predictably.** Overflowing concurrency, token, and cost pools each returns the declared `cause` with a `retry_after_ms` (where applicable).
6. **Retries never bypass the breaker.** A test that forces a retry during OPEN confirms the retry is refused.
7. **A `message/stream` call that reaches `final:true` is not counted as failure** even if the HTTP connection is unclean post-terminal.
8. **A `message/stream` call that never emits `final:true` is counted as failure.** The breaker counts it; exercise 01 §S5 catches it as a conformance miss.
9. **Hedging respects the loop pin.** A test confirms hedging across turns is refused.
10. **Telemetry attributes in §2.6 are emitted** for every decision; absence of telemetry does not block the decision itself.
11. **The AgentCard mesh-resilience extension is declared, not injected** (exercise 01 §S9) and applies strictest-wins with caller defaults.
12. **Cool-down jitter is per-caller** and measurable from the telemetry — two callers against the same breaker never produce synchronized retry traces.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Error classification | Not distinguished | Some classes named | Full taxonomy with trip/retry/response policy per class |
| Breaker keying | Per-callee only | 2–3 fields | Full tuple with per-field rationale |
| State machine | Informal | Drawn but incomplete thresholds | States, thresholds, min samples, cool-down formula, hard-trip triggers |
| Half-open semantics | Absent | One probe | ≥3 jittered probes, cool-down doubling on probe failure, cap |
| Bulkhead layers | One pool | Two pools | Concurrency + token + cost; each with key, cap, and rejection cause |
| Breaker vs bulkhead responsibility | Conflated | Mentioned separately | Explicit orthogonal behavior with separate causes and telemetry |
| Retry policy | No linkage | Linked loosely | Retry refused during OPEN; retries during CLOSED bounded and jittered |
| Streaming semantics | Ignored | Partial success handled | Partial = not failure; terminal `final:true` required; resubscribe behavior in OPEN defined |
| Tool-loop interaction | Not addressed | Discussed | Loop pin respected; hedging confined to a turn |
| Caller-visible error | Opaque code | Structured but no cause taxonomy | Structured cause + retry_after + trace_id |
| Observability | Absent | Some attributes | Full attribute schema as in §2.6 |
| AgentCard integration | None | Mentioned | Declared extension, strictest-wins with caller defaults |

Pass = 16/24 with no zero on error classification, state machine, bulkhead layers, or retry policy.

---

## 6. Common mistakes

- **Opening on 429.** Rate limits are backpressure, not faults. Opening the breaker converts a tolerable throttle into a cascading outage.
- **One breaker per callee.** It feels tidy and loses the signal where it matters: a method-level failure (e.g., streaming only) opens `tasks/get` and masks diagnostics.
- **No minimum sample count.** Two unlucky early requests open the breaker on a cold start; the breaker now signals "unavailable" against a healthy service.
- **Fixed cool-down.** Flapping on a slow recovery because the cool-down never grows. Jittered, bounded doubling is the mitigating pattern.
- **Retries during OPEN.** The number one cause of outages the breaker was supposed to prevent. If a layer above does its own retries, it must consult breaker state too.
- **Hedging across turns.** The loop pin exists because models disagree on grammar and tool-call IDs; hedging past a turn boundary silently rewrites the conversation for the agent.
- **Counting partial streams as failures.** Discourages streaming and hides progress; callers see worse behavior and reach for non-streaming paths with higher latency.
- **Treating stream absence of `final:true` as "weird but okay".** A terminal `TaskState` without `final:true` strands clients; the breaker should count it until the callee fixes it.
- **Fail-slow instead of fail-fast.** Returning a long-held response from an open breaker is worse than refusing immediately. Callers cannot route elsewhere while they wait.
- **Combining bulkheads and the breaker into one score.** Dashboards become unreadable and oncall cannot tell whether the dependency is sick or the caller is greedy.
- **No cost bulkhead.** Agent calls can burn thousands of dollars per hour. A resilience design that ignores cost is incomplete.
- **Zero jitter.** Synchronized retries after cool-down produce a thundering herd. Jitter is cheap and non-negotiable.
- **Breaker depends on telemetry.** If the breaker stops working when the observability plane is degraded, it provides no protection during the one incident that most needs it.
- **Breaker ignores AgentCard hints.** Callees that know their failure modes publish stricter hints; a mesh that ignores them picks defaults that were not designed for the callee.

---

## 7. References

Foundational resilience patterns (normative for the taxonomy and state machine):

- Nygard, Michael — *Release It! Design and Deploy Production-Ready Software* (Pragmatic Bookshelf, 2nd ed., 2018) — original definitions of the circuit breaker and bulkhead patterns.
- Fowler, Martin — "CircuitBreaker" — https://martinfowler.com/bliki/CircuitBreaker.html
- AWS Builders' Library — "Timeouts, retries, and backoff with jitter" — https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/
- AWS Builders' Library — "Making retries safe with idempotent APIs" — https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/
- Google Site Reliability Engineering — chapters on "Handling Overload" and "Addressing Cascading Failures" — https://sre.google/sre-book/handling-overload/ and https://sre.google/sre-book/addressing-cascading-failures/
- Envoy Proxy — outlier detection and circuit-breaker semantics in a mesh — https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/circuit_breaking
- Istio — traffic management: circuit breakers — https://istio.io/latest/docs/tasks/traffic-management/circuit-breaking/

Transport and protocol primitives the design builds on:

- JSON-RPC 2.0 — error-code ranges used for the mesh fail-fast error — https://www.jsonrpc.org/specification
- HTML Living Standard — Server-Sent Events — https://html.spec.whatwg.org/multipage/server-sent-events.html
- A2A Protocol — specification and documentation, A2A Project (Linux Foundation) — https://a2a-protocol.org/
- A2A Protocol — reference materials and JSON Schema, A2A Project on GitHub — https://github.com/a2aproject/A2A

Risk and governance catalogs:

- NIST AI Risk Management Framework (NIST AI 100-1) — MANAGE function applies directly to capacity and availability decisions here — https://www.nist.gov/itl/ai-risk-management-framework
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS (Adversarial Threat Landscape for AI Systems) — AML.T0034 (Cost Harvesting) and related impact techniques inform the cost bulkhead — https://atlas.mitre.org/
