# Exercise 02 — Durable Execution Substrate Bakeoff (Solution)

> Module: `mod-402-agent-runtime-service-and-durable-execution`
> Type: design / evaluation exercise (worked example + decision rationale + rubric)

---

## 1. Solution overview

The deliverable is a **decision record** that selects a durable-execution substrate for the agent runtime, against the specific shape of agent workloads: long-lived tool-use loops (seconds to days), partial failures, non-deterministic model calls, non-idempotent tools, humans-in-the-loop, and strict multi-tenancy.

A strong answer does three things:

1. **Names the workload properly.** "Agent runs" are not generic workflows; they are *mostly-deterministic orchestration around non-deterministic activities*. Picking a substrate without naming this leads to the wrong tradeoff.
2. **Evaluates candidates against a weighted criteria matrix**, not a feature checklist.
3. **Commits to one choice with a time-boxed revisit**, instead of "we'll support all of them."

The worked answer below selects **a workflow-as-code durable-execution engine** (Temporal-style) as the primary substrate, with a thin **runtime adapter layer** so the substrate can be swapped later. The rationale and rubric apply to any candidate the learner picks, as long as they justify it against the criteria.

---

## 2. Worked implementation

### 2.1 Workload characterization (write this first)

| Property | Agent runs | Why it matters for substrate choice |
|---|---|---|
| Duration | Seconds to days (human-in-the-loop, scheduled follow-ups) | Must survive process restarts and deploys; tasks can't live in an in-memory future |
| Fan-out | Tool calls per turn: 0–N, usually small; parallel sub-agents possible | Needs child-workflow / parallel-activity primitives |
| Determinism | Orchestration code is deterministic; model calls and tools are not | Needs event-sourced replay with activities marked non-deterministic |
| Idempotency | Tools vary: some safe to retry, others not (payments, emails) | Needs per-activity idempotency keys + retry policies; see exercise 03 |
| Human in the loop | Common (approvals, clarifying questions) | Needs signals / wait-for-external-event primitives |
| Versioning | New prompts, new tools, new models ship weekly | Needs workflow versioning (`GetVersion`-style) without breaking in-flight runs |
| Multi-tenancy | Hard isolation required | Needs namespace / task-queue isolation, per-tenant quotas |
| Observability | Required: traces, metrics, replay for eval | Substrate must emit or integrate with OpenTelemetry cleanly |
| Volume | Variable; bursty; cost-sensitive | Pricing model matters (per action vs per host) |

### 2.2 Candidate substrates (platform-level categories)

The exercise is *not* a product beauty contest; it is category-level. The learner should map any candidate they consider into one of these.

| Category | What it is | Representative implementations | Programming model |
|---|---|---|---|
| **Workflow-as-code durable execution** | Event-sourced engine that replays orchestrator code deterministically; activities are side-effecting leaves | Temporal, Cadence, DBOS, Restate | Imperative code in a general-purpose language |
| **Managed state-machine orchestrator** | Declarative state machine stored and advanced by a cloud service | AWS Step Functions, Azure Durable Functions (declarative mode), GCP Workflows | DSL / JSON definitions |
| **Queue + worker + outbox (DIY)** | A queue (SQS/Kafka/RabbitMQ) + workers + a database with an outbox table for atomic state transitions | Any queue + any DB | Custom, per-team |
| **Actor runtime** | Virtual actors with per-id state and reminders | Microsoft Dapr Workflow / Orleans | Actor messages |
| **Agent-framework built-ins** | A runtime bundled with an agent framework; typically process-local or DB-backed, less strict determinism | Framework-internal persistence | Framework-specific |

### 2.3 Criteria and weights (the bakeoff matrix)

Weights reflect agent-platform priorities. Learners may adjust weights; they must justify them.

| # | Criterion | Weight | What "excellent" looks like |
|---|---|---|---|
| 1 | Long-run durability (survives worker crashes, deploys, zone outages) | 5 | Event history persisted on every step; replay restores exact state; HA by default |
| 2 | Deterministic replay around non-deterministic activities | 5 | Clean activity boundary; replay does not re-execute side effects |
| 3 | Idempotency primitives (keys, per-activity retry policies, backoff) | 5 | First-class; not a per-team invention |
| 4 | Human-in-the-loop (signals / wait-for-event, timers of days+) | 4 | Built-in signal and timer primitives |
| 5 | Versioning of in-flight workflows | 4 | Documented pattern (e.g., `GetVersion`) that avoids breaking running state |
| 6 | Multi-tenant isolation (namespaces, per-tenant quotas) | 4 | Hard namespace boundary; quota knobs; observable per-tenant |
| 7 | Observability (OpenTelemetry, per-activity metrics, replay for debug) | 4 | Native OTel export; event history inspectable by on-call |
| 8 | Operational cost & team load (ops burden, licensing, cloud spend) | 3 | Managed offering or small, well-understood self-hosted footprint |
| 9 | Programming model fit (expresses retries, timeouts, child workflows cleanly) | 3 | Agent loop can be written in <200 lines; no YAML walls |
| 10 | Ecosystem & longevity (vendor lock-in risk, community, SDK maturity) | 2 | Multiple SDKs; active releases; migration story |

Score each candidate per criterion on 0–3, multiply by weight, sum. The scoring is a tool; the decision is written prose.

### 2.4 Worked matrix (illustrative, not an endorsement)

Scores below are *illustrative placeholders for the bakeoff format*. A real decision record requires the learner to score each candidate from first-hand evaluation against the specific workload.

| Criterion (weight) | Workflow-as-code | Managed state-machine | DIY queue + outbox | Actor runtime | Agent-framework built-in |
|---|---|---|---|---|---|
| 1 Durability (5) | 3 | 3 | 2 | 3 | 1 |
| 2 Replay (5) | 3 | 2 | 1 | 2 | 1 |
| 3 Idempotency (5) | 3 | 2 | 1 | 2 | 1 |
| 4 Human-in-loop (4) | 3 | 2 | 1 | 2 | 2 |
| 5 Versioning (4) | 3 | 1 | 1 | 2 | 1 |
| 6 Multi-tenant (4) | 2 | 2 | 2 | 2 | 1 |
| 7 Observability (4) | 3 | 2 | 1 | 2 | 1 |
| 8 Op cost (3) | 2 | 3 | 2 | 2 | 3 |
| 9 Prog model (3) | 3 | 1 | 2 | 2 | 3 |
| 10 Ecosystem (2) | 3 | 3 | 3 | 2 | 1 |
| **Weighted total** | **115** | **85** | **61** | **86** | **55** |

### 2.5 Recommended choice (worked example)

**Primary substrate: workflow-as-code durable execution** (Temporal-class), fronted by a thin runtime adapter.

Rationale (short form):

- The agent loop is naturally expressed as deterministic orchestration around non-deterministic activities. Workflow-as-code engines are built for exactly that shape.
- Deterministic replay is the single highest-leverage capability for exercise 03 (checkpoint and resume), for mod-407 (eval replay), and for mod-408 (observability — replayable incidents).
- Signals + long timers cover human-in-the-loop and scheduled follow-ups without bolting on a second system.
- Versioning is a known-solved problem in this category rather than a retrofit.
- The adapter layer absorbs the one real risk (vendor coupling) and preserves the ability to swap to a managed state-machine for cost-tier workloads later.

Trade-offs the team is accepting:

- Higher operational floor than a DIY queue: either run the engine ourselves (team load) or pay for the managed offering (cloud cost).
- Programming-model constraints: orchestration code must stay deterministic — contributor onboarding and lint rules required.
- Lock-in: mitigated by the adapter; not eliminated.

**Revisit**: 12 months after GA or when either (a) a tenant's cost-per-run exceeds target by 2× or (b) two or more teams report repeated versioning pain, whichever comes first. Explicit revisit prevents "the first choice becomes forever."

### 2.6 Adapter layer (the "glue" that makes the choice reversible)

```
# Platform-owned interface. Agent code never imports the substrate SDK directly.
class Orchestrator:
    def start(self, workflow_name: str, input: dict, *,
              tenant_id: str, idempotency_key: str,
              retry_policy: RetryPolicy, timeout: Duration) -> RunHandle: ...
    def signal(self, run_id: str, name: str, payload: dict) -> None: ...
    def wait_for(self, run_id: str, event: str, timeout: Duration) -> Event: ...
    def activity(self, name: str, fn: Callable, *,
                 retry: RetryPolicy, idempotency: IdempotencyPolicy,
                 side_effects: bool) -> Activity: ...
    def cancel(self, run_id: str, reason: str) -> None: ...
```

Behind the adapter, the first implementation targets the chosen workflow-as-code engine. A second implementation (managed state-machine or DIY) can follow without changing agent code.

---

## 3. Decision rationale (what we chose and what we rejected)

| Option | Why not (as primary) |
|---|---|
| Managed state-machine orchestrator | Declarative DSLs are painful for agent-shaped logic (dynamic tool graphs, loops). Versioning in-flight runs across DSL edits is awkward. Strong fit for *fixed* pipelines, not for agent runs. Keep as a possible secondary tier. |
| DIY queue + workers + outbox | Every team ends up reimplementing retries, timeouts, signals, versioning, and replay — and getting it subtly wrong. Fine for low-volume side quests, wrong default for the platform. |
| Actor runtime | Workable but puts determinism / replay burden on the application. Great for stateful services; awkward for agent orchestration where replay is the key capability. |
| Agent-framework built-in persistence | Couples platform durability to a framework choice. Reduces portability across frameworks — a non-goal violation. |

---

## 4. Validation steps

A submission passes review when:

1. **Workload characterization** (section 2.1) is present and specific — not generic "we run workflows."
2. **Criteria matrix** names each criterion, assigns a weight, and justifies each weight in one sentence.
3. **At least three candidates** are scored, with notes citing where the score came from (documentation, prototype, benchmark). Un-sourced scores are flagged.
4. **One primary choice** is named. The decision record is prose, not just a total.
5. **Trade-offs are explicit.** Each of the top three unchosen candidates has a one-paragraph "why not."
6. **An adapter layer** or equivalent reversibility mechanism is described.
7. **A revisit trigger** is stated — a date, a metric threshold, or a team-load signal.
8. **Mapping to standards**: at least one risk from NIST AI RMF (e.g., MAP / MANAGE on resource and reliability) is tied to a specific substrate capability.

---

## 5. Rubric (grading)

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Workload characterization | Absent / generic | Partial (duration + fan-out only) | Covers duration, determinism, idempotency, human-in-loop, versioning, isolation |
| Criteria and weights | Unweighted list | Weighted but unjustified | Weighted with one-sentence justification per criterion |
| Candidate coverage | One candidate | Two–three candidates | ≥3 candidates incl. one managed, one self-hosted, one DIY |
| Scoring sources | None | Documentation only | Mix of docs + prototype or benchmark; gaps marked |
| Decision prose | "The score says X" | Names choice but not trade-offs | Choice + trade-offs + what we accept |
| Reversibility | None | Adapter mentioned | Adapter sketched with interface or pseudo-code |
| Revisit trigger | None | Vague ("in a year") | Specific metric or event |
| Standards mapping | None | Referenced loosely | Specific NIST / ATLAS / OWASP control tied to a substrate capability |

Pass = 12/16 with no zero on workload characterization, decision prose, or reversibility.

---

## 6. Common mistakes

- **Scoring a feature checklist instead of a workload fit.** "Candidate X supports retries" is not the same as "candidate X supports retries in a way our agents can use without each team re-implementing idempotency."
- **Letting the SDK leak into application code.** Without an adapter, the first substrate becomes the only substrate.
- **Picking the DIY queue "because it's cheap."** Cost of six months of outbox bugs exceeds any license fee. Only pick DIY after naming the shape of workflows that justify it.
- **Ignoring versioning.** Agent prompts, tool catalogs, and model identities change weekly; in-flight workflow runs need a documented versioning story. A substrate that doesn't offer one will haunt the team.
- **"We'll support all three."** Multi-substrate platforms double the on-call surface and halve the depth of operational knowledge on each. Pick one; keep the door open with an adapter.
- **No revisit trigger.** The first choice silently becomes the forever choice. Make the revisit a calendar event or a metric alarm.
- **Treating determinism as optional.** Non-deterministic orchestration code destroys replay, which destroys exercise 03 and mod-407's eval-driven debugging. Treat it as a hard constraint and set lint rules.
- **Scoring without sources.** Scores that aren't tied to a doc link, a prototype run, or a vendor behavior under test are opinions — flag them in review.

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
