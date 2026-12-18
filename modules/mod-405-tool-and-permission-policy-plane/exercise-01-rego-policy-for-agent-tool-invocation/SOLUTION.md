# Exercise 01 — Rego Policy for Agent Tool Invocation (Solution)

> Module: `mod-405-tool-and-permission-policy-plane`
> Type: design + implementation exercise (worked Rego policy + decision rationale + rubric)

---

## 1. Solution overview

The deliverable is a **Rego/OPA policy bundle** that the tool gateway evaluates on every agent tool call to produce a `permit | deny | step_up` decision plus a structured reason. The policy sits between the registry (mod-403 exercise 01, which says what the platform is willing to run) and the data boundary policies (exercise 02, which says who can touch what).

The policy answers a single question per request:

> Given this `principal` (user + agent + workload identity), may it invoke `tool` on `server` with `arguments` in `context`?

Four properties drive the design:

1. **Default-deny.** An unmatched request is a `deny`, never an "allow if nothing says no".
2. **Structured input, structured output.** Input is a typed JSON document; output is `{allow, obligations[], reasons[]}`. The gateway acts on the structure, not on a boolean.
3. **No I/O from inside the policy.** All facts the policy needs (registry entry, tenant config, user consents, break-glass flags) are either pushed into `input` by the gateway or pulled via OPA's `data` document from pre-fetched bundles. Rego never calls out at decision time.
4. **Every decision is logged.** The decision log carries the full input snapshot, the matched rule path, and the output. This is the source of truth for audit, incident response, and the regression harness in exercise 04.

The reference bundle expresses rules in layers so a learner can reason about them independently: identity gates, tenant isolation, tool-side-effect class, risk-based step-up, break-glass, and data-sensitivity floor.

---

## 2. Worked implementation

### 2.1 Input contract (what the gateway sends to OPA)

```json
{
  "request": {
    "id": "req_01HV...",
    "received_at": "2026-02-14T22:01:03Z",
    "tool": {
      "server_id": "srv_calendar-corp",
      "server_version": "1.4.0",
      "name": "calendar.cancel_event",
      "side_effect_class": "mutating-reversible",
      "scopes_required": ["calendar.write"],
      "pii_touched": true,
      "network_egress": "outbound-platform",
      "data_sensitivity": "confidential",
      "trust_tier": "T1-reviewed"
    },
    "arguments_summary": {
      "event_owner_tenant": "tenant_acme",
      "attendee_count": 3,
      "contains_external_attendees": false
    }
  },
  "principal": {
    "user": {
      "id": "user_1234",
      "tenant_id": "tenant_acme",
      "roles": ["staff"],
      "mfa_age_seconds": 420,
      "step_up_satisfied": false
    },
    "agent": {
      "id": "agent_calendar-assist",
      "version": "2026.02.1",
      "runtime_profile": "paved-road-prod",
      "sandboxed": false
    },
    "workload": {
      "spiffe_id": "spiffe://platform.example/ns/prod/sa/tool-gateway",
      "svid_age_seconds": 900,
      "attested": true
    }
  },
  "context": {
    "environment": "prod",
    "region": "us-east-1",
    "business_hours_local": true,
    "incident_mode": false,
    "gateway_build": "gw-2026.02.1"
  }
}
```

Only the gateway may populate this input. Fields like `step_up_satisfied` and `attested` come from signed assertions the gateway validated upstream; the policy trusts them because the gateway's SPIFFE identity (exercise 03) is itself part of the input and is verified before OPA is even called.

### 2.2 Data document (bundled facts the policy reads)

OPA loads these as `data.*` through a bundle refreshed every few minutes:

```
data.registry.servers[server_id]           # projection of the registry (mod-403)
data.tenants[tenant_id].policy             # per-tenant overrides, consent, allowlists
data.scopes.catalog                        # risk tier per scope
data.breakglass.active[tenant_id]          # ticket-backed temporary overrides
data.blocklists.tools                      # emergency deny-list (set by security)
```

The gateway never inlines these into `input` — if it did, a buggy gateway could silently widen policy. Bundle-sourced data is the trust root for facts; input is the per-request diff.

### 2.3 Policy modules (Rego)

The reference bundle is split into focused modules under `package agent.toolcall` (all rules use a shared default). The main decision module composes them:

```rego
# policy/toolcall/main.rego
package agent.toolcall

default allow := false

# Public API — the gateway reads only `decision`.
decision := {
  "allow": allow,
  "reasons": reasons,
  "obligations": obligations,
}

# A request is allowed only if every mandatory gate passes AND no explicit deny fires.
allow if {
  gate_identity
  gate_tenant_boundary
  gate_blocklist
  gate_tool_contract
  gate_data_sensitivity
  gate_environment
  gate_step_up
  count(explicit_denies) == 0
}

# All reasons that applied, pass or fail, for the decision log.
reasons := array.concat(pass_reasons, deny_reasons)
```

#### Identity gate

```rego
# policy/toolcall/identity.rego
package agent.toolcall

gate_identity if {
  input.principal.workload.attested == true
  input.principal.workload.svid_age_seconds <= 3600
  startswith(input.principal.workload.spiffe_id, "spiffe://platform.example/")
  input.principal.user.id != ""
  input.principal.agent.id != ""
}

deny_reasons contains reason if {
  not gate_identity
  reason := {
    "code": "identity.weak",
    "detail": "workload not attested, SVID stale, or principal fields missing",
  }
}
```

The `svid_age_seconds` ceiling turns a long-lived or replayed identity into an auto-deny. The `startswith` on the trust domain stops a token from a sibling cluster talking to the wrong policy plane.

#### Tenant boundary

```rego
# policy/toolcall/tenant.rego
package agent.toolcall

gate_tenant_boundary if {
  server := data.registry.servers[input.request.tool.server_id]
  server.visibility == "internal-platform"
}

gate_tenant_boundary if {
  server := data.registry.servers[input.request.tool.server_id]
  server.visibility == "internal-tenant-allowlist"
  input.principal.user.tenant_id == input.request.arguments_summary.event_owner_tenant
  input.principal.user.tenant_id in server.tenant_allowlist
}

deny_reasons contains reason if {
  server := data.registry.servers[input.request.tool.server_id]
  server.visibility == "internal-tenant-allowlist"
  input.principal.user.tenant_id != input.request.arguments_summary.event_owner_tenant
  reason := {
    "code": "tenant.cross_boundary_data",
    "detail": sprintf("principal tenant %v != argument tenant %v",
      [input.principal.user.tenant_id, input.request.arguments_summary.event_owner_tenant]),
  }
}
```

The second clause enforces the two-tenant check that a single `tenant_allowlist` lookup alone cannot: the *caller's* tenant must match the *data's* tenant. Cedar (exercise 02) carries the authoritative data-boundary logic; Rego here surfaces it as an early gate so no unnecessary token exchange or egress happens for an obvious cross-tenant call.

#### Blocklist (break-glass deny)

```rego
# policy/toolcall/blocklist.rego
package agent.toolcall

gate_blocklist if {
  not data.blocklists.tools[input.request.tool.server_id]
  not data.blocklists.tools[sprintf("%s:%s",
    [input.request.tool.server_id, input.request.tool.name])]
}

explicit_denies contains reason if {
  key := sprintf("%s:%s",
    [input.request.tool.server_id, input.request.tool.name])
  entry := data.blocklists.tools[key]
  reason := {
    "code": "blocklist.tool",
    "detail": entry.reason,
    "ticket": entry.ticket,
  }
}
```

Separating `gate_*` (pre-conditions) from `explicit_denies` (positive refusals) keeps the decision log unambiguous: a blocklist hit shows up as a reason, not as a missing precondition.

#### Tool contract (scopes + side-effect posture)

```rego
# policy/toolcall/tool_contract.rego
package agent.toolcall

gate_tool_contract if {
  server := data.registry.servers[input.request.tool.server_id]
  version := server.versions[input.request.tool.server_version]
  tool := version.tool_catalog[input.request.tool.name]

  # Exact manifest match: the request's declared scopes equal the registry's.
  set(input.request.tool.scopes_required) == set(tool.scopes_required)

  # Side-effect class must match the registry (gateway may not relabel).
  input.request.tool.side_effect_class == tool.side_effect_class
}

deny_reasons contains reason if {
  server := data.registry.servers[input.request.tool.server_id]
  version := server.versions[input.request.tool.server_version]
  tool := version.tool_catalog[input.request.tool.name]
  input.request.tool.side_effect_class != tool.side_effect_class
  reason := {"code": "tool.side_effect_mismatch",
             "detail": "gateway asserted a weaker side-effect class than registry"}
}
```

Pinning the manifest-declared `side_effect_class` prevents a buggy or malicious gateway from calling a mutating tool through the "read-only" fast path.

#### Data sensitivity floor

```rego
# policy/toolcall/data_sensitivity.rego
package agent.toolcall

sensitivity_rank := {
  "public": 0, "internal": 1, "confidential": 2,
  "restricted-pii": 3, "regulated": 4,
}

gate_data_sensitivity if {
  tool_level := sensitivity_rank[input.request.tool.data_sensitivity]
  principal_level := sensitivity_rank[data.tenants[input.principal.user.tenant_id].policy.max_sensitivity]
  tool_level <= principal_level
}

deny_reasons contains reason if {
  not gate_data_sensitivity
  reason := {"code": "data.sensitivity_over_tenant_cap",
             "detail": sprintf("tool class %v exceeds tenant cap %v",
               [input.request.tool.data_sensitivity,
                data.tenants[input.principal.user.tenant_id].policy.max_sensitivity])}
}
```

The tenant's `max_sensitivity` is the compliance anchor. A tenant with a `confidential` cap cannot be routed to a `restricted-pii` tool regardless of role.

#### Environment gate

```rego
# policy/toolcall/environment.rego
package agent.toolcall

gate_environment if {
  input.request.tool.trust_tier == "T0-core"
}

gate_environment if {
  input.request.tool.trust_tier == "T1-reviewed"
  input.context.environment in {"dev", "staging", "prod"}
}

gate_environment if {
  input.request.tool.trust_tier == "T2-experimental"
  input.context.environment in {"dev", "staging"}
}

gate_environment if {
  input.request.tool.trust_tier == "T3-untrusted-sandbox"
  input.principal.agent.sandboxed == true
}
```

T3 tools are only callable from an agent whose runtime is already sandboxed (mod-404). The policy will not, for example, let a paved-road agent call an untrusted MCP server directly.

#### Step-up (risk-based)

```rego
# policy/toolcall/stepup.rego
package agent.toolcall

step_up_required if {
  input.request.tool.side_effect_class == "mutating-irreversible"
}

step_up_required if {
  input.request.tool.side_effect_class == "mutating-reversible"
  input.request.tool.data_sensitivity in {"restricted-pii", "regulated"}
}

step_up_required if {
  input.request.arguments_summary.contains_external_attendees == true
  input.request.tool.pii_touched == true
}

gate_step_up if {
  not step_up_required
}

gate_step_up if {
  step_up_required
  input.principal.user.step_up_satisfied == true
  input.principal.user.mfa_age_seconds <= 900
}

obligations contains ob if {
  step_up_required
  not input.principal.user.step_up_satisfied
  ob := {
    "kind": "step_up",
    "mfa_max_age_s": 900,
    "reason_for_user": "This action requires fresh authentication.",
  }
}

deny_reasons contains reason if {
  step_up_required
  input.principal.user.step_up_satisfied == true
  input.principal.user.mfa_age_seconds > 900
  reason := {"code": "stepup.stale", "detail": "MFA age exceeds 900s"}
}
```

An unmet step-up produces an obligation, not a deny. The gateway reads `obligations`, triggers a step-up flow, and re-evaluates — this is how "deny with instructions" is modeled in OPA without turning the decision into a tri-state everywhere.

### 2.4 Decision output (what the gateway reads)

```json
{
  "allow": false,
  "reasons": [
    {"code": "identity.pass"},
    {"code": "tenant.pass"},
    {"code": "blocklist.pass"},
    {"code": "tool.contract.pass"},
    {"code": "data.sensitivity.pass"},
    {"code": "environment.pass"},
    {"code": "stepup.required"}
  ],
  "obligations": [
    {"kind": "step_up", "mfa_max_age_s": 900,
     "reason_for_user": "This action requires fresh authentication."}
  ]
}
```

The gateway's rule for the output is simple:

- `allow == true, obligations == []` → forward the call.
- `allow == false, obligations != []` → initiate obligations (step-up, consent, dry-run) and re-query.
- `allow == false, obligations == []` → return a structured 403 to the agent with the first non-pass reason surfaced as `deny_code`.

### 2.5 Break-glass (allow-list override)

Break-glass is modeled as a **scoped widening** of a specific deny reason for a specific principal, bounded by time and ticket:

```rego
# policy/toolcall/breakglass.rego
package agent.toolcall

# Overrides a specific deny_code for a specific tenant for a limited window.
breakglass_applies if {
  bg := data.breakglass.active[input.principal.user.tenant_id]
  bg.ticket != ""
  bg.not_after >= input.request.received_at
  bg.unblocks_code == first_deny_code
  input.principal.user.id in bg.principal_allowlist
}

first_deny_code := code if {
  some d in deny_reasons
  code := d.code
}

# Break-glass does NOT bypass identity, blocklist, or environment gates.
allow if {
  gate_identity
  gate_blocklist
  gate_environment
  breakglass_applies
}
```

Break-glass never overrides identity, blocklist, or environment gates. It only reopens narrow denies (e.g., `stepup.stale` during an incident) under an auditable ticket. The data feed is owned by security, not by the on-call engineer.

### 2.6 Decision log schema

```json
{
  "ts": "2026-02-14T22:01:03Z",
  "request_id": "req_01HV...",
  "policy_bundle_rev": "sha256:...",
  "input": { "...": "verbatim snapshot" },
  "decision": {
    "allow": false,
    "reasons": [ { "code": "stepup.required" } ],
    "obligations": [ { "kind": "step_up" } ]
  },
  "matched_rules": [
    "agent.toolcall.gate_identity",
    "agent.toolcall.gate_tenant_boundary",
    "agent.toolcall.step_up_required"
  ],
  "latency_ms": 1.7
}
```

The log is **the** regression input for exercise 04. Policy changes are evaluated by replaying historical logs against the new bundle and diffing decisions.

### 2.7 Deployment shape

- **Sidecar OPA** on every gateway pod. Local evaluation keeps the data path independent of a central service and keeps p99 decision latency under a few milliseconds.
- **Bundle service** publishes signed policy+data bundles. The gateway verifies the signature before loading; a bundle whose signature or revision ID does not match the pinned policy registry entry is rejected.
- **No ad hoc partial evaluation at the edge.** Compilation happens in CI.
- **Circuit breaker**: if OPA is unreachable, the gateway fails *closed* and returns `deny_code=policy.unavailable`. This is explicit in the gateway code, not implicit in a timeout.

### 2.8 Standards alignment

- **NIST AI RMF — MANAGE / GOVERN.** The decision log plus bundle-pinning realizes the "continuously measure and respond" expectation; each decision has an auditable, replayable record.
- **MITRE ATLAS.** Several ATLAS tactics map directly to gates here: initial-access-via-tool and persistence-via-tool are addressed by the identity gate + SVID age cap; exfiltration-via-tool is addressed by the tenant boundary gate and data-sensitivity floor; privilege-escalation-via-tool is addressed by the tool-contract pin that prevents side-effect class downgrading.
- **OWASP ML Top 10.** The per-call policy is the primary control surface for ML05 (supply chain) and ML09 (model/data poisoning) at the *tool* edge — the policy is what stops a compromised server from being invoked once the registry (mod-403) marks it blocked.

---

## 3. Decision rationale (what we chose and what we rejected)

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Default | `default allow := false` | Default allow with explicit denies | Any unmatched request must be denied; "allow unless denied" is how policy planes grow holes. |
| Output | `{allow, reasons[], obligations[]}` | A single boolean | The gateway must distinguish "no" from "no, but do step-up and ask again". |
| I/O inside policy | Forbidden | Allowed (`http.send`) | Non-determinism breaks replay and audit; latency/availability tanks. |
| Facts source | Bundle `data.*` + typed `input` | Inline everything in input | A buggy gateway that lies about facts should not be able to widen policy; bundle data is a trust root. |
| Tenancy enforcement | Dual-tenant check (principal vs argument) | Allowlist alone | Allowlist alone lets a tenant's agent touch another tenant's object if the server is cross-tenant. |
| Manifest pinning | Side-effect class and scopes pinned in policy | Trust gateway's label | Prevents the "mark it read-only" bypass. |
| Step-up | Modeled as an obligation | Modeled as a special deny code | Obligation shape lets the gateway resolve the gap without a new round of decision modeling. |
| Break-glass | Narrow, ticketed, time-bounded, security-owned | Admin toggle on the gateway | Audit-first; blast radius bounded by time; no engineer has standing power to widen. |
| Fail mode | Fail closed with explicit code | Fail open on OPA unavailability | A policy plane you can route around is decorative. |
| Deployment | Sidecar + signed bundle | Central policy service with network hop | Latency floor and availability dependency; sidecars survive control plane outages. |
| Log shape | Full input snapshot + rule path | Request ID only | Replay of historical inputs through a new bundle is the only honest way to grade changes. |

---

## 4. Validation steps

A submission passes review when:

1. **Default-deny confirmed.** Reviewer submits a request with an unknown `server_id`; policy returns `allow=false` with `reasons[].code == "tool.contract.mismatch"` (or the module's equivalent), not an unhandled branch.
2. **Tenant dual-check.** Reviewer submits a call where `principal.user.tenant_id = tenant_acme` but `arguments_summary.event_owner_tenant = tenant_globex`; policy returns `tenant.cross_boundary_data`.
3. **Side-effect pin.** Reviewer flips `input.request.tool.side_effect_class` from `mutating-reversible` to `read-only` while the registry says otherwise; policy returns `tool.side_effect_mismatch`.
4. **Step-up as obligation.** Reviewer calls a mutating-irreversible tool with `step_up_satisfied=false`; policy returns `allow=false` with an `obligations[0].kind == "step_up"`.
5. **Stale MFA deny.** Reviewer calls the same tool with `step_up_satisfied=true, mfa_age_seconds=1800`; policy returns `stepup.stale`.
6. **Trust tier + sandbox.** Reviewer calls a T3 tool from a non-sandboxed agent; policy denies with `environment.tier_sandbox_required`.
7. **Blocklist precedence.** Reviewer adds `srv_X:tool_Y` to `data.blocklists.tools`; next call returns `allow=false` with `blocklist.tool` in reasons regardless of other gates.
8. **Break-glass scope.** Reviewer activates break-glass for `tenant_acme` unblocking `stepup.stale`. A call with `tenant.cross_boundary_data` still denies; a call with only `stepup.stale` passes with an obligation noting the break-glass ticket.
9. **Fail closed.** Reviewer simulates OPA unreachable; gateway returns `policy.unavailable` deny.
10. **Replay parity.** Reviewer replays a sample log corpus through the submitted bundle and confirms the decisions match the logged outputs (ties into exercise 04).
11. **Bundle signature.** Reviewer swaps the policy bundle for an unsigned copy; the gateway refuses to load it.
12. **Standards mapping.** Learner names specific ATLAS tactics and NIST RMF functions tied to specific gates.

---

## 5. Rubric (grading)

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Default-deny posture | Default allow | Mixed defaults | Explicit `default allow := false`, every path converges |
| Input/output contract | Boolean | Allow + reasons only | Allow + reasons + obligations with gateway contract |
| Tenant isolation | Allowlist only | Allowlist + role check | Dual-tenant (principal vs argument) + allowlist + override audit |
| Tool contract pinning | None | Scopes only | Scopes + side-effect class + manifest version |
| Trust tier mapping | Not enforced | Partial (T0/T1 only) | All four tiers mapped to environment + sandbox gates |
| Step-up modeling | Deny code | Deny code with retry hint | Obligation object the gateway can act on |
| Break-glass | Inline flag anyone can flip | Security-owned toggle | Ticketed, time-bounded, scoped-to-deny-code, forbidden to override identity/blocklist |
| Fail mode | Implicit | Explicit fail-open | Explicit fail-closed with named code |
| Decision log | Boolean + timestamp | Allow + input | Full input + rule path + bundle rev + obligations |
| Standards mapping | None | Generic mention | ATLAS tactics + NIST RMF functions tied to specific gates |

Pass = 14/20 with no zero on default-deny, tool contract pinning, or fail mode.

---

## 6. Common mistakes

- **Default allow.** Easy to write, impossible to audit. Every rule has to anticipate every bad input instead of the policy rejecting unknowns by shape.
- **Trusting the gateway's self-reported side-effect class.** If the policy doesn't cross-check against the registry, a buggy gateway can treat a mutating tool as read-only and skip step-up.
- **Allowlist-only tenancy.** A cross-tenant server plus a tenant allowlist still lets tenant A touch tenant B's objects unless the policy checks both the caller tenant *and* the argument tenant.
- **Step-up as a terminal deny.** The agent sees "denied" with no path forward. Model step-up as an obligation and let the gateway resolve it.
- **Fail open on OPA unavailability.** Turns a control plane into a weather report. Fail closed; add alerting on `policy.unavailable` rate.
- **Inline break-glass flag on the gateway.** Any on-call engineer can widen policy without an audit trail. Move break-glass to a signed data feed owned by security; bind by ticket and time.
- **HTTP calls inside Rego.** Breaks replay, adds latency, adds a new availability dependency. Facts belong in bundles.
- **Logging only the decision.** Without the full input snapshot, you cannot replay historical decisions against a new bundle, which breaks exercise 04 entirely.
- **One giant rule.** Hard to review, hard to test. Break into gates and compose them; the decision log then shows which gate decided.
- **Treating risk tier and data sensitivity as one dimension.** A well-run server can still handle restricted data; keep the two orthogonal.
- **Blocklist as a deny-reason ordering accident.** Make the blocklist an `explicit_denies` set; don't rely on rule order.
- **No signature on bundles.** A compromised artifact store becomes a policy bypass. Verify at load.

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- Open Policy Agent documentation (Rego language, bundles, decision logs) — https://www.openpolicyagent.org/docs/
