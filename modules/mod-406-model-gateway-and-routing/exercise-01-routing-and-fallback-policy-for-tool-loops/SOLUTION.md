# Exercise 01 — Routing and Fallback Policy for Tool Loops (Solution)

> Module: `mod-406-model-gateway-and-routing`
> Type: design exercise (worked example + decision rationale + rubric)

---

## 1. Solution overview

A model gateway routes agent requests to an upstream model. The naive design — "pick the cheapest healthy model, retry on error" — breaks the moment the agent is in a **tool loop**: a sequence of turns where each assistant message may emit tool calls whose outputs are injected on the next turn. Swapping models mid-loop silently changes tool-call grammar, reasoning traces, prompt-cache keys, and even the identity of the tool-call IDs the agent is tracking. The caller sees a tool loop that forgets what it just did.

The deliverable is a **routing and fallback policy** that is safe for tool loops. It makes four things explicit:

1. **The routing unit is a turn, not a request.** Within a turn a request may hedge, retry, or fail over. Across turns, the router is pinned to a single logical model profile for the life of the loop unless an operator or the policy plane explicitly migrates the loop.
2. **Failure classification is first-class.** The router distinguishes transient (network, 5xx, rate-limit) from terminal (content-policy, invalid-request, context-length) from ambiguous (timeout mid-stream), because each demands a different action — retry, fail over, escalate to the caller, or hard-stop.
3. **Fallback candidates are typed, not ordered.** An eligible fallback must satisfy the same tool-schema contract, context budget, and policy class as the primary. The order inside an eligibility class is a tiebreak (cost / latency / health), not the correctness contract.
4. **Every decision is recorded.** The gateway emits a `routing_decision` event per attempt so traffic engineering, incident review, and cost attribution (exercise 04) can reconstruct what happened.

The policy is enforced by the gateway, not by individual agents. Agents declare intent (a model profile and a risk class); the policy plane (mod-405) and this router decide what actually serves the request.

---

## 2. Worked implementation

### 2.1 Entities the router operates on

| Entity | Purpose |
|---|---|
| `ModelProfile` | A stable, platform-defined name like `reasoning-high` or `cheap-chat`. Agents request profiles, not vendor model IDs. |
| `ModelBinding` | A concrete `(provider, model_id, max_context, tool_format, caps)` that a profile currently resolves to. A profile has an ordered list of bindings: primary then fallbacks. |
| `ToolContract` | The exact set of tool names, their input schemas, and the serialization format (OpenAI-style function calls, Anthropic tool_use blocks, generic JSON tool calls). |
| `LoopPin` | A short-lived record `(run_id, model_profile → binding, tool_contract_hash, created_at)` kept for the life of a tool loop. The router honors the pin until the loop ends or an operator migration is issued. |
| `RouteDecision` | The emitted record of what the router did for one attempt (binding, outcome, latency, retry index, reason). |

A `ModelProfile` is the contract with the agent author. A `ModelBinding` is the contract with the provider. Separating the two is what lets the platform roll a profile from one vendor to another without rewriting agent code.

### 2.2 Failure taxonomy (what the router does to each)

| Class | Examples | Within-attempt | Within-turn | Across-turn |
|---|---|---|---|---|
| Transient network | DNS, TCP reset, TLS handshake fail, read timeout before stream starts | retry (jittered backoff, ≤N) | fall over to next eligible binding | keep pin; next turn still routes to primary |
| Provider 5xx | 500, 502, 503, 504 | retry (≤N, bounded) | fall over | keep pin; health score degraded |
| Rate-limit (429) | Provider tenant throttling | respect `Retry-After`; do not retry in-place | fall over if deadline permits | track quota pressure for exercise 02 |
| Mid-stream disconnect | TCP close after tokens started | **do not retry blindly** — tokens may have been emitted; see §2.6 | treat as attempt-complete with partial result; caller decides | keep pin |
| Context too long | 400 context-length-exceeded | no retry | fail over only to a binding with larger context in same profile | if no eligible binding, return `context_too_long` to caller; caller invokes summarization strategy |
| Invalid tool schema | 400 shape rejected | no retry | no fallback — a different model will reject differently | surface to caller + emit a `tool_contract_mismatch` for gateway owners |
| Content policy | 400 refusal from safety layer | no retry | no fallback across providers (would be a policy bypass) | surface to caller; log for safety plane (mod-411) |
| Authentication | 401 / 403 from provider | no retry | no fallback — credentials, not availability | page oncall; break-glass path only |
| Ambiguous timeout | No response within deadline, no stream started | retry once with longer deadline | fall over | keep pin |

Rule of thumb: **never silently fall over across a failure class that implies the request itself is wrong.** Those must reach the caller, because retry will just produce the same error on a different vendor's letterhead.

### 2.3 Eligibility check (what counts as a legal fallback)

Given a primary binding `P` and candidate `C` in the same profile, `C` is eligible only if:

1. **Tool contract equivalence.** `C` supports the exact tool names and input schemas the current loop has already emitted or may emit, in a serialization the gateway can translate to and from the loop's canonical form.
2. **Context budget.** `C.max_context ≥ current conversation token count + reserved generation headroom`.
3. **Policy class equivalence.** `C` is in the same policy class as declared for the agent (e.g., `pii-permitted`, `region: eu`, `data-residency: internal-only`). The policy plane returns this envelope; the router does not reinterpret it.
4. **Modality coverage.** If the current turn's input has images or audio, `C` must support those modalities.
5. **Determinism tier (optional).** If the agent requested `determinism: high`, `C` must honor temperature and seed parameters equivalent to `P`.

If no `C` is eligible, the router does **not** downgrade silently. It returns a structured error to the caller naming the reason (e.g., `no_eligible_fallback: context_budget`), which the caller/runtime (mod-402) uses to trigger summarization, checkpoint, or user escalation.

### 2.4 Decision table (per attempt)

```
                                     ┌─ pin exists for run_id?
                                     │   yes → start at pinned binding
                                     │   no  → start at primary binding of profile
                                     ▼
                               send attempt
                                     │
                     ┌───────────────┼────────────────┐
                     ▼               ▼                ▼
                 success        failure           ambiguous
                     │               │                │
          emit RouteDecision         │        treat as failure of
          pin binding for run_id     │        "ambiguous timeout"
          return result              ▼
                        classify(failure)
                               │
          ┌────────────────────┼────────────────────────────┐
          ▼                    ▼                            ▼
   TRANSIENT / RATE-LIMIT   INVALID-INPUT /                NO-STREAM-YET
   / AMBIGUOUS              CONTENT-POLICY / AUTH          (MID-STREAM? see §2.6)
          │                    │
   retries left on P?          return error to caller
          │                    (no silent fallback)
   ┌──────┴──────┐
   yes           no
   │              │
 retry P       any eligible C left?
                yes → set attempt binding = C; loop
                no  → return error("no_eligible_fallback: <reason>")
```

Bounds:
- At most `R_attempt` retries per binding (default 2) with exponentially jittered backoff.
- At most `R_fallback` distinct bindings per turn (default 2 — primary + 2 fallbacks).
- Hard wall-clock deadline per turn, inherited from the caller; the router never exceeds it.

### 2.5 Pinning across a tool loop

A tool loop is a sequence of **model turns** interleaved with tool-execution turns. The router treats the whole loop as pinned:

- On the **first** turn of a `run_id`, the router picks a binding using primary + eligibility, and stores a `LoopPin(run_id, binding, tool_contract_hash)`.
- On **subsequent** turns of that `run_id`, the router starts at the pinned binding. It may still fail over inside the turn if the pinned binding is unhealthy, but it will **not** demote the pin on the first failure — a single transient hiccup should not permanently migrate a loop.
- A pin is **demoted** when either (a) the pinned binding has failed on three consecutive turns within the same run, or (b) an operator / policy-plane override is in effect, or (c) the next turn's input violates the pinned binding's eligibility (e.g., conversation grew past its context budget).
- A pin is **released** when the run finishes or expires.

Why pin at all? Because models with nominally equivalent tool contracts still differ on: tool-call ID format, stop-sequence behavior, system-prompt interpretation, prompt-cache key shape (exercise 03), and refusal thresholds. Swapping mid-loop makes the loop noisier for no gain; pinning localizes the mid-loop risk to the single worst-case migration event.

### 2.6 Mid-stream failure (the subtle case)

If a stream started and then disconnected:

- The attempt is **complete-with-partial-output**. The router returns the partial tokens and the disconnect reason to the caller.
- The router does **not** auto-retry the same turn on a different binding. Retrying would run the risk of double tool-call emission (first attempt emitted `tool_use_123`, retry emits `tool_use_124` for the same action). The runtime (mod-402) is responsible for deciding whether to resume with the partial, issue a new turn, or roll back.
- If the caller explicitly requests retry on partial, the router restarts the same turn **on the pinned binding first**, not a fallback. This keeps tool-call ID semantics within one provider.

### 2.7 Hedging (optional, cost-gated)

For latency-sensitive profiles, the router may issue a second request to an eligible fallback after `hedge_after_ms` and race:

- Hedging is **off by default** for tool-emitting turns (double emission is worse than slow).
- Hedging is **on by default** for the final answer turn of a loop (no tool calls expected).
- The winner's tokens are returned; the loser is cancelled and billed as `hedged-cancelled` (exercise 04).

### 2.8 Health scoring (per binding, per region)

The router keeps a rolling window (default 60s) per `(binding, region)`:

- `error_rate = failures / attempts`
- `p95_latency`
- `rate_limit_pressure` (fraction of attempts getting 429)

A binding is **degraded** if any of `error_rate > 0.1`, `p95_latency > 2× declared`, or `rate_limit_pressure > 0.2`. A degraded binding is deprioritized but still eligible unless **quarantined** (sustained breach for ≥3 windows). Quarantine is reversible only after a probe window succeeds.

### 2.9 `RouteDecision` event schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://platform.example/routing/route-decision.v1.json",
  "title": "RouteDecision",
  "type": "object",
  "required": [
    "decision_id", "run_id", "turn_index", "attempt_index",
    "profile", "chosen_binding", "outcome", "latency_ms",
    "started_at", "finished_at"
  ],
  "properties": {
    "decision_id":    { "type": "string" },
    "run_id":         { "type": "string" },
    "turn_index":     { "type": "integer", "minimum": 0 },
    "attempt_index":  { "type": "integer", "minimum": 0 },
    "profile":        { "type": "string" },
    "chosen_binding": {
      "type": "object",
      "required": ["provider", "model_id", "region"],
      "properties": {
        "provider": { "type": "string" },
        "model_id": { "type": "string" },
        "region":   { "type": "string" }
      }
    },
    "pinned":         { "type": "boolean" },
    "pin_demoted":    { "type": "boolean" },
    "outcome": {
      "enum": [
        "success", "transient_retry", "rate_limited",
        "mid_stream_disconnect", "context_too_long",
        "invalid_tool_schema", "content_policy",
        "auth_error", "ambiguous_timeout",
        "no_eligible_fallback", "hedged_won", "hedged_cancelled"
      ]
    },
    "failure_class":  { "type": "string" },
    "retry_after_ms": { "type": "integer", "minimum": 0 },
    "latency_ms":     { "type": "integer", "minimum": 0 },
    "tokens_in":      { "type": "integer", "minimum": 0 },
    "tokens_out":     { "type": "integer", "minimum": 0 },
    "started_at":     { "type": "string", "format": "date-time" },
    "finished_at":    { "type": "string", "format": "date-time" },
    "tenant_id":      { "type": "string" },
    "project_id":     { "type": "string" },
    "policy_class":   { "type": "string" }
  }
}
```

These events are the ground truth that the quota service (exercise 02), the cache layer (exercise 03), and the billing pipeline (exercise 04) all read from.

### 2.10 Pseudocode (reference router loop)

```python
def route_turn(request, run_id, deadline):
    profile = request.model_profile
    pin = pin_store.get(run_id)
    bindings = resolver.bindings_for(profile, request.policy_class)
    start_idx = bindings.index(pin.binding) if pin and pin.binding in bindings else 0

    last_error = None
    for binding in bindings[start_idx:]:
        if not eligible(binding, request):
            emit_decision(outcome="skipped_ineligible", binding=binding, request=request)
            continue

        for attempt in range(R_ATTEMPT + 1):
            if now() >= deadline:
                return error("deadline_exceeded", last_error)
            try:
                result = call(binding, request, deadline=deadline)
            except e:
                last_error = e
                cls = classify(e)
                emit_decision(outcome=cls, binding=binding, attempt=attempt, error=e)
                if cls in TERMINAL_CLASSES:
                    return error(cls, e)                    # never silently cross vendors
                if cls == "rate_limited":
                    break                                   # jump to next binding
                if cls == "mid_stream_disconnect":
                    return partial_result(e)                # caller decides
                continue                                    # transient: retry on same binding
            else:
                emit_decision(outcome="success", binding=binding, attempt=attempt)
                pin_store.pin(run_id, binding, request.tool_contract_hash)
                return result

    return error("no_eligible_fallback", last_error)
```

The real implementation is larger (streaming adapter, cancellation propagation, header mapping), but the control flow and the "never silently cross terminal classes" rule are the correctness core.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Routing unit | Turn + loop pin | Per-request independent | Mid-loop model swap silently changes tool-call grammar, prompt-cache keys, and refusal behavior. Pinning localizes that risk. |
| Agent-facing contract | `ModelProfile` names | Vendor model IDs | Lets the platform roll vendors without touching agent code; also enables per-tenant steering (exercise 02). |
| Fallback shape | Eligibility set over typed classes | Ordered list only | Ordering hides why a fallback is legal; a typed eligibility check prevents silently degrading context budget, tool contract, or residency. |
| Failure handling | Four classes (transient / terminal / mid-stream / ambiguous) | Single retry-on-5xx | Treating content-policy like a 503 gives you a vendor-shopping bypass. |
| Mid-stream retry | Partial-result + caller decides | Auto-retry | Auto-retry duplicates tool-call emissions and corrupts tool-loop state. |
| Hedging | Off for tool turns, on for answer turns | Always-on | Hedging tool turns double-emits tool calls; hedging the final answer is cheap latency. |
| Health scoring | Multi-signal (errors, p95, 429) over rolling windows | Simple error-rate | A rate-limited binding looks healthy in error-rate but is actually unusable; p95 catches soft brownouts. |
| Decision logging | `RouteDecision` event per attempt | Single row per request | Attribution, cost, and incident review all require per-attempt granularity. |
| Context overflow | Return `context_too_long` upward | Auto-pick a bigger-context binding | Silent upgrade to bigger-context bindings is a cost footgun and masks a real agent state-growth problem. |

---

## 4. Validation steps

A policy design passes review when:

1. **Profile indirection exists.** The agent-facing name is distinct from the vendor model ID. Reviewer picks any agent request in the sample and traces it through profile → binding.
2. **Failure taxonomy is at least four classes** and each class has a defined action within-attempt, within-turn, and across-turn.
3. **Mid-stream behavior is explicit.** The design does not auto-retry a mid-stream disconnect on a different binding without caller consent.
4. **Terminal-class containment.** Content-policy, auth, and invalid-input errors are never silently crossed to a different provider.
5. **Pinning is described.** The design says when a pin is created, when it is honored, when it is demoted, and when it is released.
6. **Eligibility is multi-dimensional.** Context budget, tool contract, policy class, modality are all checked; order inside an eligibility class is a tiebreak, not the contract.
7. **Decision event is defined.** A JSON schema or equivalent shape exists, and the fields can reconstruct a per-attempt timeline.
8. **Interaction with other planes is named.** The design states how the router interacts with the quota service (exercise 02), the prompt cache (exercise 03), the billing pipeline (exercise 04), the policy plane (mod-405), and the runtime (mod-402) — at minimum by naming the fields each consumes.
9. **Standards mapping is present.** The design ties concrete behaviors to governance expectations in the NIST AI Risk Management Framework (GOVERN / MAP / MANAGE / MEASURE functions) and names at least one MITRE ATLAS tactic the routing policy helps mitigate (e.g., tactics that abuse model selection or refusal boundaries). OWASP Machine Learning Security Top 10 is referenced where routing decisions affect risks in that catalog.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Profile vs binding | Agent calls vendor IDs | Profile exists but not pinned | Profile + binding + loop pin with demotion rules |
| Failure taxonomy | Retry-on-error only | Transient vs terminal | Four or more classes with per-class action across attempt / turn / loop |
| Eligibility check | Order only | Tool contract OR context | Tool contract + context + policy class + modality (+ determinism optional) |
| Mid-stream behavior | Auto-retry | Returns partial but no rule | Partial + caller-decides + "retry stays on pinned binding first" |
| Terminal-class containment | Not stated | Named but not defended | Stated with a worked rationale (e.g., content-policy bypass example) |
| Health / backoff | Fixed retry only | Rolling window, single signal | Multi-signal rolling window with quarantine threshold |
| Decision event | None | A few fields | Full schema that supports exercises 02 and 04 |
| Plane interactions | None | Mentioned | Field-level naming for quota, cache, billing, policy, runtime |
| Standards mapping | None | Generic mention | NIST RMF function + ATLAS tactic + OWASP ML risk each tied to a policy field |

Pass = 12/18 with no zero on failure taxonomy, eligibility check, or terminal-class containment.

---

## 6. Common mistakes

- **Silent cross-vendor fallback on `400` errors.** A content-policy refusal or an invalid-input is not an availability problem; retrying on a different vendor hides a correctness bug and, for content policy, is a bypass.
- **Per-request routing with no loop pin.** Each turn picks its own cheapest healthy binding; the agent sees tool-call ID formats, prompt-cache hits, and refusal thresholds change turn-to-turn. Symptom: "the loop forgot its previous tool call."
- **Ordered fallback list as the eligibility contract.** The first fallback has a smaller context window than the primary, and the day one real conversation reaches 90% of primary's context, the fallback starts returning context-length errors and the runbook says "just retry."
- **Auto-retry on mid-stream disconnect.** Doubles tool-call emissions and produces two tool-execution traces for one logical action.
- **Hedging on tool-emitting turns.** Same problem — two assistant messages, two sets of tool calls, one wins the race, one is cancelled too late.
- **Promoting a bigger-context binding silently on `context_too_long`.** Masks an agent state-growth bug and burns margin. Return the error up so the runtime can summarize or checkpoint.
- **One row per request in the decision log.** Loses retry and fallback detail; cost attribution and SRE both need per-attempt granularity.
- **Using provider names in agent code.** Guarantees that every vendor migration touches every agent. Profiles decouple the two.
- **Treating 429 like 503.** 429 means "slow down," not "try someone else immediately." Respecting `Retry-After` and feeding the quota service (exercise 02) prevents the gateway from cascading a tenant's throttle into a platform brownout.

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
