# Exercise 03 — Auth-Wrapping Proxy for Legacy Tools (Solution)

> Module: `mod-403-mcp-registry-and-tool-gateway`
> Type: implementation exercise (reference service + validation steps + rubric)

---

## 1. Solution overview

Many real tools the platform wants to expose to agents were built long before MCP: internal REST APIs with static API keys, third-party SaaS using OAuth-but-not-OAuth-2.1, SOAP endpoints behind basic auth, or signed-URL / HMAC schemes. Teaching every one of these to speak MCP + OAuth 2.1 natively is slow and sometimes impossible (closed-source vendors).

The deliverable is an **auth-wrapping MCP proxy**: a small, uniform service that

1. exposes a compliant **MCP server** interface on the inbound side,
2. enforces the **OAuth 2.1 / token-exchange** contract from exercise 02 (audience, scope, PoP, delegation),
3. translates the authorized call into whatever **legacy auth** the downstream tool requires, injecting secrets from a KMS at request time, and
4. mediates the request — input validation, egress allowlisting, rate limits, response redaction, and non-bypassable audit.

The proxy is the **only** component that ever holds the legacy secret in cleartext; the agent, the gateway, and the registry only know a reference. The secret never lands in a token, a log line, or a response body.

The reference implementation below is framework-agnostic (Python-style pseudocode with asyncio-shaped primitives) and maps 1:1 to the registry fields from exercise 01 and the authorization model from exercise 02.

---

## 2. Worked implementation

### 2.1 Architecture

```
                    agent session token
┌─────────┐   ──────────────────────────────▶   ┌──────────┐
│  Agent  │                                      │ Gateway  │
└─────────┘                                      └────┬─────┘
                                                      │ narrow token (audience = mcp://proxy-<tool>)
                                                      │ scopes = tool.scopes_required
                                                      ▼
                              ┌──────────────────────────────────────────┐
                              │              Auth-Wrapping Proxy         │
                              │ ┌────────────────────────────────────┐   │
                              │ │ Inbound: MCP protocol + token      │   │
                              │ │ check: issuer/aud/scope/PoP/act    │   │
                              │ └────────────────────────────────────┘   │
                              │ ┌────────────────────────────────────┐   │
                              │ │ Request mediation                  │   │
                              │ │ - JSON schema validate             │   │
                              │ │ - method allowlist                 │   │
                              │ │ - per-tenant rate limit            │   │
                              │ │ - PII / secret scan on inputs      │   │
                              │ └────────────────────────────────────┘   │
                              │ ┌────────────────────────────────────┐   │
                              │ │ Outbound credential binding        │   │
                              │ │ - fetch secret from KMS/secrets    │   │
                              │ │ - sign / header / basic / OAuth 2  │   │
                              │ │ - egress allowlist + mTLS          │   │
                              │ └────────────────────────────────────┘   │
                              │ ┌────────────────────────────────────┐   │
                              │ │ Response mediation                 │   │
                              │ │ - redact PII                       │   │
                              │ │ - strip legacy auth headers        │   │
                              │ │ - normalize errors to MCP shape    │   │
                              │ └────────────────────────────────────┘   │
                              │ ┌────────────────────────────────────┐   │
                              │ │ Audit (append-only)                │   │
                              │ └────────────────────────────────────┘   │
                              └──────────────────────────────────────────┘
                                                      │
                                                      │ legacy auth
                                                      ▼
                                             ┌────────────────┐
                                             │ Legacy service │
                                             └────────────────┘
```

### 2.2 Per-tool configuration (the thing the proxy actually runs on)

The proxy is one binary, many configurations. Each legacy tool is onboarded as a declarative config, versioned together with the registry entry's `manifest_hash`.

```yaml
# tool-config/billing.lookup.yaml
tool: billing.lookup
server_id: srv_billing-legacy-proxy           # matches registry
version: 1.0.0
scopes_required: ["billing.read"]
side_effect_class: read-only                   # from registry
inbound:
  audience: "mcp://srv_billing-legacy-proxy"
  require_pop: false                           # read-only; see §2.6 for mutating
input_schema: file:./schemas/billing-lookup.input.json
response_schema: file:./schemas/billing-lookup.response.json

upstream:
  base_url: "https://billing.internal.example"
  path: "/accounts/{account_id}"
  method: GET
  timeout_ms: 2500
  egress_allowlist: ["billing.internal.example:443"]
  mtls_identity: "proxy-egress"                # KMS-managed workload identity
  auth:
    kind: api_key_header                       # options: api_key_header | basic | bearer_static | hmac | oauth2_client_credentials
    header: "X-API-Key"
    secret_ref: "kms://secrets/billing-api-key/v7"

rate_limits:
  per_tenant_rps: 5
  per_session_rps: 1

redaction:
  response:
    - path: "$.account.ssn"
      action: hash                             # replace with sha256(value, salt=per-tenant)
    - path: "$.account.payment_methods[*].last4"
      action: keep                             # explicit keep; everything else PII drops
  denylist_default: true                       # unknown fields are stripped

error_mapping:
  - upstream_status: 401
    mcp_code: "upstream_unauthorized"
    operator_hint: "Proxy credential rejected. Rotate kms://secrets/billing-api-key."
  - upstream_status: 429
    mcp_code: "rate_limited"
    retry_after_passthrough: true
  - default:
      mcp_code: "upstream_error"
```

The configuration is deliberately boring: everything is declared, nothing is inferred. The proxy refuses to start if any field used by the mediation pipeline is missing.

### 2.3 Request flow (reference implementation)

```python
# proxy/handler.py — one Python-ish module, shows the full control flow.

async def handle_tool_call(request: McpRequest) -> McpResponse:
    cfg = tool_registry.load(request.tool_name)            # the per-tool YAML above
    audit = AuditRecord(request_id=request.id, tool=request.tool_name)

    # 1. AuthN / AuthZ — exactly the middleware from exercise 02.
    principal = require_mcp_token(
        request,
        required_scopes = set(cfg.scopes_required),
        expected_audience = cfg.inbound.audience,
        require_pop = cfg.inbound.require_pop,
    )
    audit.user, audit.actor = principal.user, principal.actor

    # 2. Input validation against the per-tool schema.
    try:
        inputs = jsonschema_validate(request.args, cfg.input_schema)
    except SchemaError as e:
        return mcp_error("invalid_argument", detail=str(e), audit=audit)

    # 3. Method / path allowlist. No arbitrary URLs — path template must substitute from inputs only.
    url = render_url(cfg.upstream.base_url, cfg.upstream.path, inputs,
                     allowed_vars = schema_variables(cfg.input_schema))
    assert_egress_allowed(url, cfg.upstream.egress_allowlist)

    # 4. Pre-call input scan: block obvious prompt-injection / secret leakage inputs.
    scan = input_scanner.scan(inputs, tool=request.tool_name)
    if scan.blocked:
        audit.decision = "blocked_by_input_scan"
        return mcp_error("input_rejected", detail=scan.reason, audit=audit)

    # 5. Rate limit — both tenant and session scope.
    if not rate_limiter.allow(principal.tenant_id, "tenant", cfg.rate_limits.per_tenant_rps):
        return mcp_error("rate_limited", scope="tenant", audit=audit)
    if not rate_limiter.allow(principal.session_id, "session", cfg.rate_limits.per_session_rps):
        return mcp_error("rate_limited", scope="session", audit=audit)

    # 6. Outbound credential binding — secrets never leave this scope.
    secret = await kms.get(cfg.upstream.auth.secret_ref)    # short-lived handle
    outbound_headers = build_outbound_auth(cfg.upstream.auth, secret, url, method=cfg.upstream.method)
    outbound_headers["X-Request-Id"]  = request.id
    outbound_headers["X-On-Behalf-Of"] = principal.user      # if the upstream supports it
    outbound_headers["User-Agent"]    = f"mcp-proxy/{PROXY_VERSION}"

    # 7. Call the upstream, with timeout, retry, and mTLS egress identity.
    try:
        upstream = await egress_client.request(
            method=cfg.upstream.method, url=url,
            headers=outbound_headers,
            json=inputs if cfg.upstream.method != "GET" else None,
            timeout_ms=cfg.upstream.timeout_ms,
            mtls_identity=cfg.upstream.mtls_identity,
        )
    except UpstreamTimeout:
        audit.decision = "upstream_timeout"
        return mcp_error("upstream_timeout", audit=audit)
    finally:
        secret.close()                                      # best-effort zero-ize

    # 8. Response mediation — schema check first, then redact.
    body = upstream.json()
    try:
        jsonschema_validate(body, cfg.response_schema)
    except SchemaError as e:
        audit.decision = "response_schema_violation"
        return mcp_error("upstream_error", detail="schema", audit=audit)

    body = redact(body, cfg.redaction, principal.tenant_id)
    strip_legacy_auth_echo(body)                            # some legacy APIs echo auth headers back

    # 9. Error normalization: upstream HTTP → MCP error taxonomy.
    if upstream.status >= 400:
        return mcp_error_from_mapping(cfg.error_mapping, upstream.status, body, audit=audit)

    audit.decision = "ok"
    audit.upstream_status = upstream.status
    audit_log.emit(audit)
    return McpResponse(content=body)
```

### 2.4 Secret handling rules (the part that is easy to get wrong)

- **Secrets live in a KMS / secrets manager**, referenced by `secret_ref` with an explicit version (`.../v7`, not "latest"). The proxy pins versions so a rotation is an intentional config change, not a surprise.
- The proxy obtains secrets via a workload identity (mTLS or OIDC federation), never a long-lived service-account token held in app config.
- **Secrets are never logged.** The request logger and the audit logger both run a redaction pass that blanks any value that matches the live secret material and any known secret-looking header (`Authorization`, `X-API-Key`, `Cookie`).
- **Secrets never cross the response boundary.** `strip_legacy_auth_echo` removes `Set-Cookie`, `WWW-Authenticate`, and any header the proxy had added. Response body redaction covers any field whose schema labels it `"x-secret": true`.
- **Scope of access**: each `secret_ref` is readable only by the proxy's workload identity, scoped to the specific tool config. The same proxy running two tools cannot read the other tool's secret.
- **Rotation** is a config change (bump the version suffix), picked up on next reload. The proxy supports graceful dual-version reads for a rotation window so no in-flight call fails.
- **Break-glass**: registry status `blocked` on the server causes the proxy to refuse all calls and to drop its secret handles.

### 2.5 Outbound auth kinds (what `build_outbound_auth` does)

| `auth.kind` | Behavior | Notes |
|---|---|---|
| `api_key_header` | Sets `{header}: {secret}` | Most common for internal legacy APIs. Pin the header name. |
| `basic` | Sets `Authorization: Basic base64(user:password)` | `secret_ref` resolves to a user+password struct. |
| `bearer_static` | Sets `Authorization: Bearer {secret}` | For static tokens only; never for user tokens. |
| `hmac` | Computes `signature = HMAC(secret, canonical(method, path, headers, body, timestamp))` and sets scheme-specific headers | Supports AWS SigV4-style and proprietary schemes; test vectors in config. |
| `oauth2_client_credentials` | Fetches and caches a bearer from the legacy IdP using client credentials | Token cache per tool config; proxy owns refresh; honors `expires_in`. |
| `signed_url` | Builds a pre-signed URL for the upstream request | For blob stores; pass the URL to the upstream call without extra auth headers. |

All kinds share two invariants: the secret material is scoped to the stack frame that signs the outbound request, and the signing step is the *only* place the material is read in cleartext.

### 2.6 Mutating-tool extras

For any tool with `side_effect_class != "read-only"` in the registry:

- `inbound.require_pop: true` — the inbound narrow token must carry DPoP or mTLS binding (exercise 02).
- **Idempotency keys** are required: the proxy accepts `Idempotency-Key` in the MCP call and either passes it through to a legacy API that supports idempotency, or stores the pair `(key, hash(result))` in a short-TTL cache and short-circuits duplicates at the proxy. This dovetails with the resume logic in mod-402 exercise 03.
- **Approval gating** — if the registry's `scopes.requires_approval` is set, the proxy refuses the call unless a `human.approval_id` is present and still valid in the approvals service.
- **Compensating action hint** — `side_effect_class: mutating-reversible` tools MUST declare a compensating tool name in config so the policy plane and the agent runtime can offer "undo" in the agent UX.

### 2.7 Observability contract

Every call emits:

- a **trace span** `mcp.proxy.<tool_name>` with attributes `tenant.id`, `user.id`, `actor.id`, `server.id`, `tool.name`, `scope.*`, `upstream.status`, `decision`, `error.code` (when applicable);
- a **metric** `mcp_proxy_calls_total{tool, tenant, decision, outcome}` and `mcp_proxy_latency_seconds` histogram, labeled with `upstream_status` bucket;
- an **audit record** (append-only) with the same fields plus `token.jti`, `idempotency_key` (when present), `approval_id` (when present), and `secret_version` (which KMS version the upstream auth used — invaluable in incident response).

Logs and audit are the same pipeline the rest of the platform uses; the proxy does not invent a sidecar store.

### 2.8 Threat-model quick-check (what each control stops)

| Threat (ATLAS-flavored) | Control |
|---|---|
| Credential access via agent exfiltration | Secrets never leave the proxy; agent sees reference only |
| Confused deputy (gateway asks for X on behalf of Y) | Audience + scope + `act` claim enforced on inbound |
| Token replay on mutating call | DPoP / mTLS binding required for non-read-only |
| Prompt-injected argument like `account_id=../../admin` | JSON schema + path-template allowlist + egress allowlist |
| Legacy API echoes a secret back | Response redaction + `strip_legacy_auth_echo` |
| Rate abuse | Per-tenant and per-session rate limits with explicit error |
| Supply-chain / rogue tool | Registry `manifest_hash` + proxy config version must match |
| Insider adds a method we never reviewed | Method + path allowlist; schema change is a config-reviewed change |
| Lost response data | Response schema validation + error mapping, not raw passthrough |

The threat list is deliberately framed in terms of MITRE ATLAS tactics and NIST AI RMF MANAGE controls so the proxy's job is auditable in those vocabularies.

---

## 3. Decision rationale (what we chose and what we rejected)

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Who holds the legacy secret | The proxy, via KMS, scoped per tool config | The agent, passed through at call time | Secrets must never be on the agent's side; one leaked agent must not spill N vendors. |
| Translation point | Proxy translates MCP-OAuth → legacy auth | Each MCP server rolls its own | Centralizes audit, PoP handling, and secret rotation; keeps agent/runtime invariants uniform. |
| Config shape | Declarative YAML per tool, versioned alongside registry entry | Code-per-tool | Config review is a flat review; code review for 50 tools is not. |
| Secret references | KMS URI with explicit version | Mount-as-file or env var | Explicit versions make rotation an intentional, reviewable change. |
| Method allowlist | Enforced; no arbitrary URL from args | "Trust the schema" | Prompt-injection via path arguments is a well-documented failure mode. |
| Response handling | Schema-validate then redact | Pass through | Legacy APIs leak more than they should; you need both checks. |
| Error taxonomy | Normalize to MCP error codes | Passthrough HTTP codes | Agent code can reason about `rate_limited` and `upstream_unauthorized`; HTTP 429 is opaque. |
| Idempotency | Proxy-side cache + passthrough header | "The tool is idempotent, trust it" | Many legacy APIs aren't; duplicate side effects are precisely the resume failure mode mod-402 exercise 03 avoids. |

---

## 4. Validation steps

A submission passes review when the reviewer can walk the following against the learner's artifact:

1. **Config + registry alignment.** Pick one of the learner's tool configs. Its `scopes_required`, `audience`, and `side_effect_class` match the corresponding registry entry (exercise 01). A mismatch is a hard failure.
2. **Token walk.** Reviewer forges a token with (a) wrong audience, (b) missing scope, (c) no PoP on a mutating tool. For each, the proxy refuses with a distinct, loggable reason. The learner can point to the line that denies.
3. **Secret boundary.** Reviewer greps logs and audit records for the configured secret material. Zero hits. A test case fakes an upstream that echoes the auth header; the proxy strips it.
4. **Path safety.** Reviewer calls the tool with `account_id` = `"../../admin"`. The proxy rejects at input schema or URL rendering; the upstream is not reached.
5. **Rate limit.** Reviewer bursts above the per-session cap; the proxy returns `rate_limited` and the audit has `decision="rate_limited:session"`.
6. **Response redaction.** Reviewer stubs an upstream response containing a field the config labels PII; the client receives a redacted (or hashed) value.
7. **Error mapping.** Upstream returns 401 (expired legacy secret). Proxy returns `upstream_unauthorized`, audit pages the operator (operator_hint fires), the client is not told "your token was bad" (which would be false).
8. **Idempotency.** Reviewer replays the same mutating call with the same `Idempotency-Key`. Only one upstream side effect occurs.
9. **Rotation.** Reviewer rotates the KMS secret version in config; in-flight and new calls succeed; no restart required.
10. **Block.** Reviewer flips the registry entry to `blocked`. Proxy refuses within minutes-scale TTL of its registry cache; no new upstream calls.
11. **Observability.** Reviewer finds one span, one metric increment, and one audit record per call, with `secret_version` populated and no raw secret.
12. **Standards mapping.** Learner can name at least one ATLAS tactic and one NIST RMF MANAGE control that each mediation stage addresses.

---

## 5. Rubric (grading)

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Inbound authz | Accepts any token | Checks issuer + scope | Full audience + scope + PoP + `act` chain |
| Secret handling | Cleartext in config or logs | KMS but "latest" / no scoping | KMS with explicit version + per-tool scope + zero-ize + log redaction |
| Egress safety | Any URL, any egress | Allowlist exists, not enforced | Egress allowlist + path template + method pin, all enforced |
| Input mediation | No schema | Schema but no scanner | Schema + variable allowlist + input scan, all enforced |
| Response mediation | Passthrough | Redact only | Schema-validate then redact + strip legacy headers + error mapping |
| Rate limiting | None | One scope | Per-tenant + per-session with explicit codes |
| Idempotency | None | Passthrough only | Passthrough + proxy-side cache for upstreams that lack it |
| Observability | Logs only | Trace + metric | Trace + metric + audit with `secret_version` and `token.jti` |
| Rotation / block | Restart required | Config reload | Zero-downtime rotation; registry `blocked` kills traffic in minutes |
| Standards mapping | None | Mentioned | Specific ATLAS tactic + NIST RMF control tied to each mediation stage |

Pass = 14/20 with no zero on secret handling, egress safety, or inbound authz.

---

## 6. Common mistakes

- **Letting the agent pass the legacy secret in the call.** Even once. This is the entire reason the proxy exists.
- **`secret_ref: "latest"`.** Rotations become invisible and un-rollbackable. Pin a version.
- **Trusting the input schema as the only URL guard.** A valid schema value `"../../admin"` still produces a bad URL. Validate schema AND render through an allowlisted template with per-variable constraints.
- **Passing upstream errors through verbatim.** Agents cannot reason over `HTTP 500 {html}`; and worse, upstream error bodies routinely include stack traces that leak. Normalize.
- **Logging the `Authorization` header in a crash path.** A stack-trace formatter that dumps request headers has leaked more secrets than any other single bug. Make the logger refuse known secret-ish headers.
- **No egress allowlist.** A prompt-injected URL turns the proxy into an SSRF primitive. Allowlist by host + port, not by regex.
- **No idempotency for mutating tools.** Any retry — human, network, or resume — creates a second charge/email/ticket.
- **Response passthrough.** The upstream's shape changes; the agent's shape breaks silently; worse, PII you never intended to expose leaks. Validate + redact.
- **Shared proxy workload identity across tools.** Breaks blast-radius separation; one compromised tool config can read every other secret.
- **No kill switch.** The proxy must respect registry `blocked`; without it, incident response reduces to "redeploy".

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- IETF OAuth 2.1 (draft) — https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/
- RFC 8693 — OAuth 2.0 Token Exchange — https://www.rfc-editor.org/rfc/rfc8693
- RFC 9449 — OAuth 2.0 Demonstrating Proof-of-Possession (DPoP) — https://www.rfc-editor.org/rfc/rfc9449
- OWASP Top 10 — Server-Side Request Forgery (SSRF) context — https://owasp.org/Top10/A10_2021-Server-Side_Request_Forgery_%28SSRF%29/
