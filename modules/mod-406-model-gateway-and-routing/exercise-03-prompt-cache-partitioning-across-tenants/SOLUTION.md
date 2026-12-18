# Exercise 03 — Prompt-Cache Partitioning Across Tenants (Solution)

> Module: `mod-406-model-gateway-and-routing`
> Type: design exercise (worked example + decision rationale + rubric)

---

## 1. Solution overview

Prompt caching — reusing the compute of a prefix across requests — is the single biggest cost and latency lever a model gateway has. It is also the most dangerous feature to share across tenants. If two tenants hit the same cache entry, the consequences range from a confusing bill to a **cross-tenant data disclosure**: tenant B's cached system prompt contains tenant A's confidential document, and B's next request receives it as model context.

The deliverable is a **cache-partitioning design** for the gateway's prompt cache (and for interacting safely with upstream provider caches) that guarantees:

1. **Isolation by default.** No cache entry is shared across tenants, projects, or policy classes unless explicitly declared shareable.
2. **Correctness of hits.** Every cache hit is validated against the contract the request declared (model binding, tool schema, system prompt, policy class, residency). A hit that was correct yesterday but violates today's policy is a miss.
3. **No cross-contamination on write.** Writes are gated: a cache entry can only be created from content the writing principal is allowed to read.
4. **Observability.** Every hit, miss, and partition decision is attributed to a tenant, project, agent run, and cache key component — the same identifiers used by exercises 02 and 04.
5. **Graceful interaction with provider caches.** The gateway treats upstream provider caches as a lower, less trusted tier and keys requests so that provider-side keys cannot alias across tenants.

The design is a **tiered cache with structured keys**. The partitioning rule is enforced in the key itself; a mistake in the application layer cannot produce a cross-tenant hit because the key would not match.

---

## 2. Worked implementation

### 2.1 Cache tiers

The gateway sees three cache tiers; each has a different threat model.

| Tier | Where it lives | Scope | Purpose |
|---|---|---|---|
| L1 — gateway process | In-memory per gateway pod | Short-lived, cold on restart | Request-local dedup (identical in-flight requests) |
| L2 — gateway cluster | Shared store (Redis-class) | Cluster-wide, hours–days | The primary partitioned cache |
| L3 — provider cache | Upstream model vendor | Vendor-managed, opaque | Prefix caching at the upstream, partitioned by the key material the gateway sends |

The hardest problem is L2 and the gateway's **interface to L3**. L1 is trivial as long as the same key rules apply.

### 2.2 Cache key — the partition is the key

Every cache key is built from these components, concatenated into a canonical serialization and hashed:

```
cache_key = sha256(
    partition_prefix,
    binding_fingerprint,
    tool_contract_hash,
    system_prefix_hash,
    policy_envelope_hash,
    content_prefix_hash
)
```

Each component has a precise definition and a defense rationale:

- **`partition_prefix`** — the mandatory tenant / project / class tuple:
  `"t=<tenant_id>|p=<project_id>|c=<policy_class>|r=<residency_region>"`.
  Written as a plain string prefix so a key collision across tenants requires a hash collision on the whole key, not just on the content.
- **`binding_fingerprint`** — `provider + model_id + model_revision + context_window`. Prevents a hit built under model `X` from being returned to a request bound to model `Y` (different tokenizer, different behavior). Model revision is included because providers do refresh underlying weights.
- **`tool_contract_hash`** — SHA-256 of the canonicalized tool catalog (names, input schemas, serialization format) the request is using. Prevents a cache built with tool set A from being reused when tool set B is active, which would otherwise feed the model a stale tool list.
- **`system_prefix_hash`** — SHA-256 of the exact system prompt bytes (including any preamble the gateway injects such as policy reminders, safety preambles, formatting rules). A single byte change invalidates the entry.
- **`policy_envelope_hash`** — SHA-256 of the current policy envelope declared by the policy plane (mod-405) for this request: data-sensitivity tier, PII handling, allowed tool scopes, break-glass flags. Prevents a hit created under a permissive policy from being reused when the policy has tightened.
- **`content_prefix_hash`** — SHA-256 of the canonical content prefix being cached (the stable portion of the conversation / document the request wants to reuse). Only the prefix the request is **explicitly asking** to cache is used; nothing past the declared cache boundary enters the key.

The partition components (`partition_prefix`, `binding_fingerprint`, `policy_envelope_hash`) are **also indexed separately** so an invalidation sweep (e.g., "flush everything for tenant X") can be done without scanning the whole keyspace.

### 2.3 Why each component is mandatory

A tempting "optimization" is to drop one of these components to increase hit rate. Each drop opens a specific hole:

- **Drop `partition_prefix`.** Any two tenants with the same system prompt share entries. Classic cross-tenant leak.
- **Drop `binding_fingerprint`.** A hit built on model X is served on model Y; tokenizer mismatch corrupts the prefix; behavior quietly changes after a model refresh.
- **Drop `tool_contract_hash`.** Tool set is updated for a run; the model continues to be served the stale tool list from the cache; it hallucinates tool calls or emits deprecated tool names.
- **Drop `system_prefix_hash`.** A safety preamble change (e.g., tightened content policy) fails to take effect for cached entries, silently preserving old behavior.
- **Drop `policy_envelope_hash`.** A tenant's policy tightens (e.g., PII is now forbidden); cached entries from the prior envelope continue to serve PII context.
- **Drop `content_prefix_hash`.** Cache key collisions on the content itself. Non-starter.

The hit-rate loss from keeping all six is almost entirely driven by tenant separation (as intended); the rest are stable across requests within a tenant/project and do not meaningfully reduce the hit rate.

### 2.4 Shareable entries (opt-in, explicit)

Some prefixes are genuinely public — a shared platform tool catalog, a public documentation preamble, the platform's standard safety preamble. The design supports opt-in shareable entries without weakening the default:

- A shareable entry has `partition_prefix = "t=__shared__|c=<class>|r=<region>"`.
- Marking content as shareable requires a **declaration from the writer** (a `shareable: true` flag on the cache-write intent) **and** an admission check: the writer's policy envelope must allow sharing, and the content must pass a redaction check (no PII, no secrets, no tenant identifiers). The redaction check is content-aware (regexes + policy-plane hook), not just a boolean.
- A shared read always re-validates `binding_fingerprint`, `tool_contract_hash`, and `policy_envelope_hash` against the reader's request, exactly like a private read.

The default path — no flag — never writes to the shared partition and never reads from it. This "two-switch" shape (writer declaration + policy admission) means a single misconfigured flag cannot turn private content shareable.

### 2.5 Writes and read-your-writes

Cache writes happen on a **miss-then-fill** path:

1. Request arrives; gateway computes key; L1 and L2 miss.
2. Gateway serves the request from upstream.
3. On success, gateway writes the response's reusable prefix to L2 keyed by the computed key.
4. The write is **conditional**: if an entry already exists at that key and its stored provenance disagrees with the writer's provenance (e.g., different `run_id` family or different writer identity for a shared key), the write is refused and logged as a `cache_write_conflict`.

The writer's identity is captured in the entry's metadata (`created_by: run_id / tenant / project`), so a later sweep can find entries authored under a now-blocked principal.

Read-your-writes is trivially satisfied because the key is a pure function of the request; the moment a write lands in L2, the next request from the same partition with the same prefix hits.

### 2.6 Interaction with upstream provider caches (L3)

Many providers now offer their own prefix-caching mechanism keyed by either (a) the exact bytes of the prompt, or (b) an explicit "cache_control" marker the client sets.

Two rules apply:

1. **Never allow L3 hits to span our partitions.** Even though the provider should partition by API key / project, the gateway treats provider caches as opt-in trust. For sensitive tenants, the gateway **salts** the system prompt with a stable per-tenant salt string the model is instructed to ignore (e.g., `/* partition: 7b4a... */` in a comment line) before sending upstream. The salt is deterministic per tenant (so provider-side prefix caching still works for repeated requests from the same tenant) but differs across tenants, ensuring the provider's cache cannot alias between them even if an operational bug on the provider side were to occur.
2. **Hash the provider-advertised cache-marker, don't trust it as a cache key.** If the provider returns a `cache_id` or `cache_fingerprint`, the gateway stores it in the L2 entry's metadata as a hint, but never uses it as the authoritative key on reads.

For tenants with the strictest residency or regulated-data classification, **L3 caching is disabled entirely** via an envelope flag the policy plane sets (`policy_envelope.cache.provider_cache = "disabled"`).

### 2.7 Invalidation

Three invalidation paths, each addressable without a full scan because partition components are indexed:

- **Content invalidation.** A specific content prefix changes (document was updated). Caller emits an invalidation referencing the `content_prefix_hash`; all entries with that hash are tombstoned.
- **Policy invalidation.** The policy envelope changes for a tenant/class. All entries where `policy_envelope_hash` matches the **prior** hash are tombstoned. Entries from other envelopes are untouched.
- **Principal invalidation.** A tenant/project is blocked, deleted, or placed in break-glass mode. All entries with that `partition_prefix` are tombstoned.

Tombstones carry a short TTL and are reaped by a background job; a read that encounters a tombstone is treated as a miss.

### 2.8 Observability

Per-request metrics:

- `gateway_cache_lookup_total{tier, outcome, tenant, class}` (`outcome ∈ {hit, miss, stale_policy, stale_binding, stale_tool_contract, shared_hit}`).
- `gateway_cache_fill_total{tier, tenant, class}`.
- `gateway_cache_write_conflict_total{tenant}`.
- `gateway_cache_invalidation_total{reason}`.
- `gateway_cache_saved_tokens_total{tenant, class}` (fed into exercise 04's billing attribution).

Each `RouteDecision` event (exercise 01) carries a `cache` block:

```json
"cache": {
  "l1": "miss",
  "l2": "hit",
  "l3": "bypassed",
  "key_components": {
    "binding": "ok",
    "tool_contract": "ok",
    "system_prefix": "ok",
    "policy_envelope": "ok"
  },
  "saved_input_tokens": 3412,
  "partition_scope": "tenant"
}
```

If an entry missed because a component hash changed, the reason is explicit; this is essential for the hit-rate dashboards not to lie.

### 2.9 Threat scenarios the design defends against

| Scenario | Why the design prevents it |
|---|---|
| Tenant A's confidential prompt is served to Tenant B | `partition_prefix` in the key; L3 salting; shared partition requires explicit flag + redaction check. |
| A model refresh changes behavior; the cache keeps serving old prefixes | `binding_fingerprint` includes `model_revision`; refresh flips the fingerprint and misses. |
| Policy tightened to block PII; cache serves pre-tightening answers | `policy_envelope_hash` invalidates on envelope change; principal invalidation path flushes affected entries. |
| An attacker crafts a system prompt whose hash collides with a shared entry | SHA-256 collision resistance; partition prefix is a plain-text concatenation, so a collision would have to happen on the full key, not just content. |
| A deprecated tool list is kept in the cache and emitted long after deletion | `tool_contract_hash` includes tool names and schemas; any deletion flips the hash. |
| A tenant subpoenas their data; we need to prove no cache entries remain | Principal invalidation sweeps by `partition_prefix`; the index exists for this. |

These map to governance expectations in the NIST AI Risk Management Framework (GOVERN / MAP), to risks in the OWASP Machine Learning Security Top 10 catalog (data leakage, model skewing, and supply-chain concerns), and to MITRE ATLAS tactics that would otherwise be enabled by cache aliasing.

### 2.10 Reference pseudocode

```python
def lookup(request):
    key_components = build_components(request)
    key = sha256_canonical(key_components)

    entry = l1.get(key) or l2.get(key)
    if entry is None:
        return MISS("cold")

    # A hit requires every partition-defining component to still match.
    # This is normally guaranteed by the key, but we defensively re-check
    # metadata so an entry whose stored envelope disagrees with the request
    # (e.g., policy_envelope rewritten out-of-band) misses.
    if entry.meta.binding_fingerprint   != key_components.binding:        return MISS("stale_binding")
    if entry.meta.tool_contract_hash    != key_components.tool_contract:  return MISS("stale_tool_contract")
    if entry.meta.policy_envelope_hash  != key_components.policy_envelope:return MISS("stale_policy")
    if entry.meta.partition             != key_components.partition:      return MISS("partition_mismatch")

    if entry.meta.tombstoned:
        return MISS("tombstoned")

    return HIT(entry)

def fill(request, upstream_response):
    if upstream_response.reusable_prefix is None:
        return
    partition = request.partition_prefix
    if request.cache_intent.shareable:
        if not policy_plane.allows_shareable(request):
            log("shareable_denied"); return
        if not redaction.passes(upstream_response.reusable_prefix):
            log("shareable_redaction_failed"); return
        partition = "t=__shared__|c=%s|r=%s" % (request.policy_class, request.region)

    key = sha256_canonical(build_components(request, partition_override=partition))
    with l2.conditional_put(key) as put:
        if put.existing and put.existing.meta.created_by_family != request.run_family:
            log("cache_write_conflict", key=key)
            return
        put.commit(upstream_response.reusable_prefix, meta=metadata_for(request, partition))
```

The pseudocode omits streaming details and TTL management; both are standard once the key discipline is in place.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Partition location | In the cache key itself | Application-layer filter on top of a shared key | A filter above a shared key is one bug away from a cross-tenant hit; keying removes the possibility by construction. |
| Key composition | Six mandatory components | Content-only hash | Each dropped component is a concrete leak or correctness bug (see §2.3). |
| Shareable entries | Opt-in with writer flag + policy admission + redaction | Opt-out or global | Shared-by-default is the default position of every cache incident. Two-switch opt-in means one misconfigured flag cannot make private content public. |
| L3 (provider cache) | Salted per tenant; disable-able by policy | Trust provider partitioning | Defense in depth: even a provider-side misrouting cannot alias our tenants. Regulated data gets `provider_cache = disabled`. |
| Invalidation | Index on partition, envelope, content hashes | Full keyspace scan | Sweeps must complete in bounded time; without indexes, a deletion request cannot be served in a reasonable SLA. |
| Writer identity in entry | Yes | No | Required to clean up after a blocked principal and to resolve write conflicts. |
| Miss reasons exposed | Typed (`stale_policy`, `stale_binding`, …) | Single boolean | Hit-rate dashboards without reasons lie; typed misses let engineers find silent policy changes and model refreshes. |
| Read-your-writes | Pure-function key | TTL dance / replica catch-up | A pure-function key makes read-your-writes trivial; no coordination layer needed. |

---

## 4. Validation steps

A design passes review when:

1. **Partition is in the key.** Reviewer cannot construct two distinct `(tenant, project, class)` tuples that produce the same cache key for the same content.
2. **All six components are present** in the key, and the learner can explain the concrete failure that happens when each is removed.
3. **Model refresh invalidation works.** Changing `model_revision` on a binding flips the key for every tenant that resolves to that binding.
4. **Policy tightening invalidates.** A worked example shows that when `policy_envelope_hash` changes, the prior entries miss.
5. **Shareable entries are opt-in and twice-gated.** The learner can produce an example of a shared-partition entry that required (a) a `shareable: true` write intent and (b) a policy-plane admission check that included a redaction pass.
6. **L3 interaction is explicit.** Either a salting scheme is defined, or a `provider_cache: disabled` envelope flag is honored (or both). The learner states what the provider sees for two different tenants with identical content.
7. **Invalidation sweeps are bounded.** Principal, policy, and content invalidations all complete without a full keyspace scan.
8. **Typed miss reasons.** The learner emits at least four distinct miss outcomes (`cold`, `stale_binding`, `stale_tool_contract`, `stale_policy`, `partition_mismatch`, `tombstoned`).
9. **Cross-exercise integration.** The design names how the cache interacts with routing (exercise 01), quotas (exercise 02 — cache-saved tokens are not billed to the limiter), and billing (exercise 04 — cached-input tokens are priced differently).
10. **Standards mapping is present.** NIST AI RMF (GOVERN / MAP / MEASURE) is tied to specific policy fields (e.g., envelope hash as a governance control). OWASP Machine Learning Security Top 10 risks that cache aliasing would otherwise enable are named. At least one MITRE ATLAS tactic is referenced in the threat scenarios table.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Partition location | Application filter on shared key | Partition prefix in key, but incomplete | Partition in key + redundant metadata check in lookup |
| Key composition | Content-only hash | 3–4 components | Six mandatory components with explicit rationales |
| Shareable path | Default-shared | Opt-in flag only | Two-switch (writer flag + policy admission + redaction) |
| Provider cache (L3) | Trusted implicitly | Named as a risk | Salted per tenant + per-tenant disable flag |
| Invalidation | Full scan | Content invalidation only | Principal + policy + content, all indexed |
| Miss observability | Hit/miss only | Some reasons | Typed reasons with per-component signal |
| Cross-exercise integration | Not stated | One named | Routing + quotas + billing all tied back by field |
| Threat scenarios | None | Two generic | At least five concrete scenarios each with the mitigating key field |
| Standards mapping | None | Generic mention | NIST RMF function + OWASP ML risk + ATLAS tactic tied to specific fields |

Pass = 12/18 with no zero on partition location, key composition, or provider-cache treatment.

---

## 6. Common mistakes

- **Partitioning in the application layer.** The cache store is one shared keyspace; a bug in a single call site is a cross-tenant hit.
- **"We'll just hash the tenant_id into the content"** — if the hash is only over content, a collision on content still collides. The partition must be part of the key, in a way a content collision cannot bypass.
- **Dropping `tool_contract_hash` for hit rate.** Agent updates the tool list; the model is served the stale list from cache and emits a tool call with the deprecated name. Looks like a model bug; it's a cache bug.
- **Trusting provider partitioning fully.** Provider caches are opaque; even if they are perfectly partitioned today, your defense-in-depth is a per-tenant salt and a disable flag for regulated data.
- **Shareable-by-default with an opt-out.** The first misconfigured project leaks. Make shared a two-switch opt-in.
- **No miss reasons.** Hit rate "drops" from 60% to 10% and no one can tell whether it was a model refresh, a policy tightening, or a bug.
- **Unbounded invalidation sweeps.** A compliance deletion request takes six hours because partition is not indexed. Index the partition prefix from day one.
- **Caching across binding changes.** A gateway update swaps the primary binding of a profile. Without `binding_fingerprint`, the cache keeps serving prefixes computed with the old tokenizer — garbled behavior that looks like flaky model quality.
- **Including policy envelope in attribution but not in the key.** Logs say the hit was under envelope X; the key doesn't actually enforce it. Reviewer should ask "if you only had the key, could you tell whether the envelopes matched?" — answer must be yes.

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
