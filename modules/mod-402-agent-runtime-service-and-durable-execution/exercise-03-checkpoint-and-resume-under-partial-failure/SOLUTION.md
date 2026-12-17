# Exercise 03 — Checkpoint and Resume Under Partial Failure (Solution)

> Module: `mod-402-agent-runtime-service-and-durable-execution`
> Type: implementation exercise (runnable pseudocode + validation steps + rubric)

---

## 1. Solution overview

The agent loop runs across worker crashes, pod rescheduling, deploys, and tool-call timeouts. The job of this exercise is to produce a **resume-safe agent loop** whose behavior satisfies three invariants:

- **I1 — At-most-once side effects.** No non-idempotent tool (payment, email, external write) executes twice under any crash timing.
- **I2 — At-least-once progress.** The loop eventually moves forward; a crash does not trap a run.
- **I3 — Replay equivalence.** A successful resume produces the same final state (up to step ordering) as if no crash had occurred.

Three building blocks together deliver those invariants:

1. **Durable step log** (append-only). Every intent-to-act and every observed-result is recorded before the side effect is externally visible.
2. **Idempotency keys per side effect.** Each tool call carries a deterministic key; retries use the same key so the tool side or a platform-side deduper collapses duplicates.
3. **Transactional outbox** between the step log and the tool caller, so "I decided to call tool X" and "I actually called tool X" cannot diverge across a crash.

The worked implementation below is language-neutral pseudocode plus a Python reference. It is designed to drop in behind the Session State Contract from exercise 01 and to be hosted by any durable-execution substrate from exercise 02 (or, as shown, by plain workers + Postgres).

---

## 2. Worked implementation

### 2.1 Data model

```
-- steps: one row per *intent* or *observation* in a run
CREATE TABLE agent_steps (
  run_id              TEXT    NOT NULL,
  seq                 BIGINT  NOT NULL,         -- dense, monotonic per run_id
  step_type           TEXT    NOT NULL,         -- 'plan' | 'tool_call' | 'tool_result' | 'model_call' | 'model_response' | 'commit'
  idempotency_key     TEXT,                     -- NULL for pure reads
  payload             JSONB   NOT NULL,         -- inputs for a call; result for an observation
  checkpoint          BOOLEAN NOT NULL DEFAULT FALSE,
  created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (run_id, seq)
);

-- outbox: pending externally-visible actions, claimed by the dispatcher
CREATE TABLE agent_outbox (
  run_id              TEXT    NOT NULL,
  seq                 BIGINT  NOT NULL,         -- matches a 'tool_call' or 'model_call' step
  idempotency_key     TEXT    NOT NULL,
  target              TEXT    NOT NULL,         -- tool name or model endpoint
  payload             JSONB   NOT NULL,
  status              TEXT    NOT NULL,         -- 'pending' | 'in_flight' | 'done' | 'failed'
  leased_by           TEXT,                     -- worker id
  leased_until        TIMESTAMPTZ,
  attempt             INT     NOT NULL DEFAULT 0,
  PRIMARY KEY (run_id, seq)
);

-- result cache: idempotent read-after-write for side-effecting calls
CREATE TABLE tool_result_cache (
  idempotency_key     TEXT    PRIMARY KEY,
  result              JSONB   NOT NULL,
  observed_at         TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

The step log plays the role of the conversation layer from exercise 01's contract; the outbox + result cache are the resume-safety machinery.

### 2.2 Idempotency key derivation

Derive deterministically from information available during replay:

```
idempotency_key = hash(
    run_id,
    seq,                         # position in the step log is deterministic on replay
    tool_name,
    canonical_json(tool_args)    # stable key ordering
)
```

Properties:

- On replay, `run_id` and `seq` are known, so the same key is regenerated. Tools and the deduper collapse duplicate calls.
- `canonical_json(tool_args)` means a byte-identical retry hits the cache; a semantically-different retry gets a new key (and is a bug to investigate — the orchestration should be deterministic).

### 2.3 The step loop

```python
def run_step(run_id: str):
    """One iteration; called repeatedly until a 'commit' step is written."""
    with db.begin() as tx:                                   # SERIALIZABLE
        state = load_state(tx, run_id)                       # replays step log
        if state.is_terminal:
            return

        decision = plan_next_step(state)                     # deterministic given state

        if decision.kind == "model_call":
            seq = append_step(tx, run_id, "model_call",
                              payload=decision.request,
                              idempotency_key=derive_key(run_id, state.next_seq,
                                                         "model", decision.request))
            enqueue_outbox(tx, run_id, seq, target=decision.model,
                           idempotency_key=...)
        elif decision.kind == "tool_call":
            seq = append_step(tx, run_id, "tool_call",
                              payload=decision.call,
                              idempotency_key=derive_key(run_id, state.next_seq,
                                                         decision.call.name, decision.call.args))
            enqueue_outbox(tx, run_id, seq, target=decision.call.name,
                           idempotency_key=...)
        elif decision.kind == "commit":
            append_step(tx, run_id, "commit", payload={}, checkpoint=True)
            return
        # tx commit here — intent is durable BEFORE the side effect is attempted
```

```python
def dispatch_outbox(worker_id: str):
    """Claim a pending outbox row, invoke, record result, delete row."""
    row = claim_one(worker_id, lease=Duration("30s"))
    if row is None:
        return

    # Idempotency-first: if we have a cached result, record it and skip the call.
    cached = cache_get(row.idempotency_key)
    if cached is not None:
        record_result(row, cached, source="cache")
        return

    try:
        result = invoke(row.target, row.payload,
                        idempotency_key=row.idempotency_key,     # tool-side dedupe if supported
                        timeout=Duration("...",))
    except TransientError as e:
        bump_attempt_and_release(row, backoff=exp_backoff(row.attempt))
        return
    except NonRetriableError as e:
        record_result(row, {"error": str(e)}, source="tool", terminal=True)
        return

    cache_put(row.idempotency_key, result)
    record_result(row, result, source="tool")

def record_result(row, result, *, source: str, terminal: bool = False):
    with db.begin() as tx:
        append_step(tx, row.run_id, "tool_result",
                    payload={"seq_ref": row.seq, "result": result, "source": source},
                    idempotency_key=None)
        mark_outbox_done(tx, row.run_id, row.seq, terminal=terminal)
        if is_checkpoint_boundary(row):
            mark_checkpoint(tx, row.run_id, row.seq)
```

### 2.4 Resume logic

A worker that picks up an orphaned run follows the same two entry points — `run_step` and `dispatch_outbox` — with these additional rules:

1. **Replay the step log to rebuild state.** No side effects during replay. `plan_next_step(state)` must be a pure function of `state`; non-determinism (clocks, random, external reads not in the log) is forbidden inside it.
2. **Finish any `in_flight` outbox row before planning.** If an outbox row is `in_flight` with expired lease, treat it as pending with `attempt+1` and call through `dispatch_outbox`. The idempotency key ensures the tool side (or the result cache) collapses duplicates.
3. **If an outbox row is `done` but no `tool_result` step exists**, write the `tool_result` step from the cache before planning. This is the "crashed between tool success and step-log write" case.
4. **Honor terminal errors.** A non-retriable result ends the run; the step log carries the terminal `commit` step.

### 2.5 Checkpoints

A checkpoint is a *marked* row in the step log, not a separate snapshot. The checkpoint boundary is defined by the orchestration — typically after a tool result that materially advances the run (e.g., after a successful payment, after a file write, after a human approval).

```python
def mark_checkpoint(tx, run_id, seq):
    tx.execute("UPDATE agent_steps SET checkpoint = TRUE "
               "WHERE run_id = %s AND seq = %s", (run_id, seq))
```

Why a mark instead of a snapshot:

- The step log is already the source of truth; snapshotting duplicates it.
- Resume reads the log from the latest checkpoint forward, which is O(small) in the common case.
- Durable-execution substrates from exercise 02 can host the step log and marks natively (event history + "sticky" marker).

---

## 3. Crash timing walk-through (the audit)

Enumerate failure points and show which invariant each path satisfies.

| Crash point | What's in the log | What's in the outbox | Resume behavior | Invariants |
|---|---|---|---|---|
| Before `plan_next_step` returns | Nothing new | Nothing new | Re-plan from last state | I3 |
| After `append_step("tool_call")` + `enqueue_outbox`, before dispatcher claims | `tool_call` present; no `tool_result` | `pending` row | Dispatcher claims, invokes with idem key | I1 (dedupe if a ghost prior invocation existed), I2 |
| After dispatcher claims (`in_flight`), before tool call completes | `tool_call` present | `in_flight` with lease | Lease expires; next worker treats as `pending` attempt+1; idem key dedupes if tool actually ran | I1, I2 |
| After tool call succeeds, before `record_result` commit | `tool_call` present | `in_flight` | Cache has the result (or not, if the crash was before `cache_put`); resume re-invokes with same idem key → tool or deduper returns same result; `record_result` fires | I1, I3 |
| After `record_result` commits | `tool_result` present | `done` or deleted | Loop continues with new state | — |
| During `record_result` tx (after append, before mark `done`) | `tool_result` present | still `in_flight` | Resume sees `tool_result` for `seq` → marks outbox `done` before planning | I3 |

Case "step-log write succeeds, outbox mark fails" requires either a single transaction (shown above) **or** the outbox-pattern invariant that `tool_result` existence implies "done" for `seq` — which is cheap to check on resume.

---

## 4. Validation steps

The submission is validated by chaos-style tests driven by a controllable fault injector. A reference set of scenarios is listed below; the submission is required to run and pass all of them, or document deviations.

### 4.1 Required scenarios

| # | Scenario | Pass condition |
|---|---|---|
| S1 | Clean run | Terminal `commit` written; exactly one external invocation per tool call |
| S2 | Kill worker between `append_step("tool_call")` commit and outbox claim | Tool still invoked exactly once; `tool_result` written; run completes |
| S3 | Kill worker after tool returns 200 but before `record_result` commits | Exactly one external effect; on resume, `tool_result` written from cache; run completes |
| S4 | Tool returns 5xx twice, then 200 | Three attempts logged; idem key stable; one externally-visible effect at tool-side (dedupe); run completes |
| S5 | Tool returns `NonRetriableError` | Terminal `commit` with error recorded; no retry; no subsequent `tool_call` on resume |
| S6 | Lease holder pauses past lease | Second worker claims; first worker's late write rejected by lease epoch; no double effect |
| S7 | Deploy mid-run (rolling restart) | All in-flight runs resume without data loss; no double effects |
| S8 | Replay-equivalence check | Re-running the orchestrator against the step log (dry-run) yields the same decisions byte-for-byte |

### 4.2 Static checks

- `plan_next_step` is statically scanned for forbidden calls (`time.now`, `random`, uncached HTTP, env reads). The simplest enforcement is a linter rule or a sandboxed import list.
- `idempotency_key` is derived — not supplied by caller — so a reviewer can `grep` for direct `idempotency_key=` literals and reject them.
- Every `tool_call` has a paired `tool_result` or a terminal error in every completed run (query across `agent_steps`).

### 4.3 Reference test harness (pseudocode)

```python
def test_resume(scenario):
    fs = FaultScheduler(kill_at=scenario.kill_point)
    with controlled_tools(scenario.tool_behaviors):
        run_id = start_run(scenario.input, fault_scheduler=fs)
        workers = spawn_workers(n=3, fault_scheduler=fs)
        result = wait_for_terminal(run_id, timeout=scenario.deadline)

    # Invariants
    assert tool_invocation_count(scenario.tool_name) == scenario.expected_calls
    assert step_log_is_consistent(run_id)
    assert dry_run_replay(run_id).decisions == recorded_decisions(run_id)
```

---

## 5. Rubric (grading)

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Step log | Mutable state only | Append-only but no `seq` | Append-only, dense `seq`, per-run ordering |
| Outbox | Not used (tools called from loop) | Present but not atomic with step append | Transactional with step append; leases; attempt counter |
| Idempotency keys | Not present | Caller-supplied | Deterministically derived from `(run_id, seq, tool, args)` |
| Replay purity | Side effects allowed in planner | Side effects discouraged | Planner is pure; lint/sandbox enforces |
| Crash walk-through | Missing | Covers happy path and one failure | Covers all crash points in §3 or equivalent table |
| Resume scenarios passed | None / S1 only | S1–S3 | All of S1–S8 |
| Terminal / non-retriable handling | Retries forever | Single terminal path | Documented terminal path + persisted error |
| Checkpointing | Separate snapshot copy | Mark-based but ad hoc | Mark-based on log, resume reads from last checkpoint |
| Standards mapping | None | Generic | OWASP ML / ATLAS / NIST clauses tied to specific mitigations (e.g., retry-storm → resource exhaustion → admission control handoff to exercise 04) |

Pass = 12/16 with no zero on step log, outbox, idempotency, or replay purity.

---

## 6. Common mistakes

- **Side-effect-before-log.** Calling the tool first and writing the step on success. Any crash between the tool call and the write doubles effects on resume.
- **Caller-supplied idempotency keys.** A key chosen by the agent at runtime is not stable across replay. Derive it.
- **Non-pure planners.** Reading `time.now()`, external state, or random values inside the planner breaks replay equivalence. If you need the clock, write the timestamp as an observation step and re-read it on replay.
- **Snapshot-based checkpoints that drift from the log.** Two sources of truth is one too many. Mark the log.
- **Infinite retry on `NonRetriableError`.** Classify errors at the adapter. Make "give up" an ordinary code path with a persisted terminal step.
- **Shared idempotency across runs.** Scoping the key only by `(tool, args)` means two legitimate runs collapse into one tool call. Always include `run_id` and `seq`.
- **Pretending the tool is idempotent "because the docs say so."** Many are only idempotent *within a window*. If the window is shorter than your lease, you still double-pay. Verify by test.
- **No lease fencing.** Two workers can both think they own a run. Use monotonic lease epochs on `agent_outbox` and reject late writes from older epochs.
- **No cross-reference to admission control.** A retry storm is a resource-exhaustion event (relevant to OWASP ML Top 10's resource-exhaustion class). Exercise 04 owns the budget; this exercise owns correctness. Both need to co-exist or the retry policy becomes a self-DoS.

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
