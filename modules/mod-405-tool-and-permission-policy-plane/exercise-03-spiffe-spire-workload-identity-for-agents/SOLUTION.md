# Exercise 03 — SPIFFE / SPIRE Workload Identity for Agents (Solution)

> Module: `mod-405-tool-and-permission-policy-plane`
> Type: design + implementation exercise (worked SPIFFE ID scheme + SPIRE registration + decision rationale + rubric)

---

## 1. Solution overview

The deliverable is a **workload-identity design** that gives every component in the agent platform — gateways, runtimes, tool servers, policy sidecars, probe services — a short-lived, cryptographically verifiable identity using **SPIFFE** IDs issued by **SPIRE**. The identity binds "what you are" to "what you may do," closing the gap that bearer tokens and long-lived secrets leave open.

The identity plane sits underneath the rest of mod-405:

- The **Rego policy** (exercise 01) consumes `principal.workload.spiffe_id` and `attested`; those fields are meaningful only because SPIRE issued the SVID.
- The **Cedar policy** (exercise 02) is called by components that have themselves authenticated with their SVID.
- The **test harness** (exercise 04) relies on identities being reproducible and well-typed so that replay cases map to specific SPIFFE IDs, not to "whoever was running yesterday."

Four properties drive the design:

1. **SPIFFE IDs are typed by purpose, not by host.** The ID says "I am the tool-gateway in the prod namespace of this trust domain," not "I am running on pod `xyz`."
2. **SVIDs are short-lived and attested.** Every SVID is issued only after the SPIRE agent attests the workload's node and its own workload identity; TTLs are minutes, not days.
3. **mTLS is the default channel; JWT-SVIDs are reserved for places mTLS cannot reach.** Internal traffic uses X.509-SVIDs through SPIRE's SDS/Envoy integration; external federation and MCP servers that only accept bearer tokens use JWT-SVIDs with audience binding.
4. **Federation is explicit.** Cross-trust-domain traffic goes through a declared federation bundle, not through "trust whatever your peer's root CA says."

---

## 2. Worked implementation

### 2.1 Trust domain and naming scheme

```
Trust domain:       platform.example
Format:             spiffe://platform.example/<env>/<kind>/<name>[/<instance>]
```

| Kind | Example SPIFFE ID | Owner |
|---|---|---|
| Control plane | `spiffe://platform.example/prod/control/registry-api` | Platform team |
| Gateway | `spiffe://platform.example/prod/gateway/tool-gateway` | Platform team |
| Agent runtime | `spiffe://platform.example/prod/runtime/agent-runtime` | Platform team |
| Sandboxed executor | `spiffe://platform.example/prod/sandbox/microvm-executor` | Platform team |
| Tool server (first-party) | `spiffe://platform.example/prod/tool/srv_calendar-corp/1-4-0` | Owner team |
| Policy sidecar | `spiffe://platform.example/prod/policy/opa-sidecar` | Security |
| Probe | `spiffe://platform.example/prod/probe/conformance` | Platform team |
| Agent instance (per session, optional) | `spiffe://platform.example/prod/agent-session/<session_id>` | Issued on demand |

Rules:

- `<env>` is one of `dev`, `staging`, `prod`. Cross-env calls are a federation event even within the same trust domain so that nothing accidentally crosses environments.
- The `<kind>` segment is the authoritative "role" the policy plane consumes. Policies match on `kind` + `name`, never on a raw opaque hash.
- Tool servers carry their registry `server_id` and a normalized `version` (dots replaced by dashes to stay in the path). The registry (mod-403) is the issuing authority for new tool identities.
- Session-bound IDs for agent instances are **optional**; the default is that the agent runtime presents the runtime's identity and the user is carried in the token's `sub` claim.

### 2.2 SPIFFE ID derivation (who gets to mint what)

| Component | Who authorizes the registration | When |
|---|---|---|
| Node identity | Infra / fleet operator (via SPIRE node attestor) | At node boot |
| Platform component (`prod/gateway/*`, `prod/runtime/*`, etc.) | Platform team through registration-as-code | On release / deploy |
| Tool server (`prod/tool/srv_*`) | Registry controller after an entry transitions to `certified` | Automatically from the registry |
| Sandbox executor instance | Runtime at microVM boot | Short-lived (cleared on shutdown) |
| Federation peer | Explicit `ClusterSPIFFEID` or federation bundle operation | At trust-domain onboarding |

The registry (mod-403) is the authoritative source for tool identities. A new tool identity cannot exist without a corresponding `certified` registry entry.

### 2.3 Node attestation (the foundation)

Node attestation convinces the SPIRE server that the agent on this node is running where it claims to be running. The reference design uses **cloud provider instance-identity attestation** on cloud nodes and **Kubernetes PSAT** (projected service account tokens) for Kubernetes workloads:

```hcl
# SPIRE server config — node attestors
server {
  trust_domain = "platform.example"
  ca_subject = {
    country      = ["US"]
    organization = ["ExamplePlatform"]
    common_name  = "SPIRE CA"
  }
}

plugins {
  NodeAttestor "k8s_psat" {
    plugin_data {
      clusters = {
        "prod-us-east-1" = {
          service_account_allow_list = ["spire:spire-agent"]
          audience = ["spire-server"]
        }
      }
    }
  }
  # (Additional attestors for VM-based nodes would be configured similarly.)
}
```

The SPIRE agent, once attested, becomes the **only** component on the node that can issue SVIDs to workloads. It never trusts a workload's self-identification; it uses workload attestation (pod UID, container image digest, Unix user, Linux process attributes) to decide which SPIFFE ID to hand to a requesting process.

### 2.4 Workload attestation and registration entries

A workload asks for its SVID through the **Workload API** socket. SPIRE matches the caller's attributes against a `RegistrationEntry` to decide which ID to issue.

Key rule: **selectors must pin to the image digest, not just the image name.** A tag can be overwritten; a digest cannot.

```yaml
# Example registration entry for the tool gateway
RegistrationEntry:
  parent_id: spiffe://platform.example/spire/agent/k8s_psat/prod-us-east-1/<node_uid>
  spiffe_id: spiffe://platform.example/prod/gateway/tool-gateway
  selectors:
    - k8s:ns:prod
    - k8s:sa:tool-gateway
    - k8s:container-image-digest:sha256:ab23...9e01
    - k8s:pod-label:component=tool-gateway
  x509_svid_ttl: 300s         # 5-minute SVIDs
  jwt_svid_ttl:  120s         # 2-minute JWT-SVIDs
  federates_with: []
  admin: false
```

```yaml
# Example registration entry for a certified MCP tool server
RegistrationEntry:
  parent_id: spiffe://platform.example/spire/agent/k8s_psat/prod-us-east-1/<node_uid>
  spiffe_id: spiffe://platform.example/prod/tool/srv_calendar-corp/1-4-0
  selectors:
    - k8s:ns:prod-tools
    - k8s:sa:srv-calendar-corp
    - k8s:container-image-digest:sha256:2bd4...aa11
    - k8s:pod-label:registry-server-id=srv_calendar-corp
    - k8s:pod-label:registry-version=1.4.0
  x509_svid_ttl: 300s
  jwt_svid_ttl:  120s
  federates_with:
    - spiffe://partner.example
  admin: false
```

Observations:

- The **image digest selector** is the integrity binding to the SBOM and manifest hash in the registry (mod-403 exercise 01). An image rebuilt with a different digest gets no SVID.
- The **pod-label selector** keys off deployment-time metadata and should be set by an admission controller so the workload cannot forge its own labels.
- **TTLs** are deliberately short. With a 5-minute X.509-SVID, a leaked key is useful for at most minutes; the attacker also needs to be on-node to keep rotating.

### 2.5 SVID rotation (the quiet constant)

The SPIFFE workload SDK handles rotation. Expected behavior:

- The agent re-fetches its SVID at roughly 1/2 of the TTL (with jitter); on failure, it retries with exponential backoff.
- A workload that fails to rotate within the TTL **stops serving traffic**. There is no "grace period" — the calling peer's TLS handshake fails and the request is retried against a healthy peer. This is cheaper than a confused "which SVID is this" bug.
- Envoy SDS (`spiffe://platform.example/prod/*`) consumes the workload API directly; rotation is invisible to application code.

### 2.6 Policy binding (how SPIFFE feeds exercises 01 and 02)

The gateway verifies the caller's SVID at the mTLS layer, extracts the SPIFFE ID, and populates the Rego `input.principal.workload`:

```python
# Gateway handler (illustrative)
def handle(request):
    peer_svid = mtls.peer_x509_svid()           # from SPIRE-provided TLS context
    assert peer_svid.trust_domain == "platform.example"
    assert peer_svid.id.startswith("spiffe://platform.example/prod/")
    assert peer_svid.verified_against(trust_bundle)      # bundle is SPIRE-published

    rego_input["principal"]["workload"] = {
        "spiffe_id":         peer_svid.id,
        "svid_age_seconds":  peer_svid.age_seconds(),
        "attested":          True,
    }
    rego_input["principal"]["user"]  = extract_user_claims(request)   # from JWT
    rego_input["principal"]["agent"] = extract_agent_claims(request)

    decision = opa.evaluate(rego_input)
    ...
```

For Cedar (exercise 02), the entity store includes a `Workload` entity whose attributes mirror the fields above, letting policies also constrain *which* workloads may perform cross-tenant reads under break-glass.

### 2.7 JWT-SVIDs for places mTLS cannot reach

Some callers — notably external MCP partners and a few legacy tool servers — cannot participate in mTLS. For those, the gateway mints a **JWT-SVID** from SPIRE with:

- **`aud`** = the exact SPIFFE ID of the target workload (e.g., `spiffe://partner.example/prod/tool/billing`). An audience of `*` or a non-SPIFFE string is forbidden.
- **`sub`** = the gateway's SPIFFE ID.
- **`exp`** = minutes (TTL set in the registration entry's `jwt_svid_ttl`).

JWT-SVIDs are validated by the receiver through SPIRE's federation bundle or the local trust bundle. A JWT-SVID is **not** a general-purpose bearer token; it carries no user identity. User identity rides in a separate OAuth token (mod-403 exercise 02), and the two are correlated by the audit layer via `request_id`.

### 2.8 Federation (cross-trust-domain)

Federation happens between distinct trust domains (e.g., a partner platform at `partner.example`).

```yaml
# SPIRE server — federation configuration
federation:
  bundle_endpoint:
    address: 0.0.0.0
    port: 8443
    profile: https_spiffe
  federates_with:
    "partner.example":
      bundle_endpoint_url: https://spire.partner.example/trust-bundle
      bundle_endpoint_profile:
        type: https_spiffe
        endpoint_spiffe_id: spiffe://partner.example/spire-server
```

Rules:

- A trust domain federates with another only after a signed agreement and an explicit `federates_with` entry on both sides.
- Federation bundles are refreshed on a schedule; a workload cannot "discover" a new federation peer on its own.
- The **policy plane** treats a federated caller's SPIFFE ID as a distinct principal — it is not elevated to the local trust domain. Cedar rules referring to the local `Tenant` entity will not match a federated workload's context by default.

### 2.9 Sandbox executor identities (bounded + ephemeral)

Sandbox executors (mod-404 microVMs / containers) receive short-lived identities scoped to a single job:

```yaml
RegistrationEntry:
  parent_id: spiffe://platform.example/spire/agent/.../<node>
  spiffe_id: spiffe://platform.example/prod/sandbox/microvm-executor/<job_id>
  selectors:
    - unix:uid:1001                    # the sandbox runtime user
    - unix:gid:1001
    - unix:path:/opt/sandbox/<job_id>  # per-job cgroup path
  x509_svid_ttl: 120s
  jwt_svid_ttl:  60s
```

The `<job_id>` is injected by the sandbox orchestrator at microVM boot; the registration entry is created, used for the job's lifetime, and deleted when the job ends. This is what gives the policy plane (exercise 01) a per-job identity to reason about without coupling to a long-lived role.

### 2.10 Operational controls

- **Rotation of the trust-bundle signing key.** Scheduled; the policy plane and Envoy consumers pick up the new bundle via the workload API without restarts.
- **Revocation.** SPIRE does not support CRLs by design; revocation is achieved by **unregistering** the entry and letting the short TTL expire. Combined with image-digest selectors, rotating out a compromised binary is a one-command operation.
- **Incident response.** `spire-server entry delete` by SPIFFE ID or by selector clears a compromised workload's ability to be re-attested; the gateway sees the next mTLS handshake fail. The decision log carries the SPIFFE ID of every refused call for post-incident analysis.
- **Change management.** Registration entries are managed through a GitOps controller; a new entry requires code review and, for tool identities, a reference to the registry entry that justifies it.

### 2.11 Standards alignment

- **NIST AI RMF — GOVERN / MANAGE.** The identity plane is where "what is allowed to run" becomes technically enforceable. Audit of workload identities and SVID issuance history satisfies GOVERN-1 (accountability) at the infrastructure layer.
- **MITRE ATLAS.** ATLAS *initial-access*, *persistence*, and *lateral-movement* tactics that depend on a long-lived service credential are mitigated here: there is no long-lived credential to steal, and a stolen short SVID is useless off-node.
- **OWASP ML Top 10.** ML05 (supply-chain / provenance) and ML09 (model/data poisoning) rely on the ability to pin "this binary in this location" as an identity — the image-digest selector is the mechanism.

---

## 3. Decision rationale (what we chose and what we rejected)

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| ID shape | `env/kind/name[/instance]` | Opaque UUIDs | Policy reads the ID directly; UUIDs force a lookup side-table that drifts. |
| Credential lifetime | Minutes | Hours or days | Blast radius of leakage scales with TTL; rotation is cheap and automatic. |
| Selector precision | Image digest + namespace + service account + pod label | Namespace + service account alone | Digest is the integrity binding; the other selectors on their own let a backdoored image inherit a legitimate identity. |
| Default channel | mTLS via X.509-SVID | JWT bearer | mTLS binds identity to the connection; a stolen JWT with no PoP is replayable. |
| JWT-SVID audience | Exact SPIFFE ID of target | `*` or non-SPIFFE string | Prevents token confusion across workloads; matches MCP audience (exercise 02 of mod-403). |
| Federation | Explicit bundles, both-sided agreement | "Trust CA roots" | Cross-trust-domain traffic is a security event; name it. |
| Admin SVIDs | Disabled on normal entries; a tiny set of admin-tooling entries exists separately | "Give every ops user admin" | `admin: true` grants the Workload API full access; it must be rare, reviewed, and visible. |
| Revocation | Unregister + short TTL | CRL | SPIRE's design choice; honoring it keeps the cryptographic surface small and the ops playbook simple. |
| Session-bound agent IDs | Optional | Default | Per-session IDs explode the registration table; most policy needs are satisfied by runtime identity + JWT `sub`. |
| Change management | GitOps + registry link for tool IDs | Ad hoc `spire-server entry create` | Registration is authorization; it belongs under code review. |
| Rotation failure behavior | Fail closed (TLS fails, caller retries) | Grace period | Grace periods create "which SVID is valid now?" bugs; failing fast is cleaner. |

---

## 4. Validation steps

A submission passes review when:

1. **Trust domain and ID scheme are written down.** Reviewer can take a component name and derive its SPIFFE ID without ambiguity; every ID is well-formed under the scheme.
2. **Node attestation is configured.** Reviewer confirms SPIRE agent-to-server attestation works (`k8s_psat` or equivalent). Falsifying a node's identity is not possible without compromising the orchestrator's attestation surface.
3. **Workload selectors pin image digest.** Reviewer rebuilds the gateway image with a cosmetic change; the new digest does not inherit the old SPIFFE ID until the registration entry is updated.
4. **SVID TTLs are minutes, not days.** Reviewer inspects a sample entry; X.509-SVID TTL ≤ 15m; JWT-SVID TTL ≤ 5m.
5. **mTLS is the default.** Reviewer intercepts an in-cluster request; it is mTLS, not bearer-only. Peer SPIFFE ID is extracted and logged.
6. **JWT-SVIDs have audience.** Reviewer mints a JWT-SVID with `aud=*`; SPIRE refuses. A valid JWT-SVID carries an exact target SPIFFE ID.
7. **Rotation is automatic.** Reviewer kills the SPIRE server briefly; after recovery, workloads continue serving. Rotation events appear in the SPIRE agent log.
8. **Rotation failure is fail-closed.** Reviewer stops SPIRE agent on a node; workloads on that node stop serving (fail peer TLS) rather than serving with expired SVIDs.
9. **Federation is explicit.** Reviewer attempts a federated call with no `federates_with` entry; the call fails handshake. After adding the federation, it succeeds.
10. **Policy plane consumes SPIFFE.** Reviewer confirms the gateway populates Rego `input.principal.workload.spiffe_id` from the peer SVID, that the Rego policy (exercise 01) rejects an unattested principal, and that logs show the SPIFFE ID on every decision.
11. **Revocation works.** Reviewer runs `spire-server entry delete` on a compromised workload; within one SVID TTL, the workload's calls are refused everywhere.
12. **Change management.** Reviewer opens a PR creating a new tool identity without a matching certified registry entry; the policy check in CI refuses the PR.
13. **Standards mapping.** Learner names an ATLAS tactic mitigated by short-lived SVIDs and a NIST RMF function tied to attestation + audit.

---

## 5. Rubric (grading)

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| ID scheme | Opaque UUIDs | Hierarchy, but ad hoc | `env/kind/name[/instance]` with written rules |
| Node attestation | Trust-on-first-use | Node attestor configured but weak selectors | Proper `k8s_psat` or cloud instance attestor with locked selectors |
| Workload selectors | Service account only | SA + namespace | Digest + namespace + SA + pod label (set by admission) |
| SVID TTLs | Hours or days | Hour-scale | Minutes; automatic rotation at ≈ TTL/2 |
| Default channel | Bearer only | mTLS for some, bearer for others | mTLS default; JWT-SVID only where mTLS impossible, with exact audience |
| Federation | Trust any CA | Named peers, no bundle verification | Explicit bundle federation with both-sided agreement |
| Revocation / rotation | Long-lived creds | Manual CRLs | Short TTL + unregister; rotation failure fails closed |
| Sandbox identity | Shared runtime ID | Namespaced | Per-job short-lived ID with cgroup selector |
| Policy integration | Not described | SPIFFE in logs | Gateway extracts SVID, populates Rego/Cedar inputs, policy denies on unattested |
| Change management | Ad hoc | GitOps | GitOps + tool identity creation gated by certified registry entry |
| Standards mapping | None | Generic | ATLAS tactic + NIST RMF function tied to specific controls |

Pass = 15/22 with no zero on workload selectors, SVID TTLs, or default channel.

---

## 6. Common mistakes

- **Opaque SPIFFE IDs.** Hashes read well in a dashboard but force the policy plane to join against a side-table. A readable scheme makes policies concise and incidents debuggable.
- **Service-account-only selectors.** A compromised image can inherit a legitimate SPIFFE ID if the only selector is "same namespace, same service account." Pin the image digest.
- **Hour-long SVIDs.** The whole model's leverage comes from short TTLs; relaxing them re-opens every leaked-credential path the design was supposed to close.
- **Bearer tokens on internal hops.** A stolen bearer is replayable; a stolen mTLS session isn't. Make mTLS the default and only use JWT-SVIDs where you must.
- **`aud=*` on JWT-SVIDs.** Any downstream service that accepts the token. Audience must be the exact SPIFFE ID of the intended receiver.
- **"Trust any CA in our cluster."** A single compromised namespace becomes a cross-component identity forgery. Federation is explicit, both-sided, and reviewed.
- **Admin SVIDs for operators.** `admin: true` grants read of every SVID. Use break-glass identities, not standing admin.
- **CRL fetishism.** SPIRE doesn't do CRLs; trying to retrofit them fights the design. Unregister + short TTL is the mechanism.
- **Rotation with a grace period.** Two valid SVIDs at once is a debugging nightmare. Fail fast; callers retry; latency cost is bounded by TTL/2.
- **Tool identity without a registry link.** A tool server with a SPIFFE ID but no certified registry entry can route traffic the policy plane never approved. Gate identity creation on the registry.
- **Session-per-user IDs by default.** The registration table explodes; the policy plane does not need per-session identity to enforce user boundaries (user is in the OAuth token).
- **No logging of SPIFFE ID on decisions.** Incident forensics need "which workload called this" as a first-class field, not a derived heuristic.

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- SPIFFE specification (SPIFFE ID, SVID, Trust Domain, Federation) — https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/
- SPIRE documentation (server/agent config, registration entries, node + workload attestation) — https://spiffe.io/docs/latest/spire-about/
