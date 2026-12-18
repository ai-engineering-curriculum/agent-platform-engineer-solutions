# Exercise 04 — Cost Attribution and Billing Events (Solution)

> Module: `mod-406-model-gateway-and-routing`
> Type: design exercise (worked example + implementation + decision rationale + rubric)

---

## 1. Solution overview

Every call the model gateway makes costs money, and the cost is a function of (model, input tokens, output tokens, cached-input tokens, tool outputs, hedge losers, fallback attempts). The platform must answer three questions at any time:

1. **"How much did tenant X spend this month, by project and by agent run?"**
2. **"When a price changes, can we recompute historical cost correctly, and without surprising anyone?"**
3. **"Is tenant X about to cross their budget, and which category is driving it?"**

A design that counts requests, or that bills from provider invoices arriving a day later, cannot answer any of those reliably. The deliverable is a **billing-event pipeline** that:

- Emits one structured **`UsageEvent`** per model attempt at the gateway edge, keyed by the identifiers used by exercises 01 and 02 (`run_id`, `turn_index`, `attempt_index`, `tenant_id`, `project_id`).
- Separates **usage** (immutable, what happened) from **pricing** (versioned, what it costs) so retroactive price changes do not rewrite history.
- Is **idempotent end-to-end**, with a stable `event_id` derived from the gateway's attempt identity — exactly-once consumption with at-most-once production on retry.
- Feeds the quota budget wall (exercise 02) and the cost dashboards without a batch-processing lag long enough to miss a budget breach.
- Attributes **cache savings** (exercise 03), **fallback / hedging costs** (exercise 01), and **cancelled hedges** correctly, so the number on the dashboard matches the number a tenant will see on an invoice.

---

## 2. Worked implementation

### 2.1 Event schema — `UsageEvent` v1

The event is emitted at the gateway edge when an attempt settles (success, failure that still incurred cost, or hedge cancellation).

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://platform.example/billing/usage-event.v1.json",
  "title": "UsageEvent",
  "type": "object",
  "required": [
    "event_id", "event_version", "emitted_at",
    "tenant_id", "project_id", "run_id", "turn_index", "attempt_index",
    "model", "usage", "pricing_ref", "cost_snapshot",
    "outcome"
  ],
  "properties": {
    "event_id":        { "type": "string",
                         "description": "Deterministic id: sha256(run_id|turn_index|attempt_index|model.binding|emitted_kind)" },
    "event_version":   { "const": "1" },
    "emitted_at":      { "type": "string", "format": "date-time" },
    "tenant_id":       { "type": "string" },
    "project_id":      { "type": "string" },
    "agent_id":        { "type": "string" },
    "run_id":          { "type": "string" },
    "turn_index":      { "type": "integer", "minimum": 0 },
    "attempt_index":   { "type": "integer", "minimum": 0 },
    "policy_class":    { "type": "string" },
    "region":          { "type": "string" },
    "model": {
      "type": "object",
      "required": ["profile", "provider", "model_id", "model_revision", "binding_fingerprint"],
      "properties": {
        "profile":             { "type": "string" },
        "provider":            { "type": "string" },
        "model_id":            { "type": "string" },
        "model_revision":      { "type": "string" },
        "binding_fingerprint": { "type": "string" }
      }
    },
    "usage": {
      "type": "object",
      "required": ["input_tokens", "output_tokens"],
      "properties": {
        "input_tokens":         { "type": "integer", "minimum": 0 },
        "cached_input_tokens":  { "type": "integer", "minimum": 0 },
        "cache_write_tokens":   { "type": "integer", "minimum": 0 },
        "output_tokens":        { "type": "integer", "minimum": 0 },
        "reasoning_tokens":     { "type": "integer", "minimum": 0 },
        "tool_output_tokens":   { "type": "integer", "minimum": 0 },
        "duration_ms":          { "type": "integer", "minimum": 0 },
        "modalities":           { "type": "array", "items": { "enum": ["text", "image", "audio"] } }
      }
    },
    "pricing_ref": {
      "type": "object",
      "required": ["price_sheet_id", "price_sheet_version", "effective_at"],
      "properties": {
        "price_sheet_id":      { "type": "string" },
        "price_sheet_version": { "type": "string" },
        "effective_at":        { "type": "string", "format": "date-time" }
      }
    },
    "cost_snapshot": {
      "type": "object",
      "required": ["currency", "total_micros"],
      "properties": {
        "currency":                    { "type": "string", "pattern": "^[A-Z]{3}$" },
        "input_token_cost_micros":     { "type": "integer", "minimum": 0 },
        "cached_input_cost_micros":    { "type": "integer", "minimum": 0 },
        "cache_write_cost_micros":     { "type": "integer", "minimum": 0 },
        "output_token_cost_micros":    { "type": "integer", "minimum": 0 },
        "reasoning_token_cost_micros": { "type": "integer", "minimum": 0 },
        "surcharge_micros":            { "type": "integer", "minimum": 0 },
        "total_micros":                { "type": "integer", "minimum": 0 }
      }
    },
    "outcome": {
      "enum": [
        "success", "transient_retry", "rate_limited",
        "mid_stream_disconnect", "context_too_long",
        "invalid_tool_schema", "content_policy",
        "auth_error", "ambiguous_timeout",
        "hedged_won", "hedged_cancelled"
      ]
    },
    "cache_scope":     { "enum": ["none", "hit", "write", "shared_hit"] },
    "cache_saved_input_tokens": { "type": "integer", "minimum": 0 },
    "route_decision_id": { "type": "string",
                           "description": "Links back to the RouteDecision from exercise 01." },
    "quota_decision": {
      "type": "object",
      "properties": {
        "class":      { "type": "string" },
        "admitted":   { "type": "boolean" },
        "dimension":  { "type": "string" }
      }
    },
    "cost_center":   { "type": "string" },
    "labels":        { "type": "object", "additionalProperties": { "type": "string" } }
  }
}
```

Key invariants:

- `total_micros` equals the sum of the component cost fields. The emitter checks this before writing.
- `cost_snapshot` is a **snapshot** at emission time — immutable. Retroactive repricing produces a separate event (see §2.5), it does not rewrite this one.
- `cached_input_tokens` is tracked distinctly from `input_tokens`; they are priced at different rates on every mainstream provider.
- `hedged_cancelled` attempts carry their partial `input_tokens` (and any provider-charged minimum) because providers still bill for an aborted request's prefix on most plans; attributing them accurately prevents the "mystery 5%" line item.

### 2.2 Idempotency — `event_id` and consumer dedup

`event_id` is deterministic:

```
event_id = sha256(
    run_id,
    turn_index,
    attempt_index,
    model.binding_fingerprint,
    emitted_kind       # "attempt_settled" | "reprice" | "correction"
)
```

- **Producer side**: the emitter writes to a durable append-only queue with a retry loop. A duplicate write of the same `event_id` is safe because the consumer will dedup.
- **Consumer side** (quota, dashboards, warehouse): maintains a short-window seen-set keyed by `event_id`. First-write-wins.

This gives **at-least-once delivery with effectively-once consumption**, which is the correct shape for billing — losing an event is worse than seeing it twice as long as the second one is ignored.

### 2.3 Pricing is a separate, versioned record

Prices change — contract renegotiations, new models, new tiers. The deliverable separates pricing from usage:

```json
{
  "$id": "https://platform.example/billing/price-sheet.v1.json",
  "title": "PriceSheet",
  "type": "object",
  "required": ["price_sheet_id", "price_sheet_version", "effective_at", "entries"],
  "properties": {
    "price_sheet_id":      { "type": "string" },
    "price_sheet_version": { "type": "string" },
    "effective_at":        { "type": "string", "format": "date-time" },
    "effective_until":     { "type": "string", "format": "date-time" },
    "currency":            { "type": "string", "pattern": "^[A-Z]{3}$" },
    "source":              { "enum": ["vendor_rate_card", "contract", "internal_markup", "promotional"] },
    "entries": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["binding_fingerprint", "rates"],
        "properties": {
          "binding_fingerprint": { "type": "string" },
          "modality":            { "enum": ["text", "image", "audio"], "default": "text" },
          "rates": {
            "type": "object",
            "required": ["input_micros_per_1k", "output_micros_per_1k"],
            "properties": {
              "input_micros_per_1k":     { "type": "integer", "minimum": 0 },
              "cached_input_micros_per_1k": { "type": "integer", "minimum": 0 },
              "cache_write_micros_per_1k": { "type": "integer", "minimum": 0 },
              "output_micros_per_1k":    { "type": "integer", "minimum": 0 },
              "reasoning_micros_per_1k": { "type": "integer", "minimum": 0 },
              "minimum_charge_micros":   { "type": "integer", "minimum": 0 }
            }
          }
        }
      }
    },
    "approvals": {
      "type": "array",
      "items": { "type": "object",
                 "required": ["approver", "approved_at", "ticket"],
                 "properties": {
                   "approver":    { "type": "string" },
                   "approved_at": { "type": "string", "format": "date-time" },
                   "ticket":      { "type": "string" }
                 } }
    }
  }
}
```

Every `UsageEvent.cost_snapshot` carries a `pricing_ref` pointing at the exact price sheet row that produced it. No ambiguity about which rate was used.

### 2.4 The emitter — reference implementation sketch

```python
def emit_usage(settled_attempt):
    """Called by the gateway immediately after an attempt completes (success or billable failure)."""
    sheet = price_sheets.resolve(
        binding_fingerprint=settled_attempt.binding.fingerprint,
        at=settled_attempt.started_at,
    )
    rates = sheet.rates_for(settled_attempt.binding.fingerprint, settled_attempt.modality)

    usage = settled_attempt.usage                     # provider-reported tokens
    cost = price_components(usage, rates)
    total = sum(cost.values())
    if rates.minimum_charge_micros and total < rates.minimum_charge_micros:
        cost["surcharge_micros"] = rates.minimum_charge_micros - total
        total = rates.minimum_charge_micros

    event_id = sha256_hex(
        settled_attempt.run_id,
        settled_attempt.turn_index,
        settled_attempt.attempt_index,
        settled_attempt.binding.fingerprint,
        "attempt_settled",
    )

    event = UsageEvent(
        event_id=event_id,
        emitted_at=now_iso(),
        tenant_id=settled_attempt.tenant_id,
        project_id=settled_attempt.project_id,
        agent_id=settled_attempt.agent_id,
        run_id=settled_attempt.run_id,
        turn_index=settled_attempt.turn_index,
        attempt_index=settled_attempt.attempt_index,
        policy_class=settled_attempt.policy_class,
        region=settled_attempt.region,
        model=settled_attempt.model_descriptor(),
        usage=usage.as_dict(),
        pricing_ref=sheet.ref(),
        cost_snapshot={**cost, "total_micros": total, "currency": sheet.currency},
        outcome=settled_attempt.outcome,
        cache_scope=settled_attempt.cache_scope,
        cache_saved_input_tokens=settled_attempt.cache_saved_tokens,
        route_decision_id=settled_attempt.route_decision_id,
        quota_decision=settled_attempt.quota_decision,
        cost_center=settled_attempt.cost_center,
        labels=settled_attempt.labels,
    )
    event.validate()                                  # schema + invariant (sum == total)
    outbox.append(event)                              # durable, at-least-once
```

An **outbox pattern** is used: the emitter writes the event to a local durable log in the same transaction as the attempt-finalization record; a background publisher drains the outbox to the event bus and marks rows published. This is what makes delivery resilient to a crash between "we served the request" and "we recorded the cost."

### 2.5 Retroactive pricing (corrections without rewriting history)

Three things make retroactive pricing survivable:

1. **Original events are immutable.** A price change never overwrites a prior `UsageEvent`.
2. **Corrections are emitted as new events** with `emitted_kind = "reprice"` and an `event_id` derived from the original attempt identity + the new price-sheet version:
   `event_id = sha256(run_id, turn_index, attempt_index, binding, "reprice:<new_sheet_version>")`.
   The event carries a `reprice_of_event_id` field pointing at the original.
3. **Views take the latest reprice.** The warehouse view `v_billed_cost` returns the most recent repricing for each attempt; the `v_usage_timeline` view returns the original cost snapshot at each point in time. Both views are supported; dashboards state explicitly which one they show.

This is the same pattern as event-sourcing with append-only corrections: you never lose the record of "what we charged yesterday" and you can produce a corrected invoice today.

### 2.6 Interaction with the quota budget wall (exercise 02)

The budget wall in exercise 02 needs near-real-time spend. Two paths:

- **Fast path**: on every `UsageEvent` the gateway emits, it also increments a per-tenant Redis counter (`spent_today[tenant]`) with the event's `total_micros`. Idempotent via `event_id` seen-set.
- **Slow path**: a reconciler job periodically recomputes `spent_today[tenant]` from the durable event log and corrects any drift. Drift beyond a threshold pages oncall.

The fast path is what the admission check reads; the slow path makes a lost Redis operation self-healing within minutes.

### 2.7 Attribution model — who pays for what

| Situation | Which tenant / project pays | Notes |
|---|---|---|
| Normal success | `tenant_id` + `project_id` from the request | Trivial. |
| Retry on same binding | Same | Each retry is a separate `UsageEvent` with its own `attempt_index`. |
| Fallback to a different binding | Same | Fallback attempts are the same tenant's traffic. |
| Hedged won | Same | Winner's cost. |
| Hedged cancelled | Same | Loser's partial / minimum charge is attributed to the originator, not swept under "platform overhead." Hiding it corrupts cost analysis. |
| Break-glass admission | Same, with a platform `cost_center` label | Tenants should see break-glass line items so they can question them. |
| Platform system calls (e.g., gateway's own evaluation runs) | `tenant_id = "__platform__"`, `cost_center = "platform-eval"` | Never silently absorb into a customer tenant. |
| Cache hit that saved input tokens | `tenant_id` + `project_id` as usual | The event records `cache_saved_input_tokens`; dashboards can express "gross cost before cache" vs "net cost." |

### 2.8 PII and the content boundary

`UsageEvent` deliberately **does not** carry prompt or response content. It carries token counts, identifiers, and cost. Two reasons:

- A billing event flows to a warehouse and to dashboards; prompt/response content has different retention and access rules than usage.
- Conflating the two creates a tempting shortcut ("just query the billing events to see what the user asked") that bypasses the content-access policy.

If a downstream system needs prompt/response, it joins back to the content store by `run_id` + `turn_index` + `attempt_index`, under the content store's access controls — not through the billing event stream.

### 2.9 Observability and dashboards

Required views:

- `v_spend_by_tenant_project_day` — one row per (tenant, project, day), `net_micros`, `gross_micros`, `cache_savings_micros`, `hedge_cancelled_micros`, `break_glass_micros`.
- `v_spend_by_model_binding_day` — same, grouped by binding; drives the "which model costs us most" discussion.
- `v_run_cost` — per `run_id`, with the full attempt tree (turns × attempts) and the cost of each. This is what SRE looks at when a single run blows up.
- `v_price_sheet_history` — every price-sheet version with its effective window and approvals.

Required metrics (per minute, per tenant):

- `billing_events_emitted_total{outcome}`.
- `billing_events_outbox_lag_ms` (histogram).
- `billing_reconciler_drift_micros` — the slow-path minus fast-path drift; should be ≈ 0.
- `billing_reprice_events_total`.
- `billing_schema_validation_failures_total` — must be 0; a non-zero value blocks releases.

### 2.10 End-to-end flow

```
    ┌────────────┐        emit         ┌────────────┐  publish   ┌───────────┐
    │  Gateway   │ ─ UsageEvent ─────▶ │  Outbox    │ ─────────▶ │ Event bus │
    │ (attempt)  │     to local log    │ (durable)  │            └─────┬─────┘
    └─────┬──────┘                     └────────────┘                  │
          │ Redis incr                                                 ├─▶ Quota / budget wall (fast path)
          ▼                                                            │
    ┌────────────┐                                                     ├─▶ Dashboards (per-minute)
    │ spend_today│   read by admission                                 │
    └────────────┘                                                     ├─▶ Warehouse (hourly batch)
                                                                       │        │
                                                                       │        ▼
                                                                       │   ┌─────────────────┐
                                                                       │   │ Reconciler job  │
                                                                       └──▶│ drift → page    │
                                                                           └─────────────────┘
```

The **outbox + at-least-once + idempotent-consume** chain is what gives the system the exactly-once business-level behavior that billing requires.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Granularity | One event per attempt | One per request / per turn | Retries and fallbacks are real cost; per-attempt is the only grain that faithfully attributes them. |
| Idempotency | Deterministic `event_id` + consumer dedup | Producer "exactly-once" | True exactly-once at the producer is impractical; dedup at the consumer is standard and resilient. |
| Pricing | Versioned price sheet referenced by `pricing_ref` | Prices embedded in code / re-derived at query time | Retroactive price changes without rewriting history; audit trail of approvals. |
| Corrections | Append-only `reprice` events | Mutate the original | History must be preserved so "what we charged" is reconstructible at any past moment. |
| Fast / slow path | Both, reconciled | Fast only | Fast path alone drifts; slow-path reconciliation keeps dashboards honest. |
| PII | Not in billing events | Embed prompt/response | Different retention and access controls; conflation becomes a policy bypass. |
| Hedge cancellation | Attributed to originator | Hidden as overhead | "The platform ate the hedged loser" is false accounting; tenants should see it (and we should choose hedging thresholds accordingly). |
| Break-glass | Labeled `cost_center` on tenant's line | Absorbed by platform | Tenants must see break-glass to question it; auditability requires visibility. |
| Delivery | Outbox + event bus | Fire-and-forget emit | A crash between the response and the emit will drop cost otherwise. |
| Schema versioning | `event_version` field; additive evolution | Rolling redefinition | Downstream consumers evolve at their own pace; strict schema avoids silent mis-attribution. |

---

## 4. Validation steps

A design passes review when:

1. **Per-attempt events.** A sample run with two retries and one fallback produces four events (3 attempts + 1 success). Reviewer traces each to a distinct `event_id`.
2. **Deterministic IDs.** The learner can hand-compute `event_id` for two of those events from the schema formula.
3. **Pricing separation.** The sample's `cost_snapshot` has a `pricing_ref` pointing at a price-sheet version; changing prices tomorrow does not rewrite today's events.
4. **Retroactive correction.** The learner shows how a reprice for a specific attempt is emitted as a new event with `reprice_of_event_id`, and how the dashboard view picks the latest.
5. **Idempotent consumption.** The learner demonstrates (or describes precisely) the consumer's `event_id` dedup, including the retention window.
6. **Quota integration.** The design shows the fast-path Redis increment, the slow-path reconciler, and the page-on-drift alert.
7. **Attribution rules named.** Hedged cancels, break-glass, platform calls, and shared-cache hits each have an explicit attribution rule.
8. **Content separation.** The schema carries no prompt/response text; downstream joins by `run_id` are explicit.
9. **Cross-exercise linkage.** `route_decision_id` references exercise 01; `quota_decision` references exercise 02; `cache_scope` and `cache_saved_input_tokens` reference exercise 03.
10. **Standards mapping.** NIST AI RMF (MEASURE and MANAGE) functions are tied to the metrics and reconciler. Privacy expectations are honored by the content-separation rule. Where cost-abuse scenarios are described, MITRE ATLAS tactics are referenced.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Event granularity | Per request | Per turn | Per attempt with retries / fallbacks / hedges distinct |
| Schema | Loose / untyped | Typed but missing cost components | Typed + sum invariant + modalities + cache fields + reasoning tokens |
| Idempotency | None | Producer best-effort | Deterministic `event_id` + consumer dedup + outbox pattern |
| Pricing separation | Prices in code | Price sheet, single version | Versioned price sheets with approvals + explicit `pricing_ref` on every event |
| Retroactive repricing | Mutate originals | Not addressed | Append-only reprice events with `reprice_of_event_id` and view semantics |
| Attribution rules | Tenant only | Tenant + project | All cases covered (fallback, hedge-lose, break-glass, platform, shared-cache) |
| Quota integration | None | Fast path only | Fast + slow + drift alert |
| Content boundary | Prompt in events | Mentioned | No content fields + explicit join path |
| Cross-exercise linkage | None | One linked | Routing + quota + cache all linked by field |
| Standards mapping | None | Generic | NIST RMF + privacy expectation + ATLAS tactic tied to specific fields / scenarios |

Pass = 14/20 with no zero on idempotency, pricing separation, or attribution rules.

---

## 6. Common mistakes

- **Billing from provider invoices only.** Invoices arrive a day late and aggregate too coarsely; you cannot gate a tenant's budget on last Tuesday's PDF.
- **Counting requests.** A 100-token request and a 100k-token request are not the same cost; billing in request counts is fiction.
- **Mutating events on reprice.** Loses the record of "what we charged on day N" and corrupts audit trails. Append-only + `reprice_of_event_id`.
- **Embedded prices.** Price is baked into code; a contract change requires a deploy and a long tail of "what version of the code was running when this event emitted." Externalize prices into a versioned sheet.
- **Hiding hedge-cancelled charges.** The platform silently eats them; the "mystery 5%" line item then becomes a permanent dashboarding discrepancy.
- **Hiding break-glass in the platform cost center.** Tenants cannot see their own break-glass usage; audit and chargeback both suffer. Keep the attribution, add a label.
- **Prompt content in billing events.** Conflates two different retention and access-control regimes; invites cheap workarounds that bypass the content policy.
- **Producer "exactly-once" fantasies.** Build at-least-once + idempotent consumption instead; it is the only shape that survives real network partitions.
- **Fast path only, no reconciler.** A dropped Redis increment silently under-charges; tenants over-run their budget wall by the drift. Reconcile from the durable log.
- **No `pricing_ref` on events.** Months later nobody can tell what rate produced a cost; disputes become impossible to resolve.
- **Per-API-key attribution.** Two projects share a key; the dashboards stop making sense. Attribute to `(tenant, project)` minimum; propagate through the gateway.
- **No `event_version`.** A schema evolution breaks every downstream consumer at once instead of per their own schedule.

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
