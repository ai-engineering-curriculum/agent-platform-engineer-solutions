# Exercise 01 — MCP Server Registry Schema Design (Solution)

> Module: `mod-403-mcp-registry-and-tool-gateway`
> Type: design exercise (worked example + decision rationale + rubric)

---

## 1. Solution overview

The deliverable is a **registry schema** that describes every Model Context Protocol (MCP) server a platform is willing to let its agents talk to. The registry is not a documentation site — it is the **single source of truth** that the tool gateway, the policy plane (mod-405), the model router (mod-406), and the observability stack (mod-408) all read from.

A strong schema makes five things explicit:

1. **Identity and ownership** — who runs this server, who to page, who may approve changes.
2. **Protocol surface** — which MCP protocol version, which transports, what tools and resources are exposed.
3. **Authorization binding** — how a caller proves identity (handed off to exercise 02), which scopes exist, which data sensitivity tiers the server touches.
4. **Trust and lifecycle** — what review has been done, what the current status is, how deprecation and takedown happen.
5. **Operational contract** — endpoints for health and conformance (handed off to exercise 04), SLOs, rate-limit hints, blast-radius metadata.

The schema is deliberately **separate from the MCP server's own manifest**. The server advertises what it can do; the registry records what the platform *allows* and what the platform promises on top (SLOs, approvals, isolation). Both are versioned, and the registry references a specific manifest content hash so "what we certified" and "what is running" never drift silently.

---

## 2. Worked implementation

### 2.1 Entity model (the three records)

The registry stores three linked records per entry, not one blob:

| Record | What it is | Who writes it | Cardinality |
|---|---|---|---|
| **Server** | Stable identity, ownership, visibility, trust tier | Platform team, on admission | 1 per MCP server |
| **ServerVersion** | A specific, immutable release — protocol version, endpoints, manifest hash, scope catalog, approvals | Owner submits; platform certifies | N per Server |
| **Deployment** | Live binding of a `ServerVersion` to an environment (dev/staging/prod, region, tenant visibility) | Platform/SRE on rollout | M per ServerVersion |

Separation of these three records is load-bearing: a single "latest" blob cannot represent "v1.4 is certified in staging, v1.3 is certified in prod, v1.2 is deprecated but still has a tenant on a grace window" without inventing fields that fight each other.

### 2.2 Canonical JSON Schema (abridged, v1)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://platform.example/registry/mcp-server.v1.json",
  "title": "RegistryEntry",
  "type": "object",
  "required": ["server", "versions"],
  "properties": {
    "server": {
      "type": "object",
      "required": ["id", "name", "owner", "visibility", "trust_tier", "data_sensitivity"],
      "properties": {
        "id":            { "type": "string", "pattern": "^srv_[a-z0-9-]{3,48}$" },
        "name":          { "type": "string", "maxLength": 120 },
        "description":   { "type": "string", "maxLength": 1000 },
        "homepage":      { "type": "string", "format": "uri" },
        "owner": {
          "type": "object",
          "required": ["team", "oncall_channel", "contact_email"],
          "properties": {
            "team":            { "type": "string" },
            "oncall_channel":  { "type": "string" },
            "contact_email":   { "type": "string", "format": "email" },
            "escalation_channel": { "type": "string" }
          }
        },
        "visibility":   { "enum": ["internal-platform", "internal-tenant-allowlist", "cross-tenant", "public"] },
        "tenant_allowlist": { "type": "array", "items": { "type": "string" } },
        "trust_tier":   { "enum": ["T0-core", "T1-reviewed", "T2-experimental", "T3-untrusted-sandbox"] },
        "data_sensitivity": { "enum": ["public", "internal", "confidential", "restricted-pii", "regulated"] },
        "categories":   { "type": "array", "items": { "type": "string" } },
        "created_at":   { "type": "string", "format": "date-time" },
        "labels":       { "type": "object", "additionalProperties": { "type": "string" } }
      }
    },
    "versions": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": [
          "version", "protocol_version", "transport", "endpoints",
          "manifest_hash", "auth", "scopes", "status", "sbom", "approvals"
        ],
        "properties": {
          "version":         { "type": "string", "pattern": "^\\d+\\.\\d+\\.\\d+$" },
          "protocol_version":{ "type": "string",
                               "description": "MCP protocol version string the server implements, e.g. a dated version identifier from the MCP spec." },
          "transport": {
            "type": "array",
            "items": { "enum": ["stdio", "streamable-http", "websocket"] },
            "minItems": 1
          },
          "endpoints": {
            "type": "object",
            "properties": {
              "base_url":   { "type": "string", "format": "uri" },
              "health_url": { "type": "string", "format": "uri" },
              "metrics_url":{ "type": "string", "format": "uri" }
            }
          },
          "manifest_hash":   { "type": "string", "pattern": "^sha256:[a-f0-9]{64}$",
                               "description": "SHA-256 of the exact tool/resource manifest the server advertises at startup." },
          "tool_catalog": {
            "type": "array",
            "items": {
              "type": "object",
              "required": ["name", "scopes_required", "side_effect_class"],
              "properties": {
                "name":                { "type": "string" },
                "description":         { "type": "string" },
                "input_schema_ref":    { "type": "string",
                                         "description": "Pointer into manifest; validated against manifest_hash." },
                "scopes_required":     { "type": "array", "items": { "type": "string" } },
                "side_effect_class":   { "enum": ["read-only", "mutating-safe", "mutating-reversible", "mutating-irreversible"] },
                "pii_touched":         { "type": "boolean" },
                "network_egress":      { "enum": ["none", "inbound-only", "outbound-platform", "outbound-internet"] }
              }
            }
          },
          "auth": {
            "type": "object",
            "required": ["mode"],
            "properties": {
              "mode":        { "enum": ["oauth2.1", "oauth2.1+token-exchange", "mtls", "signed-request", "none-sandbox-only"] },
              "issuer":      { "type": "string", "format": "uri" },
              "audience":    { "type": "string" },
              "jwks_url":    { "type": "string", "format": "uri" },
              "token_exchange_profile": { "type": "string",
                                          "description": "Reference to the scope-exchange profile defined in exercise 02." }
            }
          },
          "scopes": {
            "type": "array",
            "items": {
              "type": "object",
              "required": ["name", "description", "risk"],
              "properties": {
                "name":         { "type": "string" },
                "description":  { "type": "string" },
                "risk":         { "enum": ["low", "medium", "high", "break-glass"] },
                "requires_approval": { "type": "boolean" }
              }
            }
          },
          "slo": {
            "type": "object",
            "properties": {
              "availability_target":  { "type": "number", "minimum": 0, "maximum": 1 },
              "latency_p95_ms":       { "type": "integer", "minimum": 1 },
              "rate_limit_rps":       { "type": "integer", "minimum": 1 }
            }
          },
          "status":          { "enum": ["submitted", "in-review", "certified", "published", "deprecated", "retired", "blocked"] },
          "deprecation": {
            "type": "object",
            "properties": {
              "deprecated_at":   { "type": "string", "format": "date-time" },
              "retire_after":    { "type": "string", "format": "date-time" },
              "replacement_version": { "type": "string" }
            }
          },
          "sbom": {
            "type": "object",
            "properties": {
              "format":     { "enum": ["cyclonedx", "spdx"] },
              "artifact":   { "type": "string", "format": "uri" },
              "digest":     { "type": "string", "pattern": "^sha256:[a-f0-9]{64}$" }
            }
          },
          "provenance": {
            "type": "object",
            "properties": {
              "source_repo":     { "type": "string", "format": "uri" },
              "build_system":    { "type": "string" },
              "attestation_url": { "type": "string", "format": "uri",
                                   "description": "Build provenance attestation (e.g., SLSA / in-toto)." }
            }
          },
          "approvals": {
            "type": "array",
            "items": {
              "type": "object",
              "required": ["kind", "approver", "approved_at"],
              "properties": {
                "kind":        { "enum": ["security", "privacy", "platform", "legal"] },
                "approver":    { "type": "string" },
                "approved_at": { "type": "string", "format": "date-time" },
                "ticket":      { "type": "string" }
              }
            }
          },
          "risk_notes": { "type": "string", "maxLength": 4000 }
        }
      }
    },
    "deployments": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["version", "environment", "state"],
        "properties": {
          "version":       { "type": "string" },
          "environment":   { "enum": ["dev", "staging", "prod"] },
          "region":        { "type": "string" },
          "tenant_scope":  { "enum": ["platform", "allowlist", "all-authorized"] },
          "tenant_allowlist": { "type": "array", "items": { "type": "string" } },
          "state":         { "enum": ["rolling-out", "active", "quarantined", "rolled-back"] },
          "activated_at":  { "type": "string", "format": "date-time" }
        }
      }
    }
  }
}
```

### 2.3 Field-by-field rationale (the parts that are not self-evident)

- **`server.id` is opaque and never reused.** Prevents accidental collision when a team retires a server and a new one takes the same name.
- **`trust_tier`** is the fast knob that mod-405 reads to apply default policy. T0 means platform-operated and audited; T3 means only reachable from a sandbox agent with no user data.
- **`data_sensitivity`** is independent of `trust_tier`. A T1-reviewed server may still touch restricted PII, which escalates review requirements.
- **`protocol_version`** is captured per `ServerVersion` so a client (the gateway) can refuse to talk to a server advertising an unknown spec dialect, instead of silently negotiating.
- **`manifest_hash`** pins the exact tool set that was reviewed. The gateway fetches the manifest at runtime and refuses the connection if the hash does not match (defense against a server that quietly adds a `delete_everything` tool post-review).
- **`tool_catalog[].side_effect_class`** is mandatory. The policy plane uses it to decide which tools can run without user approval, which trigger step-up auth, and which require a dry-run confirmation turn.
- **`scopes_required`** is per-tool, not per-server. This is what makes narrow scope exchange (exercise 02) possible — the gateway asks for only the scopes the called tool actually needs.
- **`auth.audience`** must match the audience claim the MCP server will enforce; the registry is the single place this is declared, which is how we prevent token confusion across servers.
- **`approvals`** is a list of typed sign-offs with timestamps, not a single boolean. Different reviewers have different mandates; the record keeps who approved what.
- **`sbom` + `provenance`** are required for any tier above T3. Build provenance is what lets the platform respond to a supply-chain alert ("which registry entries contain package X at version Y?").
- **`deployments`** separates certification from rollout. A version can be `certified` but not yet `active` in prod; and a version can be `quarantined` without changing its certification status.

### 2.4 Lifecycle state machine

```
          submit                   security + privacy review passes
submitted ───────▶ in-review ──────────────────────────────────────▶ certified
                       │                                              │
                       │ reject                               publish │
                       ▼                                              ▼
                   (returned to owner)                          published
                                                                      │
                                                 deprecate (soft)     │
                                                      ▼               │
                                                 deprecated ◀─────────┘
                                                      │
                                                 retire window elapses
                                                      ▼
                                                   retired
                                                      │
                                  (incident / break-glass block at any state)
                                                      ▼
                                                   blocked
```

Transitions:
- `submitted → in-review` on owner submission + automated schema validation pass.
- `in-review → certified` only when every required `approvals.kind` for the tier is present.
- `certified → published` when a deployment reaches `active` state.
- `published → deprecated` is reversible within a grace window; `deprecated → retired` is not.
- `blocked` is reachable from any state and is the incident-response terminal state; only a platform admin may transition out, and the transition requires a linked ticket.

### 2.5 Trust-tier policy defaults (what the registry buys you)

| Tier | Example | Default policy (consumed by mod-405) |
|---|---|---|
| T0-core | First-party platform MCP servers (identity, observability, storage) | Available to every agent; no per-tenant allowlist |
| T1-reviewed | Vendor or team-owned servers that passed security + privacy review | Default-deny; tenants opt in; token exchange required |
| T2-experimental | Internal prototypes, dev only | Only callable from dev and staging; no PII; synthetic data only |
| T3-untrusted-sandbox | External or unverified | Only reachable from sandboxed executor (mod-404); no outbound auth tokens |

### 2.6 Example entry (abridged)

```json
{
  "server": {
    "id": "srv_calendar-corp",
    "name": "Corp Calendar",
    "owner": { "team": "productivity-platform",
               "oncall_channel": "#productivity-oncall",
               "contact_email": "productivity-oncall@example.com" },
    "visibility": "internal-tenant-allowlist",
    "tenant_allowlist": ["tenant_acme", "tenant_globex"],
    "trust_tier": "T1-reviewed",
    "data_sensitivity": "confidential",
    "categories": ["productivity", "scheduling"]
  },
  "versions": [{
    "version": "1.4.0",
    "protocol_version": "<!-- needs-research: current MCP protocol version identifier the server targets -->",
    "transport": ["streamable-http"],
    "endpoints": {
      "base_url":   "https://mcp.calendar.example/v1",
      "health_url": "https://mcp.calendar.example/v1/health",
      "metrics_url":"https://mcp.calendar.example/v1/metrics"
    },
    "manifest_hash": "sha256:9a0f...e21c",
    "tool_catalog": [
      { "name": "calendar.freebusy",      "scopes_required": ["calendar.read"],
        "side_effect_class": "read-only",            "pii_touched": true,
        "network_egress": "outbound-platform" },
      { "name": "calendar.create_event",  "scopes_required": ["calendar.write"],
        "side_effect_class": "mutating-reversible",  "pii_touched": true,
        "network_egress": "outbound-platform" },
      { "name": "calendar.cancel_event",  "scopes_required": ["calendar.write"],
        "side_effect_class": "mutating-reversible",  "pii_touched": true,
        "network_egress": "outbound-platform" }
    ],
    "auth": {
      "mode": "oauth2.1+token-exchange",
      "issuer": "https://auth.example.com",
      "audience": "mcp://srv_calendar-corp",
      "jwks_url": "https://auth.example.com/.well-known/jwks.json",
      "token_exchange_profile": "profiles/mcp-narrow-scope-v1"
    },
    "scopes": [
      { "name": "calendar.read",  "description": "Read free/busy and event metadata", "risk": "low",    "requires_approval": false },
      { "name": "calendar.write", "description": "Create and cancel events",          "risk": "medium", "requires_approval": true }
    ],
    "slo": { "availability_target": 0.995, "latency_p95_ms": 500, "rate_limit_rps": 20 },
    "status": "published",
    "sbom": { "format": "cyclonedx",
              "artifact": "https://artifacts.example/calendar-mcp/1.4.0/sbom.json",
              "digest": "sha256:2bd4...aa11" },
    "provenance": {
      "source_repo": "https://git.example/productivity/calendar-mcp",
      "build_system": "internal-ci",
      "attestation_url": "https://attest.example/calendar-mcp/1.4.0"
    },
    "approvals": [
      { "kind": "security", "approver": "sec-review-bot",   "approved_at": "2025-10-14T00:00:00Z", "ticket": "SEC-4421" },
      { "kind": "privacy",  "approver": "privacy-review",   "approved_at": "2025-10-16T00:00:00Z", "ticket": "PRV-901"  },
      { "kind": "platform", "approver": "platform-council", "approved_at": "2025-10-17T00:00:00Z", "ticket": "PLT-2210" }
    ],
    "risk_notes": "Write scopes gated behind explicit per-tenant policy. PII is limited to attendee emails and event titles."
  }],
  "deployments": [
    { "version": "1.4.0", "environment": "prod", "region": "us-east-1",
      "tenant_scope": "allowlist", "tenant_allowlist": ["tenant_acme", "tenant_globex"],
      "state": "active", "activated_at": "2025-10-18T14:03:11Z" }
  ]
}
```

### 2.7 Non-schema constraints (platform integrity rules)

The schema defines shape; a validator enforces cross-field rules:

- `auth.mode == "none-sandbox-only"` is only legal if every deployment has `environment != "prod"` and the server's `trust_tier` is `T3-untrusted-sandbox`.
- `data_sensitivity ∈ {restricted-pii, regulated}` requires at least a `privacy` approval.
- `trust_tier` above `T3` requires `sbom` and `provenance`.
- `visibility == "cross-tenant"` requires a `platform` approval and a non-empty `risk_notes`.
- `manifest_hash` MUST be present; the gateway verifies at every connect.
- Any tool with `side_effect_class == "mutating-irreversible"` MUST declare `requires_approval: true` on at least one of its `scopes_required`.

---

## 3. Decision rationale (what we chose and what we rejected)

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Granularity | Server / ServerVersion / Deployment | One flat record | "Latest" blobs cannot represent "certified in staging, deprecated in prod, grace-window for tenant X" without inventing contradictory fields. |
| Manifest trust | Registry pins `manifest_hash`; gateway verifies | "Trust what the server returns at connect time" | Prevents a reviewed server from silently adding dangerous tools post-review. |
| Scope location | Per-tool, not per-server | Server-wide scope | Enables narrow token exchange (exercise 02) and least-privilege policy (mod-405). |
| Approvals | Typed list of (kind, approver, ticket, time) | Single boolean "approved" | Different reviewers have different mandates; audit trail must show who approved what. |
| Trust tier vs sensitivity | Two independent fields | One combined "risk score" | Operational trust (who runs it, how well) is orthogonal to data classification. Combining them silently hides one. |
| Deprecation | Explicit `deprecated` state with retire date and replacement | Just flip a boolean | Tenants need notice; policy can nudge callers toward the replacement; retire is destructive. |
| Block path | `blocked` terminal, reachable from any state | "Delete the entry" | Incidents need an audit trail of who blocked and why; deletion erases that. |
| SBOM / provenance | Required above T3 | Optional everywhere | Supply-chain response ("is CVE-X in any registered server?") is only possible with an SBOM graph. |

---

## 4. Validation steps

A submission passes review when:

1. **Schema validates.** A sample entry — realistic enough to include all required fields — validates against the learner's JSON Schema with a standards-compliant validator (Draft 2020-12 or newer).
2. **Three records are distinguishable.** Reviewer asks "where would you express 'v1.4 certified but only rolling out to tenant_acme in us-east-1'?" The learner points at `ServerVersion` + `Deployment`, not a single field.
3. **Manifest pinning is enforced.** Reviewer asks "what prevents a server from adding a new tool after review?" Learner names `manifest_hash` and the gateway-side check.
4. **Scope location passes the least-privilege walk-through.** Reviewer picks one tool from the sample and traces which scopes the gateway should request. The learner answers from `tool_catalog[].scopes_required`, not a server-wide field.
5. **Trust tier → policy mapping exists.** Learner can say, for each tier, what defaults the policy plane applies.
6. **Lifecycle covers deprecation and incident.** Learner diagrams the state machine and names `blocked` as reachable from any state.
7. **Tenant isolation is explicit.** `visibility` and `tenant_allowlist` together can represent "only tenant_acme can see this server." Reviewer confirms the gateway filters on these fields.
8. **Cross-field rules are stated.** At least three of the integrity rules in §2.7 are present (or equivalent).
9. **Standards mapping is present.** The entry's `data_sensitivity`, `approvals`, and `trust_tier` are explicitly tied to the governance intent of the NIST AI RMF (GOVERN / MAP / MANAGE functions); at least one MITRE ATLAS tactic (e.g., initial-access-via-tool, exfiltration-via-tool) is referenced in the `risk_notes` expectations.

---

## 5. Rubric (grading)

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Entity model | One flat blob | Server + Version only | Server / Version / Deployment with clear separation |
| Required-field coverage | Missing identity or auth | Has identity + auth but no tool catalog | Full surface including tool catalog, scopes, SLO, SBOM, provenance, approvals |
| Manifest integrity | Not addressed | Hash present but not enforced | Hash present, gateway-side verification described |
| Scope granularity | Server-wide only | Per-tool scopes without risk tier | Per-tool scopes + per-scope risk + approval flag |
| Trust tier + sensitivity | Single risk score | Two fields but overlapping | Two orthogonal fields with policy mapping |
| Lifecycle | Statuses listed | State machine shown | Full transitions incl. `blocked` and deprecation grace |
| Tenant isolation | Not represented | Allowlist field exists | Visibility + allowlist with gateway filter rule |
| Cross-field integrity | None | Two or fewer rules | Three or more, including the sandbox-only and PII rules |
| Standards mapping | None | Mentioned generically | Specific NIST RMF function tied to specific fields; ATLAS tactic example in risk_notes expectations |

Pass = 12/18 with no zero on entity model, manifest integrity, or scope granularity.

---

## 6. Common mistakes

- **One record per server.** Folding version and deployment into the server record forces fields like `status_in_prod` and `status_in_staging` that fight each other and lose rollout state.
- **Trusting the server's self-advertised tool list at connect time.** Without `manifest_hash`, a server can add a new tool between review and run. Pin the hash; verify at connect.
- **Server-wide scopes.** Collapsing scopes to the server level forces the gateway to request the union of scopes any tool needs; a read-only query ends up carrying write scope.
- **Single `approved: true` boolean.** No audit trail. Replace with a typed list.
- **Mixing trust tier and data sensitivity.** A well-run server can still handle restricted data. Keeping the fields separate lets the policy plane reason about both.
- **Soft-deletes instead of `retired`.** Deleting entries erases history the IR team needs. Make retirement a state.
- **No `blocked` state.** When a server is implicated in an incident, the fastest safe action is a one-field flip to block all traffic; if you have to delete the record, you lose that lever.
- **SBOM-optional for anything above sandbox.** Supply-chain response is impossible without it; retrofitting after the first CVE storm is painful.
- **Treating the registry as documentation.** If the gateway, policy plane, and router don't read from it, it rots; make the registry the enforced source of truth.

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
