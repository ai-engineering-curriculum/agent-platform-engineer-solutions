# Exercise 03 — Trace / Replay Store Schema Design (Solution)

> Module: `mod-407-evaluation-platform-and-regression-gating`
> Type: design exercise (worked schema + decision rationale + rubric)

---

## 1. Solution overview

Every agent run that the platform executes is a small, mostly-structured event stream: inputs, system prompts, tool calls, tool outputs, model responses, and the final answer. A **trace/replay store** captures those streams as first-class data so three things become possible:

1. **Replay.** Rerun a past interaction against a candidate build and compare behavior. This is the only reliable way to catch the class of regressions where a build is "right on average" but wrong on exactly the inputs real users send.
2. **Evaluation seeding.** Convert high-signal production traces (successful, failed, flagged, sampled) into dataset entries for the regression gate ([[exercise-02-promptfoo-based-regression-gate]]), with provenance tracked by [[exercise-04-dataset-versioning-and-provenance]].
3. **Incident forensics.** When a safety or correctness incident lands, the trace store is what the oncall reads. It must survive the agent runtime's process lifetime and be queryable without privileged access to live infrastructure.

The deliverable is a **schema** — the shapes, the keys, the retention semantics, and the redaction contract. The schema has to carry three conflicting constraints at once:

- **Faithful.** A replay is only as honest as the artifacts it records. A trace that omits the exact tool-output bytes the model saw is not replayable.
- **Compact.** Agents are chatty. A per-token record of every run is expensive and slow to query; the schema uses cheap identifiers for the hot path and hydrates heavy payloads from object storage on demand.
- **Safe to keep.** Traces contain prompts, tool outputs, and in many cases customer data. The schema is designed around redaction at write time and lifecycle at retention time — not an afterthought.

The design below is normative for the platform. Teams may add optional fields; they may not drop required ones.

---

## 2. Worked implementation

### 2.1 Entity model

A trace is a tree rooted at a `TraceRun`. Each `TraceRun` has an ordered sequence of `TraceTurn`s. Each turn has an ordered sequence of `TraceEvent`s. Large payloads referenced by events live in a content-addressed object store; the DDL stores only the digest.

```
TraceRun ──┬── TraceTurn (turn_index = 0) ──┬── TraceEvent (event_index = 0)  system_prompt
           │                                 ├── TraceEvent (1)  user_message
           │                                 ├── TraceEvent (2)  model_request
           │                                 ├── TraceEvent (3)  model_response
           │                                 ├── TraceEvent (4)  tool_call      ──► blob_ref
           │                                 └── TraceEvent (5)  tool_result    ──► blob_ref
           ├── TraceTurn (1) ...
           └── TraceRunSummary (final-state aggregate, one row per run)
```

A separate `TraceBlob` table holds pointers into object storage keyed by `(sha256, bytes, media_type)` so that if 1,000 runs share the same system prompt, the bytes are stored once.

### 2.2 DDL (worked example in PostgreSQL)

The DDL below is illustrative of the normative shape. A non-relational store (Dynamo, BigQuery, Parquet in a lake) can be used; the fields are what matters.

```sql
-- ============================================================
-- TraceRun: one row per agent run (the thing the user triggered).
-- ============================================================
CREATE TABLE trace_run (
    run_id           UUID         PRIMARY KEY,
    tenant_id        TEXT         NOT NULL,
    project_id       TEXT         NOT NULL,
    agent_id         TEXT         NOT NULL,       -- platform-wide agent identifier
    agent_build_ref  TEXT         NOT NULL,       -- commit SHA or build ID of the agent
    policy_class     TEXT         NOT NULL,       -- data-residency / PII tier (see mod-405)
    model_profile    TEXT         NOT NULL,       -- platform model profile (see mod-406 exercise 01)
    started_at       TIMESTAMPTZ  NOT NULL,
    finished_at      TIMESTAMPTZ,
    outcome          TEXT         NOT NULL
        CHECK (outcome IN ('ok','error','cancelled','timeout','policy_blocked','in_progress')),
    error_class      TEXT,                        -- NULL unless outcome in ('error','timeout','policy_blocked')
    tokens_total     BIGINT,
    cost_usd_micros  BIGINT,                      -- cost in micro-USD for integer math
    redaction_profile TEXT        NOT NULL,       -- which redaction policy ran on write
    retention_class  TEXT         NOT NULL,       -- 'short' / 'standard' / 'forensic' / 'legal-hold'
    retention_until  TIMESTAMPTZ  NOT NULL,       -- computed from retention_class at write time
    row_schema_version INT        NOT NULL,       -- schema version this row was written under
    created_at       TIMESTAMPTZ  NOT NULL DEFAULT now()
);

CREATE INDEX trace_run_tenant_time
    ON trace_run (tenant_id, started_at DESC);
CREATE INDEX trace_run_agent_build
    ON trace_run (agent_id, agent_build_ref, started_at DESC);
CREATE INDEX trace_run_outcome
    ON trace_run (outcome, started_at DESC)
    WHERE outcome <> 'ok';


-- ============================================================
-- TraceTurn: one row per model turn within a run.
-- A "turn" is a single model request/response (with its tool calls).
-- ============================================================
CREATE TABLE trace_turn (
    run_id        UUID        NOT NULL REFERENCES trace_run(run_id) ON DELETE CASCADE,
    turn_index    INT         NOT NULL,          -- 0-based, strictly increasing
    started_at    TIMESTAMPTZ NOT NULL,
    finished_at   TIMESTAMPTZ,
    model_binding TEXT        NOT NULL,          -- concrete (provider, model_id); from mod-406
    tool_contract_hash TEXT   NOT NULL,          -- hash of the tool-schema set in effect this turn
    tokens_in     INT,
    tokens_out    INT,
    cache_hit     BOOLEAN,                        -- prompt-cache signal from mod-406 exercise 03
    PRIMARY KEY (run_id, turn_index)
);


-- ============================================================
-- TraceEvent: the finest-grained record. Ordered within a turn.
--   kind is deliberately an enum-shaped TEXT so new kinds can be added
--   without a schema migration; the CHECK list is the current closed set.
-- ============================================================
CREATE TABLE trace_event (
    run_id       UUID        NOT NULL,
    turn_index   INT         NOT NULL,
    event_index  INT         NOT NULL,           -- strictly increasing per turn
    occurred_at  TIMESTAMPTZ NOT NULL,
    kind         TEXT        NOT NULL
        CHECK (kind IN (
            'system_prompt',
            'user_message',
            'developer_message',
            'model_request',
            'model_response',
            'tool_call',
            'tool_result',
            'planner_step',
            'guardrail_decision',
            'policy_decision',
            'error'
        )),
    actor        TEXT        NOT NULL
        CHECK (actor IN ('user','agent','tool','model','guardrail','policy','platform')),
    payload_inline JSONB,                        -- small payloads inlined (≤ 4 KiB)
    payload_blob_sha256 TEXT,                    -- large payloads referenced; exactly one of inline/blob is non-null
    payload_media_type TEXT,
    redaction_profile TEXT   NOT NULL,           -- which profile redacted this event
    attributes   JSONB,                          -- small metadata (tool_name, tool_call_id, cost_usd_micros)
    PRIMARY KEY (run_id, turn_index, event_index),
    FOREIGN KEY (run_id, turn_index) REFERENCES trace_turn(run_id, turn_index) ON DELETE CASCADE,
    CHECK (
        (payload_inline IS NOT NULL AND payload_blob_sha256 IS NULL)
        OR (payload_inline IS NULL AND payload_blob_sha256 IS NOT NULL)
    )
);

CREATE INDEX trace_event_kind
    ON trace_event (run_id, kind, turn_index, event_index);


-- ============================================================
-- TraceBlob: content-addressed pointer to object storage.
-- The bytes live in S3 / GCS / Azure Blob; this row is the index.
-- ============================================================
CREATE TABLE trace_blob (
    sha256       TEXT        PRIMARY KEY,         -- hex digest of the raw bytes
    bytes_len    BIGINT      NOT NULL,
    media_type   TEXT        NOT NULL,
    object_url   TEXT        NOT NULL,            -- opaque to this schema; consumer resolves it
    redaction_profile TEXT   NOT NULL,
    first_seen_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_ref_removed_at TIMESTAMPTZ               -- set when the last trace_event referencing it is deleted
);


-- ============================================================
-- TraceRunSummary: denormalized aggregate used by the eval seeder
-- and the operator dashboard; one row per run, written once at
-- run completion.
-- ============================================================
CREATE TABLE trace_run_summary (
    run_id            UUID PRIMARY KEY REFERENCES trace_run(run_id) ON DELETE CASCADE,
    turns             INT  NOT NULL,
    model_bindings    TEXT[] NOT NULL,            -- distinct bindings used in the run
    tool_names_used   TEXT[] NOT NULL,            -- distinct tool names called
    guardrail_blocks  INT  NOT NULL DEFAULT 0,
    policy_blocks     INT  NOT NULL DEFAULT 0,
    final_outcome     TEXT NOT NULL,
    final_response_blob_sha256 TEXT,              -- pointer into trace_blob for the final text
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### 2.3 JSON Schema for `payload_inline` by event kind

A `payload_inline` is a validated JSON document. The schemas below are the normative contract.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id":     "https://platform.example/trace/model_request.v1.json",
  "title":   "ModelRequest payload (TraceEvent kind=model_request)",
  "type":    "object",
  "required": ["messages", "tools", "model_binding", "parameters"],
  "properties": {
    "messages": {
      "type": "array",
      "items": { "$ref": "#/$defs/Message" }
    },
    "tools": {
      "type": "array",
      "items": { "$ref": "#/$defs/ToolDeclaration" }
    },
    "model_binding": {
      "type": "object",
      "required": ["provider", "model_id"],
      "properties": {
        "provider": { "type": "string" },
        "model_id": { "type": "string" },
        "region":   { "type": "string" }
      }
    },
    "parameters": {
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "temperature": { "type": "number" },
        "top_p":       { "type": "number" },
        "seed":        { "type": "integer" },
        "max_tokens":  { "type": "integer" }
      }
    }
  },
  "$defs": {
    "Message": {
      "type": "object",
      "required": ["role"],
      "properties": {
        "role":    { "enum": ["system", "user", "assistant", "tool", "developer"] },
        "content": { },
        "tool_call_id": { "type": "string" }
      }
    },
    "ToolDeclaration": {
      "type": "object",
      "required": ["name", "input_schema"],
      "properties": {
        "name":         { "type": "string" },
        "description":  { "type": "string" },
        "input_schema": { "type": "object" }
      }
    }
  }
}
```

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id":     "https://platform.example/trace/tool_call.v1.json",
  "title":   "ToolCall payload (TraceEvent kind=tool_call)",
  "type":    "object",
  "required": ["tool_call_id", "tool_name", "arguments"],
  "properties": {
    "tool_call_id": { "type": "string" },
    "tool_name":    { "type": "string" },
    "arguments":    { "type": "object" }
  }
}
```

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id":     "https://platform.example/trace/tool_result.v1.json",
  "title":   "ToolResult payload (TraceEvent kind=tool_result)",
  "type":    "object",
  "required": ["tool_call_id", "status"],
  "properties": {
    "tool_call_id": { "type": "string" },
    "status":       { "enum": ["ok", "error"] },
    "result":       { },
    "error": {
      "type": "object",
      "properties": {
        "class":   { "type": "string" },
        "message": { "type": "string" }
      }
    }
  }
}
```

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id":     "https://platform.example/trace/guardrail_decision.v1.json",
  "title":   "GuardrailDecision payload",
  "type":    "object",
  "required": ["decision", "guardrail_id"],
  "properties": {
    "decision":     { "enum": ["allow", "block", "redact", "warn"] },
    "guardrail_id": { "type": "string" },
    "rule_version": { "type": "string" },
    "reasons":      { "type": "array", "items": { "type": "string" } }
  }
}
```

Each `payload_inline` is validated against the schema identified by its `kind` before insertion. An unknown kind or a schema-violating payload is rejected at write time; the writer's retries do not re-attempt a malformed record.

### 2.4 Keys and ordering

- `run_id` is the single stable identifier the rest of the platform uses: the model gateway's `RouteDecision` (mod-406 exercise 01), the quota ledger (exercise 02), the billing event (exercise 04), and the evaluation harness all carry `run_id` as their join key.
- `(run_id, turn_index)` is the natural key of `trace_turn`; `turn_index` is strictly increasing within a run.
- `(run_id, turn_index, event_index)` is the natural key of `trace_event`; `event_index` is strictly increasing within a turn.
- `occurred_at` is a timestamp but not a key; monotonically-increasing event order comes from `event_index`, not wall-clock, because clock skew is real and ordering is semantic.
- Two events may share an `occurred_at` (fast tool loop); `event_index` is what breaks the tie.

### 2.5 Redaction at write time

Redaction is **not** a post-processing job. It happens in the writer, before the row is committed. The writer is given a `redaction_profile` at startup; the profile is a declarative set of patterns (regex, structured JSON-path, named-entity classes) and a decision (`mask`, `truncate`, `drop`, `hash`).

Three rules make this honest:

1. **The redaction profile name is recorded on every row.** A reviewer must be able to answer "which profile ran on this event?" without reading a side table that may have been edited.
2. **Redaction is logged as its own event.** When a `user_message` event is redacted, the writer emits an additional `guardrail_decision` event with `decision: "redact"` and the `guardrail_id` of the redactor. The raw bytes are never persisted; only the redacted ones.
3. **Hash-replacement preserves join keys.** Redacting a customer ID to `null` breaks evaluation seeding; redacting it to a stable salted hash (`"cust:" + sha256(salt || id)[:16]`) lets evaluators join across cases without recovering the identity.

### 2.6 Retention classes

A single store with uniform retention is wrong — some runs need to vanish quickly, some need to be held for forensics. The schema encodes the policy in two fields, `retention_class` and `retention_until`.

| Class | Default hold | Who sets it | Purpose |
|---|---|---|---|
| `short` | 7 days | Writer (default for low-signal runs: healthy, sampled out of dataset selection) | Minimize exposure of ordinary traffic. |
| `standard` | 30 days | Writer | Supports the evaluation seeder's sampling window. |
| `forensic` | 90 days | Writer + guardrail/policy events | Required when a policy or guardrail decision fired; feeds incident review. |
| `legal-hold` | indefinite | Operator | External legal request; immune to lifecycle deletion until explicitly released. |

Deletion is a lifecycle job that scans `retention_until <= now()` and deletes the `trace_run` (cascading to turns, events, and summaries). `trace_blob` rows are **not** deleted by the cascade; a separate reaper deletes blobs whose last-referencing event is gone **and** whose `last_ref_removed_at` is older than a declared grace window. The two-phase deletion means a mistaken event delete can still be reconstructed from the blob store inside the grace window.

Legal hold is a hard block: the lifecycle deleter skips any run whose `retention_class = 'legal-hold'` regardless of `retention_until`. Releasing legal hold is an explicit operator action logged as its own event.

### 2.7 Replay semantics

A replay takes a past `run_id`, a candidate agent build, and produces a new `TraceRun` (the "replayed" run) linked to the original via a `replay_of` field in the summary row. The replay:

- Uses the recorded `system_prompt`, `user_message`, and `developer_message` events as the seed turn.
- For each `tool_call` the candidate emits, the replay tries to match the call against a recorded `tool_call` in the original; if the arguments match within a declared tolerance (field-wise structural equality or declared equivalence), the recorded `tool_result` is returned without executing the tool.
- If the candidate emits a tool call the original did not — or omits one the original made — the replay records the divergence and either stops or falls through to live tool execution, depending on the replay policy.

The schema supports both "mocked replay" (tool outputs are always recorded) and "live replay" (tool is re-executed) by simply switching whether the replayer reads `tool_result` from the store or calls the live tool.

```sql
-- Linking replays to originals is a column on the summary, not a separate table.
ALTER TABLE trace_run_summary
    ADD COLUMN replay_of UUID REFERENCES trace_run(run_id) ON DELETE SET NULL,
    ADD COLUMN replay_policy TEXT
        CHECK (replay_policy IN (NULL, 'mocked', 'live', 'hybrid'));
```

### 2.8 Interaction with other exercises

- The **regression gate** (exercise 02) seeds its dataset by querying `trace_run_summary` with filters like "last 7 days, tenant X, final_outcome = 'ok', sampled to N." Each selected run is exported as an eval case, with the dataset manifest in exercise 04 recording the exact `run_id` list and the schema version.
- The **dataset manifest** (exercise 04) carries a `source: { trace_store: { run_ids: [...], schema_version: 1 } }` block. This lets a dataset be reconstructed if the trace store is still in retention — and lets a dataset be marked unreproducible once the originals are deleted.
- The **model gateway** (mod-406) writes `RouteDecision` events to a sibling store keyed on `(run_id, turn_index, attempt_index)`. The trace store records the **winning** attempt only; the losing attempts are joined from the RouteDecision log on demand.
- The **cost pipeline** (mod-406 exercise 04) pulls `tokens_in`, `tokens_out`, `cost_usd_micros` from `trace_turn` and `trace_run`, not from an independent counter. This is the point of using the same `run_id` everywhere.

### 2.9 Schema evolution

`row_schema_version` on every top-level row means a reader can always decide whether it understands a record. The evolution rules:

1. **Add fields optional.** New columns must be nullable or have a default; readers at the older schema version continue to work.
2. **Never rename a field in place.** Introduce a new field, dual-write for one release, switch readers, deprecate the old field.
3. **Changing an enum is a version bump.** Adding `kind='policy_decision'` is a minor-version bump; removing a kind is a major-version bump and requires a migration plan.
4. **Payload JSON Schemas are versioned per kind.** `model_request.v1.json`, `model_request.v2.json`, and so on. A reader selects the right schema based on `row_schema_version`.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Granularity | Run → Turn → Event (with inline/blob split) | One row per run (JSON blob) | Event-level granularity is what replay and forensics need; a blob-per-run collapses ordering, redaction, and retention into a single opaque field. |
| Join key | `run_id` propagated platform-wide | Trace store's own primary key | Multiple subsystems need to join on the same identifier (gateway, quota, billing, eval). A trace-only ID would force N translation tables. |
| Ordering | Explicit `turn_index` / `event_index` | `occurred_at` alone | Clock skew is a real thing in any multi-process pipeline; semantic order needs its own field. |
| Payload storage | Content-addressed blobs for anything > 4 KiB | Everything in-row | Dedupe (system prompts, tool-output boilerplate), cheaper storage tier, smaller hot table. |
| Redaction | At write time, in the writer | Nightly batch pass | Nightly means the raw bytes exist on disk for up to 24 hours; also, a nightly pass that fails leaves PII in the table silently. |
| Redaction identity | Stable salted hash for IDs | Null-out | Null-out breaks eval joins (same user → different cases); salted-hash preserves the join. |
| Retention | Class + wall-clock `retention_until` | Single global TTL | Forensic runs need 90 days; short-signal runs should vanish in a week. One TTL cannot satisfy both. |
| Lifecycle deletion | Two-phase (events then blobs, with grace) | One-phase cascade | Mistaken deletion is reversible inside the grace window; single-phase is a cliff. |
| Legal hold | Hard-block flag | Longer retention_until | Retention is time-based; legal hold is event-based and must survive policy changes to the retention class. |
| Enum shape | `TEXT` + `CHECK` list | Native PG enum | Adding a kind in a native enum is a schema change; a `CHECK` list is easier to evolve, and the application still validates. |
| Row schema version | On every top-level row | Global schema version table | Readers can decide per-row whether they understand it. Global version is a lie once you have mixed-version data. |
| Replay-of pointer | Column on the summary | Separate replay table | Replays are themselves runs; the pointer is a one-field hop and does not need a new table. |
| Tool-contract hash | Per turn | Per run | Tool sets can change between turns (an agent swaps a tool in mid-run); hashing per turn keeps replay faithful. |

---

## 4. Validation steps

A trace/replay schema passes review when:

1. **Three-level model exists.** Run → Turn → Event (or an equivalent naming) with explicit ordering fields at each level.
2. **`run_id` is the platform-wide join key.** The schema does not introduce a trace-only primary key that other subsystems must translate to.
3. **Inline-or-blob invariant is enforced.** Exactly one of `payload_inline` / `payload_blob_sha256` is non-null (or equivalent); the schema states and enforces this.
4. **JSON Schemas exist for every event kind** that carries structured payload (model_request, tool_call, tool_result, guardrail_decision at minimum).
5. **Redaction is recorded.** Every row that was redacted carries the profile name, and the redaction event itself is traceable.
6. **Retention is multi-class** with a legal-hold hard-block.
7. **Lifecycle deletion is two-phase.** Blob reaping is separate from row deletion, and a grace window is stated.
8. **Schema versioning is per-row** (`row_schema_version` or equivalent), not global.
9. **Replay semantics are described.** The schema says what "replay" means (seed turns, tool-call matching rule, divergence handling) and how the replayed run links to the original.
10. **Standards mapping is present.** The redaction and retention design cites the NIST AI RMF MANAGE and MEASURE functions; the forensic retention class names the OWASP ML Top 10 and MITRE ATLAS categories that motivate it.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Granularity | Blob-per-run | Two levels | Run / Turn / Event with explicit ordering fields |
| Keys & join | New trace-only ID | `run_id` referenced | `run_id` is the platform-wide join; schema shows the join in a worked query or ERD |
| Payload shape | Inline only or blob only | Mixed without invariant | Inline/blob exclusive invariant enforced |
| JSON Schemas | None | Prose description | JSON Schema per event kind, versioned |
| Redaction | Prose-only | Field for profile | Profile recorded on every row + redaction event emitted |
| Retention | Single TTL | Multiple classes | Classes + legal hold + two-phase deletion |
| Versioning | Global / none | Mentioned | Per-row schema version + evolution rules |
| Replay | Not addressed | Replay mentioned | Seed-turn semantics + tool-call matching + replay-of link |
| Cross-plane integration | Not addressed | Mentioned | Field-level naming for gateway, quota, billing, eval seeder |
| Standards mapping | None | Generic | NIST RMF function + OWASP ML + MITRE ATLAS mapped to specific design fields (redaction, retention, legal hold) |

Pass = 12/20 with no zero on keys & join, redaction, or retention.

---

## 6. Common mistakes

- **"Just dump the whole conversation as a JSON blob per run."** Collapses ordering, redaction, and retention into one opaque field; every operation becomes a scan-and-reparse.
- **Inventing a trace-only primary key.** Every other subsystem (gateway, quota, billing, eval) now needs a translation table. The single platform-wide `run_id` is the forcing function that keeps the schemas consistent.
- **Timestamps as the ordering field.** Two tool calls can share a millisecond in a fast loop; replay then sees a nondeterministic order. Use explicit indices.
- **Redacting as a nightly job.** Raw PII sits on disk for up to a day. Even if the job never fails, the exposure window is a compliance problem on its own.
- **Null-out instead of salted hash for identifiers.** Breaks eval seeding joins; replays that rely on recognizing a user cannot be reconstructed.
- **Single global TTL.** Forensic runs must outlive routine ones, and legal hold must outlive both. One TTL forces every run to the longest retention and inflates cost and risk.
- **One-phase cascade deletion.** A mistaken `DELETE` loses the bytes; two-phase with a blob grace window gives a reversible window.
- **Native enums for kinds.** Each new kind is a migration; the `TEXT` + `CHECK` pattern lets the enum evolve without downtime.
- **Global schema version.** Once mixed-version data exists, a global version number is a lie. Per-row versions let readers decide.
- **Replays without a recorded `replay_of` link.** Replay results float free of the original they replayed, and the eval seeder cannot tell a replay from an organic run.
- **Writing `tool_result` bytes raw.** Tool outputs often contain secrets fetched from internal systems; the same redaction profile has to run on tool results, not just user inputs.
- **Storing provider API keys or bearer tokens in `attributes`.** The schema is not a good place for secrets; a `redaction_profile` that strips authorization headers at write time must be mandatory.

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
