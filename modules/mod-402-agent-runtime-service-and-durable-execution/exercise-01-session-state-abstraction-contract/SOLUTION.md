# Exercise 01 — Session State Abstraction Contract (Solution)

> Module: `mod-402-agent-runtime-service-and-durable-execution`
> Type: design exercise (worked example + decision rationale + rubric)

---

## 1. Solution overview

The deliverable is a **Session State Contract** that an agent runtime exposes to every agent workload running on the platform. The contract treats "session state" as a first-class platform concern, not an implementation detail of one framework, so that (a) agents written in different frameworks share consistent durability and isolation guarantees, (b) runtime instances are stateless and freely rescheduled, and (c) downstream concerns (checkpointing — see exercise 03, observability, policy enforcement, eval replay) read from a known schema.

Four design choices define the contract:

1. **Separation of session *identity* from session *state***. The runtime assigns opaque `session_id`s; state is any addressable object bound to that id.
2. **Three layers of state**, each with distinct durability/latency/retention tradeoffs — *conversation*, *working memory / scratchpad*, *artifacts*.
3. **Tenant-scoped isolation** at the API surface, enforced in the store, not in the caller.
4. **Versioned, append-oriented writes** so replay, audit, and checkpoint/resume (exercise 03) are possible without bespoke per-agent logic.

The contract is deliberately *not* a specific database — it is an interface that multiple stores (Redis + Postgres + object storage is a common split) can satisfy.

---

## 2. Worked implementation

### 2.1 API surface (language-neutral)

```
# Session lifecycle
CreateSession(tenant_id, principal_id, labels{}) -> session_id, created_at
GetSession(session_id) -> {tenant_id, principal_id, labels, created_at, state_version}
CloseSession(session_id, reason) -> ok   # terminal; frees working memory, retains conversation + artifacts

# Conversation layer (append-only, ordered, durable)
AppendTurn(session_id, turn{role, content, tool_calls[], tool_results[], token_counts, model_id}) -> turn_id, seq
ListTurns(session_id, since_seq?, limit?) -> [turn]
GetTurn(session_id, turn_id) -> turn

# Working memory layer (key/value, bounded, TTL, may be evicted)
PutScratch(session_id, key, value_bytes, ttl_s?) -> version
GetScratch(session_id, key) -> {value_bytes, version, expires_at}
DeleteScratch(session_id, key) -> ok
ListScratch(session_id, prefix?) -> [{key, size, version}]

# Artifact layer (immutable blobs with content-addressed ids)
PutArtifact(session_id, bytes, metadata{mime, producer, hash}) -> artifact_id
GetArtifact(artifact_id) -> {bytes, metadata}
RefArtifact(session_id, artifact_id) -> ok   # ownership/reference tracking for GC

# Checkpoint hook (consumed by exercise 03)
Checkpoint(session_id, checkpoint_name, cursor{last_turn_seq, scratch_version_map{}, artifact_refs[]}) -> checkpoint_id
ListCheckpoints(session_id) -> [checkpoint]
```

Every call carries `(tenant_id, principal_id, trace_id)` headers. The runtime rejects any call where `tenant_id` does not match the `tenant_id` bound to `session_id` at creation — this is the primary multi-tenant isolation boundary and is enforced inside the store, not inside the agent code.

### 2.2 Data model (per layer)

| Layer | Storage class | Ordering | Durability | Retention | Typical size |
|---|---|---|---|---|---|
| **Conversation turns** | OLTP DB (Postgres / Cloud Spanner / DynamoDB) | monotonically increasing `seq` per session | strong, synchronously replicated | tenant-configurable (e.g., 30/90/365d), legal-hold capable | small rows, millions per tenant |
| **Working memory (scratchpad)** | Cache / KV (Redis / DAX / Memorystore) backed by a durable fallback | per-key last-writer-wins with version | best-effort; may be re-derived from conversation + tool results | TTL-bounded (minutes to hours) | small values, expected to be ephemeral |
| **Artifacts** | Object storage (S3 / GCS / Azure Blob) with content-addressed keys | n/a (immutable) | 11-nines class durability (object-store defaults) | lifecycle policies by tenant | megabytes to gigabytes |

### 2.3 Contract clauses (the "worked answer")

These are the clauses a platform team would publish as the actual contract. Each is written as a guarantee or an obligation.

#### C-1. Identity and scope
- A `session_id` is an opaque string; agents MUST NOT parse it.
- A session belongs to exactly one `tenant_id` and one `principal_id`; both are immutable for the life of the session.
- Cross-session reads are not supported by the contract. An agent that needs to join sessions does so by passing explicit `session_id`s (and the runtime checks tenant equality).

#### C-2. Conversation layer
- Writes are append-only. There is no update-in-place for a turn; corrections are new turns of role `"system_correction"` or similar.
- `seq` is dense, monotonic, and unique per `session_id`.
- Readers MAY see a window of the latest turns (`ListTurns(since_seq=...)`) and MUST be able to reconstruct the conversation from `seq=0` to `seq=latest` — this is the invariant that makes deterministic replay (exercise 03) possible.
- Writes are durable before `AppendTurn` returns (no fire-and-forget).

#### C-3. Working memory
- Scratchpad entries are advisory. The runtime MAY evict them on TTL, memory pressure, or a worker reschedule.
- If an agent relies on scratch value `k`, it MUST tolerate a `NotFound` and recompute (or treat the recomputation as a resume path — see exercise 03).
- Values are size-capped per key and per session (e.g., 1 MB per key, 64 MB per session — the exact numbers are a platform policy, not an SDK choice).
- Values larger than the cap MUST be written as artifacts and referenced by `artifact_id`.

#### C-4. Artifacts
- Artifacts are immutable and content-addressed: `artifact_id = hash(bytes) || metadata_hash`.
- An artifact is garbage-collected when no live session and no retained checkpoint references it.
- Reads return the exact bytes written; no transcoding.

#### C-5. Isolation
- The store enforces tenant isolation; the runtime is defense-in-depth, not the sole enforcer. A compromised agent process MUST NOT be able to read another tenant's state by presenting a forged header (the store validates the mapping).
- This clause maps directly to the data-level control intent of the **NIST AI RMF MANAGE function** (resource and data controls) and informs mitigations for MITRE ATLAS tactics such as credential access and data exfiltration via a running agent. The store boundary is where the auditable deny lives.

#### C-6. Versioning and compatibility
- The contract is versioned (`v1`, `v2`, ...). Breaking changes require a new major version served behind a parallel endpoint for one deprecation window.
- Turn payloads carry a `schema_version`; readers MUST ignore unknown fields (forward compat) and SHOULD fail-closed on unknown required fields (safety).

#### C-7. Observability
- Every call produces a trace span (name: `session_state.<op>`), a metric (`session_state_op_total{op,tenant,outcome}`), and an audit record (actor, session, outcome). This is non-optional — the runtime wraps the store so an agent cannot skip it.

#### C-8. PII, redaction, retention
- Turns are subject to the tenant's retention and redaction policies set at the platform level.
- Deletion requests (right-to-be-forgotten and similar) are honored by tombstoning conversation rows and by lifecycle-deleting artifacts referenced only by that session. The contract exposes `DeleteSessionData(session_id, scope)`; it is not reversible.

### 2.4 Example: one turn, end to end

```
# Agent receives user message
turn_id, seq = AppendTurn(sid, {role: "user", content: "Summarize Q3 earnings PDF"})

# Agent reads the attached PDF, stored as an artifact
artifact = GetArtifact(user_attached_artifact_id)

# Agent calls an LLM, gets back tool_calls
AppendTurn(sid, {role: "assistant", tool_calls: [{name: "pdf.extract", args: {...}}],
                 token_counts: {in: 1203, out: 44}, model_id: "sonnet-4-6"})

# Tool returns extracted text; agent stores it as a new artifact (not in scratch — > 1 MB)
extracted_id = PutArtifact(sid, text_bytes, {mime: "text/plain", producer: "pdf.extract"})
RefArtifact(sid, extracted_id)

# Agent caches a summary draft in scratch for the next tool call (fits under cap)
PutScratch(sid, "draft.v1", draft_bytes, ttl_s=600)

# Checkpoint before the next model call
Checkpoint(sid, "pre-second-llm-call",
           cursor={last_turn_seq: seq+2, scratch_version_map: {"draft.v1": v},
                   artifact_refs: [extracted_id]})
```

If the worker dies now, exercise 03 shows how the resumed worker reads the last checkpoint, verifies `last_turn_seq`, and either replays or short-circuits any already-committed work.

---

## 3. Decision rationale (what we chose and what we rejected)

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| State granularity | Three layers (conversation / scratch / artifacts) | One unified key/value store | Different durability needs: conversation must be audit-grade; scratch is advisory; artifacts are large-blob. Collapsing them pushes either latency up (durable scratch) or audit risk up (ephemeral conversation). |
| Write model | Append-only turns | Mutable "last message" | Append-only enables replay, incident forensics (ATLAS-style investigations), eval-driven regression debugging (handed off to mod-407), and clean checkpoint semantics (exercise 03). |
| Store coupling | Interface, not product | "Just use Postgres everywhere" | Latency/cost shape is wrong: scratch wants <5 ms; conversation wants durability; artifacts want object-store economics. Letting the interface absorb this means we can move stores without rewriting agents. |
| Isolation enforcement | In the store (row filter / tenant key prefix) | In the SDK | Defense-in-depth. A compromised agent process must not be able to forge a header and read cross-tenant — aligns with the intent of the NIST AI RMF MANAGE function and reduces blast radius of agent compromise (an ATLAS tactic class). |
| Schema | Explicit `schema_version` + ignore-unknown-fields | Implicit schema per deploy | Lets us evolve payloads without a lockstep deploy across agent frameworks and the runtime. |
| Deletion | First-class `DeleteSessionData` | "File a ticket" | Right-to-be-forgotten / tenant off-boarding is a predictable ask; building it in from v1 avoids a stop-the-world migration later. |

---

## 4. Validation steps

A learner's submission passes review when **all** of the following can be demonstrated against their contract (no running code required — this is a design exercise):

1. **Interface review**: the submission names every operation an agent needs (session lifecycle, read/write per layer, checkpoint hook). Reviewer walks through the "one turn, end to end" example in section 2.4; every call in the example has a corresponding operation in the submission.
2. **Isolation walk-through**: given a forged request where header `tenant_id` ≠ session's `tenant_id`, the submission rejects at the store layer, not just in agent code. Reviewer asks the learner to name the enforcement point.
3. **Replay invariant**: given the conversation layer alone, the full conversation can be reconstructed from `seq=0`. Reviewer confirms there is no "last message overwritten in place" path.
4. **Failure tolerance**: reviewer poses "worker dies between `AppendTurn` and the next `AppendTurn`" and the learner describes what the resuming worker sees. This is the handoff to exercise 03.
5. **Size and retention**: the submission names explicit caps (per-key, per-session) and a retention knob. Reviewer confirms the artifact-vs-scratch decision rule is written down, not left to agent authors.
6. **Observability non-bypassability**: the learner shows that an agent cannot call the store directly without trace/metric/audit emission (e.g., the store is only reachable through the runtime, or the SDK wraps it and the store rejects un-tagged calls).
7. **Deletion semantics**: the submission has a `DeleteSessionData`-equivalent and can explain what happens to artifacts referenced by multiple sessions.

---

## 5. Rubric (grading)

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Layered state model | One bag of key/value | Two layers, or three without clear tradeoffs | Three layers, each with durability/latency/retention named |
| API completeness | Missing checkpoint or artifact ops | Has all ops but no idempotency keys / seq | Full surface including seq, versions, content-addressed artifacts |
| Tenant isolation | SDK-only check | Store-side check but not described as defense-in-depth | Store-enforced with explicit rejection semantics for forged headers |
| Replay / audit | Overwrites allowed | Append-only conversation but no `seq` guarantee | Append-only, dense monotonic `seq`, replay invariant stated |
| Size / retention policy | Not addressed | Mentions caps vaguely | Explicit numeric caps, artifact promotion rule, retention knob |
| Observability | "We'll log it" | Metrics listed | Trace + metric + audit per op, non-bypassable |
| Deletion | Not addressed | Mentioned | First-class operation, references and artifacts handled |
| Mapping to standards | None | Mentions NIST or ATLAS generically | Points specific clauses (e.g., MANAGE 2.3) at specific isolation and retention controls |

Pass = 12/16 with no zero on isolation, replay, or deletion.

---

## 6. Common mistakes

- **Treating "memory" as a single abstraction**: pushing conversation, scratch, and artifacts through one API usually leads to either eating object-store latency on every turn or losing durability guarantees on conversation. The split is load-bearing.
- **In-place turn updates ("edit the last assistant message to add a tool result")**: this breaks replay, deterministic checkpointing, and audit. Corrections are new turns.
- **Enforcing tenant isolation in the SDK only**: a compromised agent bypasses it. The store must own the deny.
- **No `seq` on conversation turns**: timestamps are insufficient for ordering under clock skew and are hostile to resume logic.
- **Letting agents call the store directly**: observability becomes optional, and the audit story collapses. Keep the store behind the runtime.
- **Unbounded scratch / unlimited artifact references**: becomes a cost and GC problem the week after launch. Set caps and promotion rules on day one.
- **Mixing "I deleted the session" with "I deleted the user's data"**: close-vs-delete is a separate axis. Make it two calls.
- **Treating retention/redaction as a future feature**: retrofitting right-to-be-forgotten after a year of production turns is a stop-the-world migration.

---

## 6a. SDK consumer example (illustrative only)

Not a required artifact; included so the reviewer can see what the contract feels like in a real agent loop.

```python
# Python pseudocode — illustrates the contract from the agent author's seat.
sid = runtime.CreateSession(tenant_id=ctx.tenant, principal_id=ctx.user,
                            labels={"flow": "earnings-summary"})
turn, seq = runtime.AppendTurn(sid, Turn(role="user", content=user_msg))

while not done:
    runtime.Checkpoint(sid, f"pre-step-{seq}", cursor=current_cursor())
    assistant = llm.call(history=runtime.ListTurns(sid))
    runtime.AppendTurn(sid, assistant)
    for tc in assistant.tool_calls:
        result = tools.invoke(tc)  # see exercise 03 for idempotency keys
        runtime.AppendTurn(sid, Turn(role="tool_result", tool_results=[result],
                                     token_counts=..., model_id=assistant.model_id))
    done = assistant.stop_reason == "end"

runtime.CloseSession(sid, reason="completed")
```

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
