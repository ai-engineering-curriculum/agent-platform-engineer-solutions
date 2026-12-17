# Exercise 02 — MCP Authorization: OAuth 2.1 and Scope Exchange (Solution)

> Module: `mod-403-mcp-registry-and-tool-gateway`
> Type: design + implementation exercise (worked flow + reference configuration + rubric)

---

## 1. Solution overview

The deliverable is an **authorization design** that lets agents call MCP servers under three rules that cannot be relaxed:

- **R1 — No shared credentials.** An agent never holds the user's long-lived credentials, and no two MCP servers ever share a token.
- **R2 — Least privilege, per call.** The scope of the token presented to any MCP server is the narrowest scope that lets the specific tool being called do its job — not the union of scopes the agent might ever need.
- **R3 — Delegation is verifiable.** Every token carries proof of *who* authorized *what* and for *which* resource; the MCP server can refuse a token that lacks the right audience, actor, or scope, and the audit log reconstructs the delegation chain.

The design sits on three widely adopted building blocks and combines them in a specific way:

1. **OAuth 2.1** for the user→agent authorization step (PKCE-only, no implicit / no password grant).
2. **RFC 8693 OAuth Token Exchange** for the agent→MCP server step, driven by the per-tool scope requirements from the registry (exercise 01).
3. **Resource indicators (RFC 8707)** so every issued token is bound to exactly one MCP server audience.

The tool gateway is the only component allowed to perform token exchange on behalf of an agent; agent code never sees the narrowly scoped token for an individual tool call.

---

## 2. Worked implementation

### 2.1 Actors and tokens

| Actor | Identity | Token type held |
|---|---|---|
| **User** | End user of the agent product | Browser session with the IdP |
| **Agent runtime** (per session) | Platform-issued workload identity | Access token for the "agent" resource; refresh token (rotating) |
| **Tool gateway** | Platform service with its own client registration | Internal mTLS + a client assertion (`private_key_jwt`) to the authorization server |
| **MCP server** | Resource server; one audience per server (from exercise 01 `auth.audience`) | — (validates tokens, holds no bearer tokens itself) |
| **Downstream API** behind an MCP server | Opaque to the agent | Whatever the MCP server was configured to use (handed off to exercise 03 for legacy tools) |

Two token classes flow through the system:

- **Agent session token** — issued once per agent session. Broad scope like `mcp.invoke`. Audience: the tool gateway. The agent uses this only to talk to the gateway.
- **Per-call narrow token** — minted by the gateway via RFC 8693 token exchange. Scope: exactly the scopes the invoked tool needs, from the registry. Audience: the specific MCP server. TTL: short (minutes); not refreshable; one per tool call.

### 2.2 End-to-end flow

```
┌──────┐  1. OAuth 2.1 auth code + PKCE                  ┌──────────┐
│ User │ ─────────────────────────────────────────────▶ │ Auth Srv │
└──────┘                                                 └────┬─────┘
   │                                                          │
   │                                                          │ 2. Consent screen lists
   │                                                          │    tenant, agent, scopes.
   │                                                          │    User approves scope
   │                                                          │    "mcp.invoke" bound to
   │                                                          │    audience = gateway.
   ▼                                                          │
┌──────┐  3. Agent session token (sub=user, act=agent) ◀──────┘
│Agent │
└──┬───┘
   │  4. Tool call: invoke(server_id, tool_name, args)
   ▼
┌──────────┐
│ Gateway  │  5. Look up registry: server_id → audience, tool_name → scopes_required
└──┬───────┘
   │  6. RFC 8693 token exchange:
   │     subject_token = agent session token
   │     actor_token   = gateway's client assertion
   │     audience      = "mcp://srv_<server_id>"
   │     scope         = exact scopes_required for tool_name
   │     resource      = registry.endpoints.base_url
   │
   ▼
┌──────────┐
│ Auth Srv │  7. Narrow access token (short TTL, single audience, exact scopes)
└──┬───────┘
   │
   ▼
┌──────────┐  8. HTTPS to MCP server with Authorization: Bearer <narrow token>
│ Gateway  │────────────────────────────────────────────────────────────────┐
└──────────┘                                                                ▼
                                                              ┌──────────────────────┐
                                                              │ MCP Server (RS)      │
                                                              │ - validates issuer,  │
                                                              │   audience, exp, nbf │
                                                              │ - checks required    │
                                                              │   scope ⊆ token.scope│
                                                              │ - enforces act claim │
                                                              │   (gateway identity) │
                                                              └──────────────────────┘
```

Key properties:
- The user never consents per-tool; they consent once for the agent scope. Per-tool narrowing happens server-side via the registry's scope catalog. This keeps consent UX humane while preserving least-privilege at the wire.
- The narrow token's `sub` is the user; its `act` claim identifies the gateway as the actor. The MCP server sees "user U acting through gateway G" and can enforce both.
- No refresh for narrow tokens. If a tool call takes longer than the TTL, the gateway mints a new one.

### 2.3 Required and forbidden OAuth features

The design treats the OAuth 2.1 consolidation as a hard floor. The table below names each knob explicitly so a reviewer can scan it.

| Category | Required | Forbidden | Why |
|---|---|---|---|
| **Grant types** | Authorization Code with PKCE; Client Credentials (for service-to-service); Refresh Token (rotating); Token Exchange (RFC 8693) for gateway→MCP | Resource Owner Password Credentials; Implicit flow; Device flow without additional safeguards | OAuth 2.1 drops the two weakest grants. Agents must never collect the user's password. |
| **PKCE** | Mandatory for every public client, including confidential clients using the code flow | PKCE-less code flow | Removes the "authorization code intercept" class of attack. |
| **Client auth (confidential)** | `private_key_jwt` or mTLS client auth | `client_secret_basic` with long-lived shared secrets stored in app code | Keys are rotatable; secrets leak. |
| **Redirect URIs** | Exact-match, pre-registered per client | Wildcards, path-prefix matches | Open-redirect path to token theft. |
| **Token format** | JWT with `iss`, `sub`, `aud`, `exp`, `nbf`, `iat`, `jti`, `scope`, `cnf`, `act`; audience is the MCP server URI from the registry | Opaque bearer tokens that each MCP server resolves against the authz server at every call (acceptable only with aggressive caching, and still requires audience binding) | JWT + JWKS keeps the data path independent of the authz server for the common case. |
| **Sender-constrained tokens** | Either DPoP (`cnf.jkt`) or mTLS bound tokens (`cnf.x5t#S256`) for any token that can call a mutating tool | Pure bearer for mutating calls | Replay of a stolen bearer must not succeed. |
| **Audience binding** | Single-audience narrow tokens; `resource` parameter (RFC 8707) required on token exchange | Multi-audience tokens, tokens with `aud = "*"` | Prevents a stolen token for one MCP server from being replayed against another. |
| **Scopes** | Space-separated, drawn from the registry's per-tool `scopes_required` for that version's `manifest_hash` | Free-form scope strings minted by the agent | The registry (exercise 01) is the only scope source of truth. |
| **Token TTL** | Agent session token: minutes-to-single-digit-hours; narrow token: minutes; refresh: hours with rotation | Multi-day access tokens; non-rotating refresh tokens | Blast radius of leakage scales with TTL. |
| **Revocation** | Introspection endpoint reachable by MCP server; or short TTL + fast JWKS rotation; registry `blocked` flips the audience to deny-all | None | Incident response needs a kill switch under 60 seconds. |
| **Consent recordkeeping** | Every grant persisted with (user, agent, scope, resource, timestamp, IdP ticket) | Ephemeral consent with no audit record | Users and regulators need to see and revoke. |
| **DCR** | Dynamic Client Registration permitted for internal MCP servers that onboard through the registry, with software statement signed by the platform | Open DCR to the public internet without a software statement | Prevents a rogue "client" from joining the ecosystem. |

### 2.4 Narrow-token minting (reference pseudocode in the gateway)

```python
# Called per tool invocation. Inputs are trusted only after authn of the agent.
def invoke_tool(session, call: ToolCall) -> ToolResponse:
    entry = registry.lookup(call.server_id)        # exercise 01
    assert_registry_allows(session.tenant_id, entry, call.tool_name)

    tool = entry.tool(call.tool_name)              # includes scopes_required

    # Verify the agent session token (JWT) once per call.
    agent_token = session.agent_token
    claims = jwt.verify(agent_token,
                        issuer=auth_server.issuer,
                        audience="https://gateway.platform/",
                        jwks=auth_server.jwks)
    assert "mcp.invoke" in claims["scope"].split()

    # RFC 8693 token exchange, scoped to this tool + this server.
    narrow = auth_server.token_exchange(
        subject_token      = agent_token,
        subject_token_type = "urn:ietf:params:oauth:token-type:access_token",
        actor_token        = gateway_client_assertion(),
        actor_token_type   = "urn:ietf:params:oauth:token-type:jwt",
        requested_token_type = "urn:ietf:params:oauth:token-type:access_token",
        resource           = entry.endpoints.base_url,          # RFC 8707
        audience           = entry.auth.audience,
        scope              = " ".join(tool.scopes_required),
        # DPoP-bind to the gateway's egress key.
        dpop_jkt           = egress_dpop_key.thumbprint,
    )
    assert narrow.expires_in <= 300                 # minutes, not hours
    assert set(narrow.scope.split()) == set(tool.scopes_required)
    assert narrow.aud == entry.auth.audience

    # Attach proof-of-possession on the outgoing HTTP call.
    with DPoPSigner(egress_dpop_key) as sign:
        resp = http.post(
            f"{entry.endpoints.base_url}/tools/{tool.name}",
            headers = {
                "Authorization": f"DPoP {narrow.access_token}",
                "DPoP":          sign(method="POST",
                                      uri=f"{entry.endpoints.base_url}/tools/{tool.name}"),
                "X-Request-Id":  session.trace_id,
                "X-Actor":       f"gateway:{gateway_instance_id}",
            },
            json = call.args,
            timeout = entry.slo.latency_p95_ms * 4 / 1000,
        )

    audit.emit(
        event="mcp.invoke",
        user=claims["sub"], agent=claims["act"]["sub"],
        server=call.server_id, tool=tool.name,
        scopes=tool.scopes_required,
        outcome=resp.status_code,
        token_jti=narrow.jti,
    )
    return normalize_response(resp)
```

### 2.5 Resource-server side (what every MCP server MUST enforce)

```python
# A thin middleware every MCP server (and every auth-wrapping proxy from exercise 03) runs.
def require_mcp_token(request, required_scopes: set[str]) -> Principal:
    token = extract_bearer_or_dpop(request)

    claims = jwt.verify(
        token,
        issuer   = EXPECTED_ISSUER,
        audience = MY_AUDIENCE,              # from registry.auth.audience
        jwks     = cached_jwks(),
        clock_skew_s = 60,
    )

    # Audience binding: refuse tokens addressed to another server.
    if claims["aud"] != MY_AUDIENCE:
        deny("audience_mismatch")

    # Scope check: required ⊆ token.scope
    token_scopes = set(claims["scope"].split())
    if not required_scopes.issubset(token_scopes):
        deny("insufficient_scope",
             required=required_scopes, provided=token_scopes)

    # Proof-of-possession for sender-constrained tokens.
    if "cnf" in claims:
        verify_pop(request, claims["cnf"])    # DPoP thumbprint or mTLS cert thumbprint

    # Delegation chain: act claim identifies the gateway; log it.
    actor = claims.get("act", {}).get("sub")
    log_authz(user=claims["sub"], actor=actor,
              scopes=token_scopes, jti=claims["jti"])

    return Principal(user=claims["sub"], actor=actor, scopes=token_scopes)
```

Three enforcement points matter most:
- **Audience match is non-negotiable**; token confusion between MCP servers is exactly the bug audience binding exists to prevent.
- **Scope check is required-set ⊆ token-set**, not equality. A tool declaring `calendar.read` must still succeed when a token was issued with `calendar.read calendar.write`; the server just logs that unused scope is suspicious.
- **PoP verification** runs for any mutating tool. If the registry's `tool_catalog[i].side_effect_class` is anything other than `read-only`, `cnf` MUST be present.

### 2.6 Consent model (what the user actually sees)

A good consent UX is terse but auditable:

```
┌──────────────────────────────────────────────────────────┐
│  Allow "<Agent Name>" to act on your behalf?             │
│                                                          │
│  It will be able to:                                     │
│   • read your calendar availability                      │
│   • send meeting proposals you approve                   │
│                                                          │
│  Scope technical name: mcp.invoke (bound to Corp Agent)  │
│  Valid for 8 hours. You can revoke at any time in        │
│  Account → Agent authorizations.                         │
│                                                          │
│                     [ Deny ]      [ Allow for 8 hours ]  │
└──────────────────────────────────────────────────────────┘
```

Properties:
- Consent is for the *agent*, not per MCP server. Narrowing happens at exchange time.
- The consent record stores (user, agent, scope, resource, TTL, timestamp) and is listed on the user's revocation page.
- Any scope with registry `risk == "high"` or `requires_approval = true` forces a second consent step at the call site ("Approve this write?") and triggers step-up authentication.

### 2.7 Revocation and incident response

- `POST /revocations` by the user flips the agent session token's `jti` to revoked. The gateway fails closed on the next introspection.
- Registry `status = "blocked"` on a MCP server causes the gateway's token exchange to refuse and the authz server's introspection to deny for that audience, ending the useful life of any already-issued narrow token within its minutes-scale TTL.
- JWKS rotation is a last resort; it invalidates every outstanding token, including good ones. Use for compromise-grade incidents, not routine blocks.

### 2.8 Standards alignment

- OAuth 2.1 is the baseline (code-with-PKCE, refresh rotation, removal of implicit and password grants); the design consumes the IETF draft's hard-floor list directly.
- RFC 8693 token exchange is used exactly as written for `subject_token` + `actor_token` + `resource` + `audience`; the `act` claim's chaining is what makes delegation auditable.
- RFC 8707 resource indicators are required on both exchange and refresh to prevent audience sprawl.
- DPoP (RFC 9449) is preferred over bearer for mutating calls; mTLS-bound tokens are an acceptable alternative in environments that already terminate mTLS at the gateway.
- NIST AI RMF **MANAGE** function informs the revocation, audit, and blast-radius controls; **GOVERN** informs the consent record and tenant-policy escalation; MITRE ATLAS tactics around credential access and privilege escalation are what the audience binding and scope exchange directly mitigate.

---

## 3. Decision rationale (what we chose and what we rejected)

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Agent handles user credentials | Never | "Just store the user's password" (ROPC) | OAuth 2.1 forbids it; it's also the single worst agent security failure. |
| Token audience | One narrow token per (server, call) | One broad token the agent reuses | Reuse = token confusion; narrow = least privilege and clean audit. |
| Who exchanges | Gateway only | Agent exchanges tokens | Keeps the exchange code, the DPoP key, and the actor claim inside a trusted service. |
| Scope source | Registry per-tool `scopes_required` | Agent-declared scope strings | Agent authorship cannot be trusted to self-narrow; the registry is the auditable ground truth. |
| PoP binding | DPoP for mutating tools | Bearer everywhere | Bearer theft on a mutating tool is catastrophic; DPoP reduces replay surface. |
| Consent granularity | Once per agent, risk-gated step-up for high-risk calls | Per-tool consent prompts | Tool-level prompts erode to user fatigue; step-up where risk is real is better signal. |
| Refresh | Rotating refresh for agent session; no refresh for narrow | Static refresh; long-lived narrow | Narrow tokens are cheap to re-mint; short TTL closes the revocation window. |
| Revocation | Introspection + JWKS rotation + registry `blocked` | None (TTL expiry only) | Incident response needs a sub-minute kill switch. |
| DCR | Permitted internally with signed software statement | Open DCR | Allows self-service onboarding without a free seat at the authz server. |

---

## 4. Validation steps

A submission passes review when the reviewer can walk the following without finding gaps:

1. **End-to-end token trace.** Learner can describe every token issued between "user clicks allow" and "MCP server returns a result," including issuer, audience, scope, TTL, and whether it is bound.
2. **Scope narrowing.** Pick any tool in the registry. The learner can show where its `scopes_required` originates and what prevents the agent from requesting a superset.
3. **Audience binding.** Learner can state the failure mode that audience binding prevents (token confusion) and show the server-side check.
4. **Delegation chain.** Learner reads a narrow token's claims and explains what `sub` + `act` mean, and how the audit log reconstructs the chain.
5. **PoP.** Learner can name which tools require PoP and what `cnf` claim form is used.
6. **Forbidden grants.** Reviewer asks "what happens if someone asks the gateway to call the authz server with the password grant?" The answer is "it refuses; we don't configure that grant."
7. **Revocation drill.** Learner walks the three revocation levers (user revoke, registry block, JWKS rotation) and the time-to-stop-traffic for each.
8. **Consent record.** Learner shows where consent is persisted and how it is enumerated for user revocation.
9. **Standards mapping.** Learner points to the specific RFCs (OAuth 2.1 draft, RFC 8693, RFC 8707, RFC 9449) and the NIST RMF/ATLAS controls they implement.

---

## 5. Rubric (grading)

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| OAuth 2.1 baseline | Allows ROPC / implicit | Forbids ROPC and implicit, but no PKCE for all public clients | Hard-floor table: PKCE everywhere, no ROPC/implicit, exact redirect URIs, rotating refresh |
| Token exchange | Not used (reuse broad token) | Uses token exchange but without `resource`/`audience` | Full RFC 8693 + RFC 8707, narrow single-audience tokens |
| Audience binding | None | Checked only on some endpoints | Enforced at every MCP server; token confusion attack explained |
| Delegation | No `act` claim | Present but not enforced | `act` claim validated and audit-logged |
| PoP | Bearer everywhere | PoP optional | PoP required for mutating tools (DPoP or mTLS) |
| Scope source | Agent chooses | Server advertises at runtime | Registry per-tool `scopes_required` is the sole source |
| Revocation | None | Short TTL only | Introspection + registry-block + JWKS rotation, with time-to-kill named |
| Consent | Prompt-per-tool fatigue | Agent-level consent only | Agent-level + step-up for high-risk + stored revocable consent record |
| Forbidden-grant handling | Open | Mentioned but not enforced | Explicit allowlist of grant types at the client config |
| Standards mapping | None | Cites a standard loosely | Specific RFCs + NIST RMF function tied to specific controls |

Pass = 14/20 with no zero on OAuth baseline, scope source, or audience binding.

---

## 6. Common mistakes

- **Treating the user's password as a step the agent can automate.** ROPC is forbidden and does not become safe just because an agent is the client.
- **A single broad token the agent reuses.** It makes least-privilege impossible, it makes revocation coarse, and it makes token theft catastrophic. Exchange per call.
- **Multi-audience tokens.** `aud: ["srv_a","srv_b"]` means the srv_b admin can forge a call to srv_a by relaying the token. Single-audience only.
- **Prompting the user per tool.** Consent fatigue trains users to click through. Prompt once; step up only on high-risk writes.
- **Agent code performs token exchange.** The exchange code and the actor-identity key must live in a trusted service, not in every agent.
- **PKCE "when it feels necessary."** PKCE is mandatory under OAuth 2.1 for every public client. Omit it and you have a code-interception vulnerability.
- **Bearer tokens on mutating tools.** DPoP or mTLS binding closes the replay-on-theft class.
- **Static client secrets in config.** Rotate via `private_key_jwt`; keep a KMS-held private key, not a shared secret.
- **No kill switch.** A design that only revokes by waiting for TTL expiry is not an incident-response design.
- **Audience "mcp" or "*".** Every MCP server MUST have a unique audience string drawn from the registry; generic strings defeat the binding.
- **Letting the server advertise required scopes at connect time.** The registry's `manifest_hash` + per-tool scopes are the auditable source; a server adding a scope requirement mid-run bypasses review.

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- IETF OAuth 2.1 (draft, consolidating 6749, 8252, 8252bis, 7636, 6819) — https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/
- RFC 8693 — OAuth 2.0 Token Exchange — https://www.rfc-editor.org/rfc/rfc8693
- RFC 8707 — Resource Indicators for OAuth 2.0 — https://www.rfc-editor.org/rfc/rfc8707
- RFC 9449 — OAuth 2.0 Demonstrating Proof-of-Possession (DPoP) — https://www.rfc-editor.org/rfc/rfc9449
- RFC 7636 — Proof Key for Code Exchange (PKCE) — https://www.rfc-editor.org/rfc/rfc7636
