# Exercise 02 — Cedar ABAC for a Per-Tenant Data Boundary (Solution)

> Module: `mod-405-tool-and-permission-policy-plane`
> Type: design + implementation exercise (worked Cedar schema and policies + decision rationale + rubric)

---

## 1. Solution overview

The deliverable is a **Cedar policy set** that the tool gateway (and downstream services) consult to prove that every record touched by a tool call stays inside the caller's tenant boundary. Where exercise 01's Rego bundle gates the *invocation* ("may you call this tool at all"), this Cedar policy gates the *data reach* ("every object you are about to read or write belongs to your tenant").

Cedar is well-suited for this slice of the problem:

- The policy language is strongly typed against a schema, so a cross-tenant mistake is a *schema error*, not a runtime surprise.
- Cedar's attribute-based model lets the data boundary be a *property of the resource*, not a label on the caller.
- Cedar is analyzable: the SMT-backed analysis tool can prove properties like "no principal from tenant A can ever reach a resource whose `tenant` attribute is tenant B."

The policy answers one question per authorization:

> Given this `principal` and this `action`, may it touch `resource` in `context`?

Four properties drive the design:

1. **Resource-attribute tenancy.** Every resource carries a `tenant` attribute. A `forbid` policy asserts that a principal's tenant must equal every touched resource's tenant.
2. **Forbid overrides permit.** Cedar's `forbid` policies are strictly more powerful than `permit` policies; the tenant-boundary rule is a `forbid`, not an un-granted `permit`.
3. **No implicit admin.** "Admin" roles are tenant-scoped; there is no global principal that can traverse tenancy. Platform-operations access flows through a separate audited break-glass principal.
4. **Policies are analyzable.** The policy set is small enough and the schema tight enough that `cedar validate` and `cedar analyze` can both run in CI; a PR cannot land if the solver finds a cross-tenant path.

---

## 2. Worked implementation

### 2.1 Entity schema (`schema.cedarschema.json`)

```json
{
  "AgentPlatform": {
    "entityTypes": {
      "Tenant": {
        "shape": {
          "type": "Record",
          "attributes": {
            "name": { "type": "String" },
            "data_residency": { "type": "String" },
            "max_sensitivity": { "type": "String" }
          }
        }
      },
      "User": {
        "memberOfTypes": ["Group"],
        "shape": {
          "type": "Record",
          "attributes": {
            "tenant": { "type": "Entity", "name": "Tenant" },
            "roles": { "type": "Set", "element": { "type": "String" } },
            "mfa_age_s": { "type": "Long" }
          }
        }
      },
      "Agent": {
        "shape": {
          "type": "Record",
          "attributes": {
            "owner_tenant": { "type": "Entity", "name": "Tenant" },
            "runtime_profile": { "type": "String" },
            "sandboxed": { "type": "Boolean" }
          }
        }
      },
      "Workload": {
        "shape": {
          "type": "Record",
          "attributes": {
            "spiffe_id": { "type": "String" },
            "attested": { "type": "Boolean" }
          }
        }
      },
      "Group": { "shape": { "type": "Record", "attributes": {} } },

      "Record": {
        "shape": {
          "type": "Record",
          "attributes": {
            "tenant": { "type": "Entity", "name": "Tenant" },
            "sensitivity": { "type": "String" },
            "owner": { "type": "Entity", "name": "User" },
            "shared_with_tenants": {
              "type": "Set",
              "element": { "type": "Entity", "name": "Tenant" }
            }
          }
        }
      },
      "Dataset": {
        "shape": {
          "type": "Record",
          "attributes": {
            "tenant": { "type": "Entity", "name": "Tenant" },
            "sensitivity": { "type": "String" },
            "shared_with_tenants": {
              "type": "Set",
              "element": { "type": "Entity", "name": "Tenant" }
            }
          }
        }
      },
      "ToolInvocation": {
        "shape": {
          "type": "Record",
          "attributes": {
            "server_id": { "type": "String" },
            "tool_name": { "type": "String" },
            "side_effect_class": { "type": "String" },
            "touched_tenants": {
              "type": "Set",
              "element": { "type": "Entity", "name": "Tenant" }
            }
          }
        }
      }
    },
    "actions": {
      "ReadRecord":   { "appliesTo": { "principalTypes": ["User"], "resourceTypes": ["Record"]   } },
      "WriteRecord":  { "appliesTo": { "principalTypes": ["User"], "resourceTypes": ["Record"]   } },
      "DeleteRecord": { "appliesTo": { "principalTypes": ["User"], "resourceTypes": ["Record"]   } },
      "QueryDataset": { "appliesTo": { "principalTypes": ["User"], "resourceTypes": ["Dataset"]  } },
      "InvokeTool":   { "appliesTo": { "principalTypes": ["User"], "resourceTypes": ["ToolInvocation"] } }
    }
  }
}
```

Key choices:

- `tenant` is modeled as an **entity**, not a string. An entity is referable, comparable with `==`, and typable; a string field drifts.
- `shared_with_tenants` is an explicit set on the resource. Cross-tenant *sharing* is possible, but only when the resource asserts it, not when the principal asks.
- `ToolInvocation` is a first-class resource. A tool call that touches records from multiple tenants is a policy subject in its own right (and is the hook the gateway uses when exercise 01's Rego already allowed the invocation).

### 2.2 Policies (`policies/`)

#### 2.2.1 Tenant floor (forbid, non-overridable)

```cedar
// 001_tenant_floor.cedar
// A user may never reach a resource whose tenant is different from theirs,
// except where the resource explicitly opts into cross-tenant sharing.
forbid (
  principal is User,
  action in [Action::"ReadRecord", Action::"WriteRecord",
             Action::"DeleteRecord", Action::"QueryDataset"],
  resource
)
when {
  resource.tenant != principal.tenant
}
unless {
  principal.tenant in resource.shared_with_tenants &&
  action == Action::"ReadRecord"
};
```

Notes:

- The rule is a `forbid` — Cedar resolves `forbid` ahead of every `permit`, so no permissive policy anywhere can accidentally open a hole.
- The `unless` clause is the *only* legal cross-tenant path: a resource that lists the caller's tenant in `shared_with_tenants`, and only for `ReadRecord`. Writes and deletes are never cross-tenant, ever.
- There is no "admin exception" here. Platform admins go through the break-glass principal below.

#### 2.2.2 Tool-invocation reach gate (forbid)

```cedar
// 002_tool_invocation_reach.cedar
// A tool invocation that touches tenants other than the user's own is forbidden.
forbid (
  principal is User,
  action == Action::"InvokeTool",
  resource is ToolInvocation
)
when {
  resource.touched_tenants.containsAny([principal.tenant]) == false
};

forbid (
  principal is User,
  action == Action::"InvokeTool",
  resource is ToolInvocation
)
when {
  resource.touched_tenants.contains(principal.tenant) &&
  resource.touched_tenants.contains(principal.tenant) == true &&
  // more than one tenant touched
  resource.touched_tenants.contains(principal.tenant) &&
  resource.side_effect_class != "read-only" &&
  // any touched tenant != principal.tenant
  (resource.touched_tenants - [principal.tenant]) != []
};
```

The first `forbid` rejects calls that don't include the caller's tenant at all (a rare but catastrophic sign that the gateway composed a tool invocation on the wrong behalf). The second rejects any *mutating* call that reaches into more than one tenant — mutations are always single-tenant. The second rule is the one that catches a prompt-injected agent trying to "update the meeting notes for all tenants in your allowlist."

#### 2.2.3 Sensitivity floor (forbid)

```cedar
// 003_sensitivity_floor.cedar
// A user whose tenant caps sensitivity at "confidential" may not read anything
// classified "restricted-pii" or "regulated", even inside their tenant.
forbid (
  principal is User,
  action in [Action::"ReadRecord", Action::"QueryDataset"],
  resource
)
when {
  resource.sensitivity == "restricted-pii" &&
  principal.tenant.max_sensitivity in ["public", "internal", "confidential"]
};

forbid (
  principal is User,
  action in [Action::"ReadRecord", Action::"QueryDataset"],
  resource
)
when {
  resource.sensitivity == "regulated" &&
  principal.tenant.max_sensitivity != "regulated"
};
```

Sensitivity caps are a per-tenant setting. The policy enforces them as a *floor* that no role grant can relax.

#### 2.2.4 Role-based permits (allow surface)

```cedar
// 100_read_in_tenant.cedar
permit (
  principal is User,
  action == Action::"ReadRecord",
  resource is Record
)
when {
  principal.tenant == resource.tenant &&
  "staff" in principal.roles
};

// 101_write_in_tenant.cedar
permit (
  principal is User,
  action in [Action::"WriteRecord", Action::"DeleteRecord"],
  resource is Record
)
when {
  principal.tenant == resource.tenant &&
  "editor" in principal.roles &&
  principal.mfa_age_s <= 900
};

// 110_query_in_tenant.cedar
permit (
  principal is User,
  action == Action::"QueryDataset",
  resource is Dataset
)
when {
  principal.tenant == resource.tenant &&
  ("staff" in principal.roles || "analyst" in principal.roles)
};
```

These are intentionally thin. They grant inside the tenant; the forbids above do the heavy lifting.

#### 2.2.5 Break-glass principal

```cedar
// 900_breakglass.cedar
// Cross-tenant platform operations are allowed only for a break-glass user
// explicitly listed in the "platform-breakglass" group, and only for Read.
permit (
  principal in Group::"platform-breakglass",
  action == Action::"ReadRecord",
  resource
)
when {
  // Only when the request context has an active, ticketed break-glass window.
  context has breakglass &&
  context.breakglass.ticket != "" &&
  context.breakglass.active == true
};
```

Break-glass:
- Is a `permit` scoped to a dedicated group, not a `forbid` exception; this keeps the forbid rules unsentimental.
- Requires a signed break-glass context the policy service inserts from a security-owned feed (same feed the Rego policy uses in exercise 01).
- Is read-only. No cross-tenant writes under break-glass.
- Still obeys the sensitivity floor and the single-tenant reach rule: the forbids above apply to this group too, because `forbid` wins over `permit`.

### 2.3 Entity store shape

```jsonc
// Entities handed to Cedar at decision time.
[
  { "uid": { "type": "Tenant", "id": "tenant_acme" },
    "attrs": { "name": "Acme Inc.",
               "data_residency": "us",
               "max_sensitivity": "restricted-pii" },
    "parents": [] },

  { "uid": { "type": "User", "id": "user_1234" },
    "attrs": {
      "tenant": { "type": "Tenant", "id": "tenant_acme" },
      "roles": ["staff", "editor"],
      "mfa_age_s": 420
    },
    "parents": [] },

  { "uid": { "type": "Record", "id": "rec_apple_42" },
    "attrs": {
      "tenant": { "type": "Tenant", "id": "tenant_acme" },
      "sensitivity": "confidential",
      "owner": { "type": "User", "id": "user_1234" },
      "shared_with_tenants": []
    },
    "parents": [] }
]
```

Two rules make this safe:

- The entity store is populated from authoritative systems of record (CRM for customer tenants, directory for users, catalog for datasets). It is never derived from input Cedar would then evaluate.
- The resource's `tenant` is resolved at the *storage layer* (via row-level metadata) and stamped into the entity at authorization time. A tool that looks up a record by ID and then calls Cedar cannot pass the record under a different tenant than the DB has recorded.

### 2.4 Decision context

```jsonc
{
  "action": "ReadRecord",
  "principal": { "type": "User", "id": "user_1234" },
  "resource":  { "type": "Record", "id": "rec_apple_42" },
  "context": {
    "request_id": "req_01HV...",
    "environment": "prod",
    "incident_mode": false
  }
}
```

The policy evaluator is called with just these four fields plus the entity store. Nothing in the context can override a `forbid`.

### 2.5 Analysis in CI (the part that keeps the boundary from rotting)

The policy set ships with a **property suite** that `cedar analyze` verifies on every pull request:

```text
# properties/tenant_isolation.properties

P1 (hard):
  For all principals P, resources R, actions A in {Write, Delete}:
    if principal.tenant != resource.tenant then decision is Deny.

P2 (hard):
  For all principals P, resources R:
    if principal.tenant != resource.tenant and action == QueryDataset
       then decision is Deny.

P3 (hard):
  For all users U, records R:
    if R.sensitivity == "regulated" and U.tenant.max_sensitivity != "regulated"
       then decision is Deny.

P4 (hard):
  The break-glass group grants at most ReadRecord; it never grants write.

P5 (soft):
  A role addition to a user cannot change a Deny outcome whose cause was a
  tenant-mismatch forbid.
```

Hard properties are gates. A PR that breaks P1–P4 cannot merge. Soft properties produce a review comment. The property definitions live next to the policies; adding or removing a policy forces a diff in the property verdict report.

### 2.6 End-to-end flow (Cedar + Rego + gateway)

```
agent ──invoke(tool, args)──▶ gateway
                              │
                              │  (1) Rego policy (exercise 01)
                              │       gate_identity, gate_blocklist, gate_tool_contract,
                              │       gate_environment, gate_step_up
                              │       → "allow (pending data boundary)"
                              │
                              │  (2) Resolve argument IDs to (tenant, sensitivity)
                              │       via systems of record
                              │
                              │  (3) Build Cedar request per touched entity, OR one
                              │       InvokeTool request with touched_tenants set
                              │
                              │  (4) Cedar decision → every touched entity must Allow
                              │       Any Deny → gateway refuses the tool call with
                              │       deny_code="cedar.tenant_boundary" plus the
                              │       offending (entity_id, policy_id) pair
                              │
                              │  (5) Decision log: cedar_decisions[] joined to the
                              │       Rego decision via request_id
                              ▼
                        audit + exercise-04 corpus
```

Rego is the *per-call* gate; Cedar is the *per-entity* reach check. They complement rather than overlap: exercise 01 covers posture (who is calling, from where, which tool), and this exercise covers data boundary (which specific objects are in play).

### 2.7 Standards alignment

- **NIST AI RMF — MAP / MANAGE.** The resource-attribute tenancy model makes the data boundary an auditable, analyzable property rather than an operational convention. Continuous analysis in CI is the "continuously measure" expectation applied to authorization.
- **MITRE ATLAS.** The forbid-first design targets ATLAS *exfiltration-via-tool* and *lateral-movement* tactics: even if an agent is prompt-injected into trying cross-tenant reads, the entity's own `tenant` attribute (stamped at retrieval) refuses the request.
- **OWASP ML Top 10.** ML09 (model/data poisoning) and ML03 (training-data leakage, by analogy to runtime data leakage) map to the sensitivity floor and the cross-tenant forbid. The policy is where "don't let a compromised agent read someone else's PII" is actually enforced.

---

## 3. Decision rationale (what we chose and what we rejected)

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Boundary mechanism | Resource-attribute (`resource.tenant`) | Principal-side attribute | Resources are the authoritative holder of tenancy; principal-side tenancy drifts when a user moves teams. |
| Enforcement direction | `forbid` dominates | `permit`-only with gaps | Cedar's forbid-wins semantics is the cleanest way to encode a boundary: no accidental widening is possible. |
| Tenancy type | Entity | String | An entity is comparable and typable; strings allow silent typos. |
| Cross-tenant share | Explicit `shared_with_tenants` set on resource | Principal role "cross_tenant_reader" | Sharing is a property of the data owner, not a global capability of the reader. |
| Admin access | Dedicated break-glass group, read-only, ticketed | Global admin role | No standing power to traverse tenancy; cross-tenant writes are never legal. |
| Analysis | `cedar validate` + property suite in CI | Only runtime tests | Properties like "no write across tenants ever" are statements about *all* inputs, not a sample. |
| Policy / Schema coupling | Strict | Loose | Typos become schema errors; adding an entity type forces a schema update. |
| Multi-tenant tool calls | `ToolInvocation.touched_tenants` set with per-action forbid | Per-record checks only | A single invocation can touch many entities; modeling the invocation lets you forbid *any mutation that reaches more than one tenant* in a single rule. |
| Sensitivity + tenant | Independent dimensions | One combined "clearance" | A well-run tenant can still cap sensitivity; conflating them hides a knob. |
| Data residency | Captured as `Tenant.data_residency` | Implicit by tenant ID | Residency is an auditable, filterable attribute; it is referenced by downstream router (mod-406) but originated here. |

---

## 4. Validation steps

A submission passes review when:

1. **`cedar validate` is clean.** Every policy parses against the schema; no unresolved entity types or attributes.
2. **`cedar analyze` proves P1–P4.** The property suite report is attached to the PR; the four hard properties are proved. (If the learner uses the Rust/CLI harness, the SMT output is captured as an artifact.)
3. **Forbid-dominance demonstrated.** Reviewer adds a broad permit ("allow any read"); the tenant floor forbid still denies cross-tenant reads.
4. **Cross-tenant write blocked.** Reviewer calls `WriteRecord` on `rec_X` with `rec_X.tenant != principal.tenant`; policy denies.
5. **Cross-tenant read via `shared_with_tenants`.** Reviewer adds principal's tenant to `rec_X.shared_with_tenants` and attempts `ReadRecord`; policy permits. The same change does NOT enable `WriteRecord`.
6. **Multi-tenant tool mutation blocked.** Reviewer builds a `ToolInvocation` with `touched_tenants = {tenant_a, tenant_b}` and `side_effect_class = "mutating-reversible"`; policy denies regardless of principal.
7. **Sensitivity floor enforced.** Reviewer attempts to read a `regulated` record from a tenant whose `max_sensitivity != "regulated"`; policy denies, even though the tenant matches.
8. **Break-glass is read-only.** Reviewer activates break-glass and attempts a cross-tenant write; policy denies. A cross-tenant read within the window succeeds and is logged with the ticket.
9. **Entity store hygiene.** Reviewer confirms that `resource.tenant` is stamped from the storage layer, not supplied by the caller; the gateway test that passes a forged `tenant` fails the request.
10. **Replayability.** Historical (principal, action, resource, context) tuples replay through the new policy set and the decisions are logged side by side with the old ones for review (feeds exercise 04).
11. **Standards mapping.** Learner names at least one ATLAS tactic and one NIST RMF function tied to a specific policy.

---

## 5. Rubric (grading)

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Schema typing | Attributes as strings | Entity types but attrs loose | `tenant` as `Entity`, all attrs typed, `cedar validate` clean |
| Enforcement direction | Permit-only | Mixed with deny gaps | `forbid`-dominant with no override for admins |
| Cross-tenant share | No model | Role on principal | Resource-side `shared_with_tenants`, read-only |
| Multi-tenant mutation | Not addressed | Per-record check only | `ToolInvocation` entity with `touched_tenants` forbid |
| Sensitivity floor | Not enforced | Per-record only | Per-record + tenant cap + regulated-tier special case |
| Admin / break-glass | Global admin role | Scoped admin role | Ticketed, group-bound, read-only, forbid-wins preserved |
| Analysis in CI | Runtime tests only | Validate only | Validate + property suite with P1–P4 as hard gates |
| Entity store hygiene | Caller supplies `tenant` | Caller supplies attrs | Storage-layer stamp; caller cannot forge |
| Integration with Rego | Not described | Mentioned | Clear per-call vs per-entity split; shared request_id in logs |
| Standards mapping | None | Generic | Specific ATLAS tactic + NIST RMF function tied to specific policies |

Pass = 14/20 with no zero on enforcement direction, multi-tenant mutation, or analysis in CI.

---

## 6. Common mistakes

- **Tenancy as a string.** `principal.tenant == "tenant_acme"` reads fine until a typo in a permit widens the boundary for every record in the store. Model `tenant` as an entity and use `==` between entities.
- **Permit-only policies.** Without a `forbid`, every new `permit` risks accidentally widening the boundary. A single `forbid` on cross-tenant touch is strictly stronger and smaller.
- **Admin as a global role.** "admin" is the shortest path to a cross-tenant breach. Replace with a break-glass group that is ticketed, time-bounded, and strictly read-only.
- **Trusting the caller's `tenant` field.** If the gateway passes a `resource.tenant` the caller supplied, a forged ID defeats the whole policy. Always stamp `resource.tenant` from the storage layer at authorization time.
- **Modeling tool calls as a bag of record authorizations.** One record at a time hides "multi-tenant reach": the agent calls `InvokeTool` and the gateway authorizes each record individually, each one in its own tenant, and the composite breach is invisible. Give `ToolInvocation` first-class resource status.
- **No analysis in CI.** Cedar's whole appeal is that properties can be *proved*. A review with only runtime tests leaves the hard property as an assertion of hope.
- **Cross-tenant sharing as a principal role.** Sharing is a property of the data owner, not of the reader. Model it on the resource via `shared_with_tenants`.
- **Sensitivity as a principal clearance.** Mixing data classification with role grants hides the data-residency and regulated-tier levers. Keep them independent.
- **Forgetting sensitivity floor for `QueryDataset`.** A per-record forbid doesn't cover aggregate queries; add a parallel rule for `Dataset`.
- **Treating break-glass as a toggle.** A toggle any on-call can flip has no audit shape. Bind by signed context with a ticket, active window, and specific group.
- **Policy sprawl.** Many small permits collapse into unreviewable pile; keep the permit surface thin and let the forbids carry the boundary.

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- Cedar Policy Language documentation (schemas, forbid/permit semantics, analysis) — https://www.cedarpolicy.com/
