# Exercise 02 — Identity and Permission Propagation (Solution)

> Module: `mod-409-agent-to-agent-routing-and-service-mesh`
> Type: design exercise (worked example + decision rationale + rubric)

---

## 1. Solution overview

When agent A calls agent B which calls tool C against resource R, four identities are in play: the end user who started the chain, agent A's workload identity, agent B's workload identity, and the identity under which R is finally touched. The platform's job is to make it clear, at every hop, **who is acting on whose behalf, with what authority, under what constraints, and with what evidence**. If any of those four is unanswered at any hop, the platform cannot reason about blast radius, cannot build a credible audit trail, and cannot narrow scopes as calls fan out — and every agent downstream of the gap inherits the ambiguity.

The deliverable is a **propagation design** covering identity, authorization, and audit across A2A hops. The design makes five decisions explicit:

1. **Identity shape per hop.** The platform uses two identity kinds — *user* and *workload* — and composes them into a bounded delegation chain. The chain is carried in signed tokens; each hop extends the chain by one actor and MUST NOT replace prior actors.
2. **Token issuance and exchange.** Hops do not reuse the caller's token. Every A2A call is authenticated with a token minted for the next-hop audience via OAuth 2.0 Token Exchange, binding the exchange to a sender-constrained key. End-user delegation uses the actor-claim chain.
3. **Scope narrowing is monotone and declared.** Each hop may drop scopes and tighten constraints but MUST NOT add them. The AgentCard's declared skills are the ceiling of what the next hop may request; the policy plane is the floor.
4. **Push-notification webhooks are first-class identities.** A webhook target is not "the internet" — it is a declared endpoint bound to a key the platform can verify, and its callbacks carry their own actor chain.
5. **Audit is reconstructable from one trace.** A single trace ID anchors the identity chain across hops; the policy plane's decision log, the A2A conformance log (exercise 01), and the observability plane's spans ([[mod-408-observability-and-opentelemetry-for-agents]]) share the same trace and produce a single story.

The design treats authentication as a problem the A2A spec and OAuth 2.0 already solved; the hard work is the delegation semantics, the scope-narrowing policy, and the audit trail. Those three are platform decisions the platform owns, not spec-level claims it can defer to upstream.

---

## 2. Implementation — worked example of propagation design

The walkthrough uses a concrete hop chain: an end user Alice drives agent `research-planner` (A), which calls `docs-qa` (B), which calls the `corp-docs-reader` tool (C) in a sandboxed executor ([[mod-404-sandboxed-code-execution-plane]]).

### 2.1 Identity model

Two kinds of identities are first-class in the platform:

| Kind | Principal | Lifetime | Issuer | Carried in |
|---|---|---|---|---|
| User | Alice (human) | SSO session | Corp IdP (OpenID Connect) | Bearer token with `sub = alice`; refresh tokens out-of-band |
| Workload | agent/tool build instance | Short (≤ 10 min) | Platform IdP (acts as STS) | Sender-constrained access token (DPoP or mTLS); `sub = urn:workload:<build-ref>` |

An A2A call always authenticates with a workload token. End-user authority, when the call acts on behalf of a user, is represented as an **actor chain** inside the token — not by passing the user's bearer token forward.

**Delegation is expressed as the `act` claim chain (OAuth 2.0 Token Exchange, RFC 8693, §4.1 "Actor Token" and §5.2.2 "act Claim"):**

```json
// Token minted for B's audience, issued to A when A is acting for Alice
{
  "iss": "https://platform-sts.example.internal",
  "aud": "https://b.docs-qa.example.internal",
  "sub": "alice",                                   // the resource owner
  "act": {                                          // actor making this call
    "sub": "urn:workload:research-planner@v3.2.1",
    "act": {                                        // prior actor (null here — A is top of chain)
      "sub": null
    }
  },
  "scope": "docs:read notes:write",                 // ceiling for B against R-class resources
  "cnf": { "jkt": "9x…dpop-jwk-thumbprint…" },     // sender-constrained to A's DPoP key
  "iat": 1734531200, "exp": 1734531500,             // short-lived
  "jti": "9c1f…",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736"   // single ID shared with observability
}
```

When B then calls C, B performs a token exchange to mint a token for C's audience; the `act` chain extends by one.

### 2.2 Exchange flow per hop

```
   ┌──────────┐   message/send (A2A, DPoP-bound bearer T_A→B)
   │ Client   │──────────────────────────────────────────────────┐
   │  (A)     │                                                  ▼
   └──────────┘                                            ┌───────────┐
        ▲                                                  │  Agent B  │
        │ 1. A authenticates Alice (OIDC)                  │ docs-qa   │
        │ 2. A asks platform STS for T_A→B (RFC 8693):     └─────┬─────┘
        │      subject_token = user_token(Alice)                 │
        │      actor_token   = workload_token(A, bound to k_A)   │ 3. B verifies T_A→B:
        │      audience      = https://b.docs-qa.*               │     signature, aud,
        │      scope         = docs:read notes:write             │     exp, cnf.jkt vs
        │                                                        │     DPoP proof, chain
        │                                                        │     cap (see §2.3)
        │                                                        │
        │                                                        │ 4. Policy plane check
        │                                                        │    (mod-405)
        │                                                        │
        │  5. B exchanges T_A→B for T_B→C                        │
        │     (subject = sub+act chain preserved,                │
        │      actor   = B workload, scope narrowed)             │
        │                                                        ▼
        │                                                 ┌────────────┐
        │                                                 │  Tool C    │
        │                                                 │ corp-docs  │
        │                                                 └────────────┘
```

**Notes on the flow:**

- A never forwards Alice's user-session token to B. The user-session token has broader scopes (refresh, logout, profile) that B has no business holding.
- A's exchange uses Alice's user token as the `subject_token` and A's workload token as the `actor_token` (RFC 8693 names the fields). The STS verifies both, applies platform policy for the requested scope, and mints T_A→B.
- The sender-constraint (DPoP or mTLS) prevents replay if T_A→B is captured in transit. A stolen token is useless without the matching private key. See RFC 9449 (DPoP) and RFC 8705 (OAuth mTLS).
- The chain depth is bounded (§2.3). B does not add itself to the chain by rewriting fields; the STS does, atomically, during exchange.

### 2.3 Scope narrowing and chain policy

Four invariants hold across every hop:

1. **Monotone narrowing.** `scopes(T_{n+1→n+2}) ⊆ scopes(T_{n→n+1})`. The STS rejects any exchange whose requested scopes are not a subset of the incoming token's scopes.
2. **Bounded depth.** `len(act chain) ≤ MAX_HOPS` (the platform default is 4). A deeper chain is a design smell — either an agent is recursing through itself or the mesh is routing longer than intended. The STS refuses exchange past the cap and the policy plane logs the attempt.
3. **Audience is exact.** T_A→B's `aud` is exactly B's resource URL; B rejects any token whose `aud` does not name B. Wildcards are not accepted.
4. **No alteration of prior `act` entries.** The STS writes new entries; nothing else can. Resource servers verify the chain's signature before trusting any claim in it.

The policy plane ([[mod-405-tool-and-permission-policy-plane]]) is the authority that decides, at each exchange, whether B is allowed to hold a token for C's audience with the narrowed scope. The STS delegates to the policy plane; it does not make the decision itself.

**Scope ceiling comes from the AgentCard.** When B serves its AgentCard with declared `skills`, those skills bind the ceiling of what B may legitimately request against downstream targets. A caller that routes more than the card advertises is a conformance miss (exercise 01); a server that accepts an incoming scope it does not declare is a propagation miss here.

### 2.4 Push-notification webhooks

A2A push notifications are a callback channel. The webhook target must be a first-class identity, not "the internet."

```yaml
# webhook-registration.yaml
task_id: 8e3f…
webhook:
  url: "https://ops-dashboard.example.internal/a2a/callback"
  authentication:
    type: oauth2
    scheme: bearer
    expected_issuer: "https://platform-sts.example.internal"
    expected_audience: "https://ops-dashboard.example.internal/a2a/callback"
  verification:
    challenge_token: "f1c7…"                   # issued by server; echoed back by webhook
    verified_at: 2026-12-18T15:12:47Z
    verified_key: "spki-sha256:abc…"            # webhook's TLS pub-key pin
  actor_chain_on_callback:
    required: true                              # callbacks carry act-chain pointing at the
                                                # server that produced them, NOT a user chain
```

Three rules apply:

- The server MUST verify webhook ownership before it will post to the URL (the verification challenge above). An unverified webhook is a hole into the mesh from any attacker who guesses or leaks the URL.
- Callbacks carry an `act` chain identifying the server; they do not impersonate the original caller. If the callback semantically "completes" Alice's task, the user-identity binding is tracked by `trace_id` and `contextId`, not by forging an actor chain.
- Push-notification delivery MUST NOT elevate permissions. A webhook receiver is authenticated as the server; what it may do with the callback is its own policy question, governed by the same policy plane.

### 2.5 The audit record (one row per hop)

Every exchange and every outbound A2A call emits a structured record. Records share a `trace_id` with the observability plane so the chain can be reassembled end-to-end.

```yaml
# propagation-event.yaml  (append-only, one per hop)
event_id: 018f3e…
trace_id: 4bf92f3577b34da6a3ce929d0e0e4736
timestamp: 2026-12-18T15:12:47.102Z
kind: token_exchange           # token_exchange | a2a_call | policy_decision | webhook_delivery
exchange:
  from_sub: alice              # resource owner
  from_actor_chain:
    - urn:workload:research-planner@v3.2.1
  to_audience: https://b.docs-qa.example.internal
  granted_scope: "docs:read notes:write"
  requested_scope: "docs:read notes:write admin:*"
  narrowed_from_scope: "docs:read notes:write admin:* repo:write"
  cnf_jkt: "9x…"
  policy_decision_ref: "pol-42318"     # see mod-405
hop_index: 1
max_hops: 4
outcome: success
observed_latency_ms: 42
notes: |
  Requested scope admin:* denied by policy plane; narrowed to docs:read notes:write
  before issuing. Caller retried without admin:*; succeeded.
```

The record has three jobs:

1. Let an investigator reconstruct, for one trace ID, every identity and scope that participated.
2. Let the policy plane audit for over-privilege (a token that was issued with a scope the chain never used is a monotone-narrowing opportunity).
3. Let the evaluation plane ([[mod-407-evaluation-platform-and-regression-gating]]) detect regressions where a new build requests broader scopes than its predecessor.

### 2.6 Degenerate cases and their handling

A design is credible to the extent its degenerate cases are named.

- **No user in the loop (cron, canary, synthetic traffic).** `sub` is a workload identity, not a user. `act` chain still extends per hop. End-user privacy constraints do not apply (nothing to redact); platform tenant constraints still do.
- **Long-running task (minutes to hours).** Tokens expire. The platform re-mints T_A→B when it is about to expire, with the same actor chain; the exchange is logged exactly like a fresh issuance. The resource server (B, C, …) MUST honor the refreshed token only within the platform's refresh policy.
- **User revokes consent mid-flight.** The STS marks the user as revoked. Subsequent exchanges for `sub=alice` fail; in-flight tokens expire within their short TTL (≤ 5 minutes by platform policy). Resource servers do not need to be notified — the next re-issue will fail.
- **Webhook target unreachable.** Delivery is retried with bounded backoff (exercise 01 §S6). If exhausted, the task moves to `failed` with a propagation reason. The webhook's registration is not auto-deleted; the platform surfaces the failure to the owner.
- **Delegation across trust boundaries.** When B is an external A2A server (different org), the platform mints a token in a cross-tenant exchange flow; the actor chain preserves the local chain but is signed by a cross-tenant issuer agreed in a pairwise trust record. External servers MUST NOT see internal workload identities directly — only their cross-tenant projections.
- **Replay after capture.** Sender-constrained tokens (DPoP / mTLS) make a captured bearer useless without the private key. A platform issuing bare bearer tokens for A2A fails this exercise regardless of how good the scope story is.
- **Token substitution attack.** An attacker who captures T_A→B and holds a different `cnf` key cannot replay; B's DPoP proof check will fail.
- **Resource server trusts `sub` but ignores `act`.** The resource server grants Alice's permissions without reading the acting workload. The design treats this as a FAIL condition for the resource server — `act` is not optional in authorization.

### 2.7 Checklist a reviewer uses on a proposed implementation

| # | Check | Required | Evidence |
|---|---|---|---|
| 1 | Every outbound A2A call uses a token minted for the exact `aud` of the callee | MUST | Token sample + request header |
| 2 | Tokens are sender-constrained (DPoP or mTLS) | MUST | DPoP proof sample or mTLS handshake capture |
| 3 | User tokens are never forwarded between agents | MUST | STS logs show subject_token + actor_token pattern on every exchange |
| 4 | Scope narrowing is enforced by the STS | MUST | A test request asking for broader scope is refused and logged |
| 5 | Actor chain is extended by the STS, not by agents | MUST | Chain signatures verify end-to-end |
| 6 | Chain depth is bounded at platform cap | MUST | Attempt beyond cap returns `invalid_target` or equivalent |
| 7 | `aud` match is exact; no wildcards | MUST | A token with a near-match audience is rejected by the server |
| 8 | Policy plane is consulted on every exchange | MUST | `policy_decision_ref` present on every propagation event |
| 9 | Webhook ownership is verified before delivery | MUST | Verification challenge recorded in webhook registration |
| 10 | Callbacks carry their own actor chain | MUST | Callback request sample |
| 11 | Trace ID links identity events to observability spans | SHOULD | Example end-to-end trace |
| 12 | Revocation takes effect within platform SLA | MUST | Revocation test: in-flight token invalidated within SLA |
| 13 | External delegation uses a cross-tenant projection | MUST (if external hops exist) | Pairwise trust record + example projection |
| 14 | Propagation events are append-only and tamper-evident | MUST | Log storage ACLs + integrity check |

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Delegation shape | OAuth 2.0 Token Exchange with `act` chain | Pass user bearer token forward | A user token grants more than any one hop needs and cannot be bounded to an audience; `act` chains preserve the audit identity without widening authority. |
| Token binding | Sender-constrained (DPoP / mTLS) | Bare bearer tokens | Bearer tokens are replayable. Sender-constraint makes captured tokens useless without the private key. |
| Scope narrowing | Monotone, STS-enforced | Caller-declared only | A caller can declare anything; STS enforcement is the only way to guarantee monotonicity. |
| Chain depth | Bounded cap | Unlimited | An unbounded chain hides recursion and makes rate limits ineffective. |
| Identity kinds | User + workload | Single "principal" | Conflating workload and user identity obscures who is acting and prevents short workload TTLs. |
| Webhook identity | First-class with verified ownership | "Trust the URL" | A webhook URL is a capability; without verification it is a free credential to any attacker who learns the URL. |
| Audit granularity | One event per hop and per decision | Summary at task completion | Summaries lose the per-exchange scope narrowing that the policy plane needs to tune. |
| Audit anchor | Shared `trace_id` with observability | Separate propagation log | Correlated logs are cheap; separate logs are an incident-time disaster. |
| Authorization authority | Delegated to policy plane | STS decides | Keeps STS focused on token issuance; policy decisions belong where they can see the full tenant / tool / scope landscape. |
| Revocation | Short TTL + revocation list at STS | Long TTL + resource-server revocation | Short TTLs make the window of damage small by default and remove the need for every resource server to call the STS on every request. |
| External hops | Cross-tenant projection with pairwise trust | Pass internal tokens directly | Internal identities leak more than external partners need; projection keeps the audit chain while narrowing the shared surface. |

---

## 4. Validation steps

A propagation design passes review when:

1. **Every outbound call sample shows an audience-bound, sender-constrained token** with an actor chain that reflects the originating call.
2. **The STS logs show narrowing in action** — at least one test case where the caller requested broader scopes and received a narrowed grant with the delta recorded.
3. **A revocation test invalidates in-flight access** within the platform's declared SLA; the resource server rejects the next call for the revoked `sub`.
4. **A cross-hop trace reconstructs cleanly** from the `trace_id`: identity events, policy decisions, and observability spans all carry the same ID.
5. **A webhook-verification trace exists** for every registered webhook; webhooks that fail verification do not receive callbacks.
6. **No agent possesses a user's bearer token** — only platform-minted, workload-issued tokens carrying actor chains are observed on the wire.
7. **A chain-depth test exceeds the cap and is refused** by the STS, with the refusal logged.
8. **The checklist in §2.7 is answered end-to-end** with evidence attached to each row.
9. **The design names its degenerate cases** (§2.6) and shows a handling for each.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Identity shape | User/workload not separated | Separated but not consistently | Two kinds, short workload TTL, clear issuer per kind |
| Delegation mechanism | Bearer-pass-through | Token exchange without actor chain | Full `act` chain, STS-managed, audience-bound |
| Token binding | Bare bearer | DPoP or mTLS on some hops | Sender-constrained everywhere, with proof samples |
| Scope narrowing | No narrowing | Caller-declared only | STS-enforced, monotone, logged with deltas |
| Chain bounds | Unbounded | Soft cap, informational | Hard cap, refusal + log at the edge |
| Policy-plane integration | Not consulted | Consulted sometimes | Every exchange carries `policy_decision_ref` |
| Webhook identity | Trust the URL | Shared secret only | Verified ownership + bound key + actor chain on callback |
| Audit log | Missing | Summary-level | One event per hop; append-only; tamper-evident |
| Trace correlation | None | Trace IDs only on happy path | Shared `trace_id` across identity, policy, and observability |
| Revocation | None documented | Documented, not tested | SLA declared and verified by test |
| Cross-tenant hops | Not addressed | Addressed in prose | Projection mechanism + pairwise trust record + example |
| Degenerate cases | Ignored | Some named | All of §2.6 named with handling |

Pass = 16/24 with no zero on delegation mechanism, scope narrowing, webhook identity, or audit log.

---

## 6. Common mistakes

- **Forwarding the user's bearer token.** It "works" and it leaks everything. A user session token is not a delegation primitive.
- **Reusing one workload token across audiences.** A multi-audience token is a cross-service credential; an attacker who captures it can impersonate B to C. Audience-exact tokens are the whole point of token exchange.
- **Treating `act` as optional.** If the resource server honors `sub` and ignores `act`, a workload impersonates the user by holding any token that names them. The acting identity is load-bearing authorization input, not a comment.
- **Letting agents mint their own tokens.** The STS is the only party that can extend the actor chain; otherwise there is no cryptographic story for integrity.
- **Confusing authentication with authorization.** A2A declares *schemes*; the policy plane decides *what the authenticated party may do*. Collapsing the two turns token verification into unintentional policy.
- **Bare bearer tokens on the wire.** Any TLS-terminating proxy or logging stack becomes a credential thief. Sender-constrained tokens (DPoP, mTLS) are not optional for any serious A2A deployment.
- **Trusting an unverified webhook.** The verification challenge in §2.4 is not ceremony; without it, any attacker who learns the URL receives the callback and whatever data it contains.
- **Logging tokens.** The audit record stores identifiers (`jti`, `cnf.jkt`, scopes), not the token itself. Logged tokens become long-lived credentials in warehouse snapshots.
- **Hiding scope narrowing in prose.** If the delta between requested and granted scope is not a structured field, the policy plane cannot tune, and over-privileged chains stay over-privileged forever.
- **Infinite chain depth.** Without a cap, a feedback loop of agents calling each other will exhaust STS capacity; worse, the chain becomes unauditable because logs grow without bound.
- **Late revocation.** A revocation SLA that is longer than the token TTL is meaningless — the token expires before the revocation matters.
- **No trace correlation.** When the propagation log cannot be joined to spans, incident response splits into two guesses. The `trace_id` is cheap and load-bearing.

---

## 7. References

Normative delegation and token primitives:

- RFC 8693 — OAuth 2.0 Token Exchange — https://www.rfc-editor.org/rfc/rfc8693
- RFC 9449 — OAuth 2.0 Demonstrating Proof of Possession (DPoP) — https://www.rfc-editor.org/rfc/rfc9449
- RFC 8705 — OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens — https://www.rfc-editor.org/rfc/rfc8705
- RFC 7519 — JSON Web Token (JWT) — https://www.rfc-editor.org/rfc/rfc7519
- RFC 7523 — JWT Profile for OAuth 2.0 Client Authentication — https://www.rfc-editor.org/rfc/rfc7523
- RFC 8414 — OAuth 2.0 Authorization Server Metadata — https://www.rfc-editor.org/rfc/rfc8414
- RFC 7662 — OAuth 2.0 Token Introspection — https://www.rfc-editor.org/rfc/rfc7662
- RFC 7009 — OAuth 2.0 Token Revocation — https://www.rfc-editor.org/rfc/rfc7009
- OpenID Connect Core 1.0 — https://openid.net/specs/openid-connect-core-1_0.html

A2A protocol surfaces referenced here:

- A2A Protocol — specification and documentation, A2A Project (Linux Foundation) — https://a2a-protocol.org/
- A2A Protocol — reference materials and JSON Schema, A2A Project on GitHub — https://github.com/a2aproject/A2A

Risk and governance catalogs that map to this design:

- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- OWASP Top 10 for Large Language Model Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/
- MITRE ATLAS (Adversarial Threat Landscape for AI Systems) — https://atlas.mitre.org/
