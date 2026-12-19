# Exercise 04 — Incident Playbook for a Runaway Agent Loop (Solution)

> Module: `mod-410-reliability-engineering-and-sre-for-agents`
> Type: implementation exercise (runnable playbook + detection and action artifacts + decision rationale + rubric)

---

## 1. Solution overview

A **runaway agent loop** is a specific production failure mode of agent platforms: an agent enters a state in which it continues to issue model calls, tool calls, or sub-agent invocations without converging on a terminal state (completed, failed, cancelled). Left unchecked, a runaway loop (a) burns the tenant's declared budget in minutes, (b) burns neighboring tenants' shared resources (model-gateway quota, sandbox capacity, rate-limited third-party tools), (c) emits a flood of telemetry that can mask unrelated incidents, and (d) may continue to execute instructions from an adversary if the loop was induced by prompt injection.

A platform that only has an abstract policy response ("we will throttle" or "we will cancel") is not prepared. This exercise's deliverable is an **executable incident playbook**: a document on-call can follow at 03:00, with named detection signals, named actions mapped to real control-plane surfaces, named decision points, and named post-incident tasks. The playbook does not define SLIs (that is [[exercise-01-sli-and-slo-catalog-for-agent-workloads]]), the error-budget policy that classifies the burn (that is [[exercise-02-error-budget-policy-for-platform-tenants]]), or the chaos drills that rehearse it (that is [[exercise-03-chaos-drill-matrix-and-scorecard]]). It consumes all three.

The playbook has four phases, chosen to match NIST SP 800-61r2's incident-handling lifecycle (Preparation; Detection and Analysis; Containment, Eradication, and Recovery; Post-Incident Activity) and adapted for the specifics of an agent workload.

---

## 2. Worked implementation

### 2.1 Taxonomy — what counts as a runaway loop

The playbook responds to five sub-classes. Mis-classification during response is a common cause of wrong containment action, so the taxonomy is in the playbook, not in a secondary reference.

| ID | Sub-class | Detection heuristic | Typical cause |
|---|---|---|---|
| R-A | Tool-call loop | Same (or near-same) tool called ≥ N times within a session, with similar arguments and no progress on the goal | Prompt pattern, logic bug, tool returning an ambiguous retry signal |
| R-B | Self-invocation / subagent loop | Agent recursively spawns subagents whose behavior does not reduce the problem | Orchestrator prompt, missing budget propagation |
| R-C | Token-amplification loop | Each turn's context grows faster than the task completes | Unbounded conversation memory, retrieval loop |
| R-D | Retry amplification | The agent interprets a transient error as a reason to retry without backoff | Missing retry policy, poor error handling in prompt |
| R-E | Induced loop | The loop was caused by adversarial input (prompt injection in retrieved content or tool output) | OWASP LLM01 Prompt Injection; MITRE ATLAS prompt-injection techniques |

R-E has a materially different response profile: the containment steps for R-E include safety-plane engagement and a post-incident investigation that may touch adversarial threat intel; R-A through R-D are platform-reliability incidents first.

### 2.2 Severity ladder

| Severity | Trigger |
|---|---|
| **SEV-4** | Single tenant, single session, bounded in < 5 minutes by platform limits. Logged; no page. |
| **SEV-3** | A single tenant exceeds E-02 (runaway-session rate) threshold; budget intact; no neighbor impact. Page tenant on-call. |
| **SEV-2** | Multiple sessions across one tenant; or neighbor impact detected (shared quota starvation); platform-wide SLOs at risk. Page platform SRE on-call. |
| **SEV-1** | Multiple tenants or platform-wide; or suspected adversarial cause (R-E) with potential data exfiltration. Page platform SRE on-call lead + safety on-call. |

Severity is set at detection and may be upgraded during response; downgrades require explicit sign-off from the incident commander.

### 2.3 Phase 1 — Preparation (already in place before the incident)

The playbook can only be executed if the following preparation is in place. On-call confirms these in the quarterly readiness review; drills (D-33, D-34, D-35 in [[exercise-03-chaos-drill-matrix-and-scorecard]]) exercise them.

- **Admission control hook** in the control plane with the ability to:
  - force-cancel a session by `run_id`
  - freeze all submissions from a tenant
  - tighten per-session token and tool-call budgets for a tenant
- **Per-session budget enforcement** (declared in [[exercise-04-cost-aware-concurrency-and-admission-control]]) so a session has a hard cap on tokens, tool calls, and wall-clock time.
- **Kill-switch for individual tool routes** so a tool that is being hammered in a loop can be taken out of rotation for one tenant.
- **Audit log** including the ability to surface the last N tool calls, LLM inputs/outputs, and policy-plane decisions for a given session.
- **Trace propagation** from runtime → model gateway → tool gateway → safety plane, so the response can walk the loop end-to-end (OpenTelemetry semantic conventions for Gen AI; see [[exercise-01-otel-genai-attribute-mapping-for-an-agent]]).
- **Tenant contact matrix** — who to notify, and under what SLA.

A quarterly readiness check runs a dry invocation of each of the containment actions below in a canary tenant to confirm they still work.

### 2.4 Phase 2 — Detection and analysis

#### 2.4.1 Primary signals

The signals that fire this playbook are defined in [[exercise-01-sli-and-slo-catalog-for-agent-workloads]]. The relevant indicators:

| Signal | Source | Threshold (illustrative) |
|---|---|---|
| E-02 Runaway-session rate | Session telemetry | > 0.1 per 1k sessions (24h rolling) |
| E-01 Per-session token budget adherence | Session telemetry | < 99% (7-day rolling) |
| Per-session token spend | Session telemetry | Session ≥ 3× declared token budget |
| Tool-call rate per session | Tool-gateway telemetry | Same tool ≥ 25 calls in 60 s within one session |
| Model-call rate per session | Model-gateway telemetry | ≥ configured ceiling for the session's class |
| Safety-plane signal | Safety plane | Prompt-injection detector triggered for session with high tool-call rate — strong signal for R-E |

The on-call receives a page that names the session, tenant, sub-class hint, and the triggering indicator. If multiple signals fire in the same session, the page carries them all.

#### 2.4.2 Decision tree — identify sub-class in ≤ 3 minutes

```
                    ┌──────────────────────────┐
                    │  Page received.          │
                    │  Open session trace.     │
                    └────────────┬─────────────┘
                                 │
         ┌───────────────────────┴─────────────────────────┐
         │                                                 │
   Safety-plane injection                             No injection
   signal present?                                    signal.
         │                                                 │
       YES                                              NO │
         │                                                 │
     Sub-class R-E                             ┌───────────┴──────────┐
     Engage SEV-1 path                         │ Subagents in trace?  │
                                               └─────┬───────┬────────┘
                                                     │       │
                                                   YES      NO
                                                     │       │
                                           Sub-class R-B    Same tool ≥ N times?
                                                               │
                                                        ┌──────┴──────┐
                                                        │             │
                                                       YES           NO
                                                        │             │
                                                 Sub-class R-A   Token growth vs. progress?
                                                                      │
                                                               ┌──────┴──────┐
                                                               │             │
                                                      Growth w/o progress   Retry pattern on errors?
                                                       → Sub-class R-C       → Sub-class R-D
```

The tree is deliberately shallow: on-call must reach a sub-class in minutes, not hours. The subsequent containment action depends on the sub-class.

#### 2.4.3 Minimum analysis before containment

Before containment, on-call captures:

1. The session's `run_id`, tenant, declared budget, and current spend.
2. A snapshot of the last N tool calls (default N = 20).
3. The trace ID (OTel `trace_id`) and the correlation ID that the audit log will use.
4. The sub-class per the decision tree.
5. Whether more than one session is in this state for the tenant (SEV upgrade input).

Analysis is *bounded by time*. If analysis cannot complete in 3 minutes, on-call proceeds to containment with the information collected and resumes analysis in parallel.

### 2.5 Phase 3 — Containment, eradication, and recovery

The playbook maps each sub-class to a **first-action** (idempotent, reversible, blast-minimizing), a **secondary action** (broader if the first does not stabilize), and an **escalation action** (if secondary does not stabilize).

#### 2.5.1 Immediate — stop the bleeding on the session

Independent of sub-class, on-call takes the following within 5 minutes of page:

1. **Open the runbook** at this document in the incident channel. Assign an incident commander (IC) separate from the person executing actions.
2. **Force-cancel the offending session(s)** by `run_id`. This stops further spend on the session immediately.
3. **Capture evidence before cancellation if possible.** The force-cancel action must snapshot the session's last N tool calls and LLM inputs/outputs (exfiltrate to a secured audit bucket), because post-mortem evidence is otherwise lost with the session.
4. **Confirm spend attribution** stopped accruing to the tenant for this session (feeds [[exercise-02-error-budget-policy-for-platform-tenants]] E-04 and cost-attribution reconciliation).

The commands below are the control-plane CLI invocations the runtime exposes to on-call. They are the same commands exercised monthly by chaos drill D-33.

```bash
# 2.5.1 — Stop the bleeding
agentctl incident open --sev SEV-3 --cause runaway-loop --assign-ic <you>
agentctl session snapshot --run-id $RUN_ID --to s3://platform-incident-evidence/$INCIDENT_ID/
agentctl session cancel  --run-id $RUN_ID --reason "runaway-loop; incident $INCIDENT_ID"
agentctl session verify-stopped --run-id $RUN_ID
```

`agentctl session verify-stopped` is required — a cancel that silently failed because the session was in a retry at the model gateway is a known failure mode exercised by drill D-33's negative test.

#### 2.5.2 Sub-class-specific containment

##### R-A — Tool-call loop

- **First action.** Trip the circuit breaker for the offending tool for the affected tenant. This stops the loop without affecting other tenants ([[exercise-03-circuit-breaker-and-bulkhead-design]]).
  ```bash
  agentctl tool breaker trip --tenant $TENANT --tool $TOOL --duration 15m \
      --reason "runaway R-A; incident $INCIDENT_ID"
  ```
- **Secondary.** If other sessions for the same tenant on the same tool also loop, tighten the per-session tool-call budget for the tenant.
  ```bash
  agentctl admission set --tenant $TENANT --tool-call-budget-per-session 20 \
      --reason "runaway R-A; incident $INCIDENT_ID"
  ```
- **Escalation.** If other tenants are affected (shared tool), tenant-scope the breaker to all tenants using that tool, and notify tool owner.

##### R-B — Self-invocation / subagent loop

- **First action.** Tighten the `max_subagent_depth` and `max_subagent_fanout` for the tenant via the admission-control surface.
  ```bash
  agentctl admission set --tenant $TENANT --max-subagent-depth 2 --max-subagent-fanout 3 \
      --reason "runaway R-B; incident $INCIDENT_ID"
  ```
- **Secondary.** Freeze new submissions from the tenant until the tenant confirms the subagent orchestration bug is diagnosed.
- **Escalation.** Tenant-wide freeze; coordinate with tenant SRE to disable the agent configuration.

##### R-C — Token-amplification loop

- **First action.** Reduce the tenant's per-session token budget.
  ```bash
  agentctl admission set --tenant $TENANT --per-session-token-budget 20000 \
      --reason "runaway R-C; incident $INCIDENT_ID"
  ```
- **Secondary.** Reduce context-window ceiling; force-truncate conversation memory in the next retry.
- **Escalation.** Tenant-wide pause of agent configurations that use the affected memory strategy.

##### R-D — Retry-amplification loop

- **First action.** Enable a platform-side retry cap for the tenant.
  ```bash
  agentctl admission set --tenant $TENANT --max-retries-per-step 2 \
      --reason "runaway R-D; incident $INCIDENT_ID"
  ```
- **Secondary.** Investigate whether the retry loop was triggered by a specific upstream error class; if so, the model-gateway or tool-gateway owner adds a specific no-retry classifier for that error.
- **Escalation.** Tenant-wide freeze pending retry-policy fix.

##### R-E — Induced loop (adversarial)

- **First action.** All of 2.5.1 (session cancelled, evidence snapshotted) **and** engage safety on-call. Snapshot the retrieved content and tool outputs that preceded the detection signal, not just the session's own calls — the injection payload is in the inputs.
- **Secondary.** Scope the detection: did the same payload come from a specific retrieval source, tool, or document? If so, tenant-scope the source or tool.
  ```bash
  agentctl tool breaker trip --tenant $TENANT --tool $SUSPECT_TOOL --duration 24h \
      --reason "R-E suspected injection source; incident $INCIDENT_ID"
  ```
- **Escalation.** Suspected data exfiltration or compromise of another tenant: SEV-1, cross-functional incident with security team, follow organizational breach-notification SLAs (not covered in this playbook because they are organization-specific; a pointer to the organization's security IR playbook is required).

#### 2.5.3 Recovery

A runaway incident is "recovered" when:

- No session for the affected tenant is in a runaway state for 15 consecutive minutes.
- Cost-attribution for the affected sessions is reconciled (the tenant is not billed for spend past their declared budget on the affected sessions — this is a platform choice; some tenants may prefer the opposite).
- Shared resources (model-gateway quota, tool concurrency) are back under SLO for all tenants.
- The containment actions that are *temporary* (breaker trips, admission-control tightening) have an explicit expiry or an owner to review them.

A containment action without an expiry rots. Each `agentctl admission set` above includes `--duration` in production usage (omitted from the illustration for brevity); without a duration, the action is logged as an open item the incident commander must assign for review within 24 hours.

### 2.6 Phase 4 — Post-incident activity

A runaway-loop incident produces four post-incident artifacts:

1. **Postmortem** following the SRE blameless postmortem pattern — root cause, trigger, timeline, action items with owners and dates. The postmortem explicitly names the sub-class (R-A to R-E), which feeds program-level trend analysis.
2. **Cost reconciliation** — spend during the incident is reviewed; a spend credit may be issued to the tenant per the error-budget policy's reconciliation rule.
3. **Error-budget update** — the burn is classified (`tenant`, `platform`, `neighbor`) per [[exercise-02-error-budget-policy-for-platform-tenants]] and charged to the right bucket.
4. **Drill update** — if the incident revealed a scenario not covered by the chaos-drill matrix, a new drill is proposed and added to [[exercise-03-chaos-drill-matrix-and-scorecard]]. If an existing drill failed to anticipate it, the drill's hypothesis is refined.

A separate, mandatory follow-up for R-E incidents: **intel share** to the organization's AI-security working group, including payload class (prompt-injection pattern, exfiltration target), affected tool / retrieval source, and remediation. Across the industry this contributes to shared telemetry about injection patterns; internally it ensures the organization's safety plane and eval harness learn from the event.

### 2.7 Communications

The playbook includes explicit comms templates so on-call does not improvise them during an active incident.

#### Internal — incident channel first update (within 10 minutes of page)

> [SEV-X] Runaway agent loop suspected (sub-class R-?)
> Tenant: `<tenant>`
> Run ID(s): `<run_ids>`
> Current signal: `<signal and value>`
> Containment action in progress: `<action>`
> IC: `<name>` · Executor: `<name>` · Safety on-call: `<name if SEV-1 or R-E>`
> Next update by: `<time, +15 min>`

#### External — tenant notification (within SLA; see tenant contact matrix)

> We detected an abnormal consumption pattern on your agent `<agent_id>` at `<timestamp>`. We applied admission-control safeguards at `<timestamp>` to prevent further unintended cost. Affected sessions: `<count>`. No data loss or unauthorized access detected at this time. A detailed postmortem will be shared within `<SLA window>`.

The template avoids speculation about cause until Phase 4; the tenant notification leads with "what we did" (containment action), not "why" (which is often unclear during the incident).

### 2.8 Readiness checklist (used quarterly)

On-call rotations run through this checklist on rotation handover.

- [ ] `agentctl session snapshot | cancel | verify-stopped` run against a canary session and completes under 30 s.
- [ ] `agentctl tool breaker trip` trips a canary tool for a canary tenant and restores on expiry.
- [ ] `agentctl admission set` accepts each flag used in §2.5.2.
- [ ] Audit log surfaces the last 20 tool calls for a sample session in under 10 s.
- [ ] Each sub-class (R-A through R-E) has at least one chaos-drill scorecard from the last 90 days (D-33, D-34, D-35, plus a safety-plane injection drill for R-E).
- [ ] Tenant contact matrix is current (verified against onboarding records).

### 2.9 Standards cross-walk

| Standard | Function / clause | Playbook phase |
|---|---|---|
| NIST SP 800-61r2 | Preparation; Detection and Analysis; Containment, Eradication, and Recovery; Post-Incident Activity | §2.3–§2.6 |
| NIST AI RMF | GOVERN 1.4 (incident response plans) | §2.3, §2.6 |
| NIST AI RMF | MANAGE 2.2 (ongoing monitoring) | §2.4 |
| NIST AI RMF | MANAGE 3.1 (plan and resources for response and recovery) | §2.3, §2.5 |
| NIST AI RMF | MEASURE 2.6 (robustness and reliability) | §2.4.1 signals |
| NIST AI RMF | MEASURE 2.7 (safety) | §2.5.2 R-E |
| OWASP Top 10 for LLM Applications | LLM01 Prompt Injection | R-E detection and response |
| OWASP Top 10 for LLM Applications | LLM06 Sensitive Information Disclosure | R-E evidence capture and intel share |
| OWASP Top 10 for LLM Applications | LLM10 Unbounded Consumption | Entire playbook — this is the enforcement path |
| OWASP ML Top 10 | ML05 Model Theft (via consumption abuse) | R-E escalation path |
| MITRE ATLAS | AML.TA0012 Impact | R-A through R-D |
| MITRE ATLAS | AML.TA0007 Defense Evasion | R-E |
| MITRE ATLAS | AML.TA0011 Exfiltration | R-E data-leakage sub-case |
| MITRE ATLAS | AML.T0034 Cost Harvesting | All runaway sub-classes |
| MITRE ATLAS | AML.T0057 LLM Data Leakage | R-E evidence preservation |

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Playbook structure | NIST 800-61r2 four phases | Ad-hoc section order | 800-61r2 is the normative structure for IR playbooks; reusing it is cheap and audit-friendly. |
| Taxonomy at the top | R-A through R-E | Treat "runaway" as single class | Containment action differs per sub-class; miscontaining R-E as R-A can let adversarial access continue. |
| Severity ladder | 4 levels | "P1/P2" without definition | Named triggers prevent severity drift; prevents underclassification of R-E. |
| Separate IC and executor | Two roles | IC also executes | Executing while running the incident is how commands get fat-fingered; the IC's job is to say "stop," not to type. |
| First action = cancel + snapshot | Both | Cancel only | A cancel without snapshot loses the postmortem evidence; a snapshot without cancel keeps bleeding. |
| Time-boxed analysis | 3-minute cap | Analyse until clear | Unbounded analysis during an active incident is how cost explodes; proceed with partial info and resume analysis in parallel. |
| Admission control as primary containment surface | Tighten budgets / breakers / fanout | Full tenant freeze always | Full freeze is a hammer; small blast radius containment preserves neighboring sessions. |
| Containment actions have declared expiry | `--duration` required | Permanent until someone remembers | Un-expired containment rots into permanent degraded tenant SLA. |
| R-E = separate response path | Security on-call engaged | Treat as another runaway | R-E has data-exfil implications; a reliability-only response misses the actual incident. |
| Cost reconciliation as a required artifact | Yes, policy-driven | Case-by-case | Case-by-case produces inconsistent reconciliation and billing disputes. |
| Drill-update post-incident | Required | Optional | Without a drill update, the same incident reappears in six months. |
| Comms templates | In the playbook | Improvised | During a SEV-2 at 03:00, no one writes a good first comms line from scratch. |

---

## 4. Validation steps

A playbook passes review when:

1. **Every sub-class (R-A through R-E) has a containment path** with first action, secondary action, and escalation. R-E has a distinct path engaging safety.
2. **Every containment command maps to a real control-plane surface** that the chaos-drill program exercises.
3. **Readiness checklist exists** and is dated as run within the last quarter.
4. **Evidence snapshot is captured before cancellation** — the order of operations is not reversed.
5. **Time-boxed analysis** is specified (≤ 3 minutes) with a rule to proceed with partial information.
6. **Severity ladder has named triggers** and an explicit rule that downgrades require commander sign-off.
7. **Containment actions have expiry** or an assigned 24-hour review owner.
8. **Comms templates are present** for the internal first update and the tenant notification.
9. **Cross-walk to NIST 800-61r2 phases** is explicit, and cross-walk to AI standards (NIST RMF, OWASP, ATLAS) covers both reliability sub-classes and the adversarial sub-class.
10. **Post-incident artifacts are enumerated** — postmortem, cost reconciliation, error-budget update, drill update.
11. **The playbook links its dependencies** — [[exercise-01-sli-and-slo-catalog-for-agent-workloads]] (detection signals), [[exercise-02-error-budget-policy-for-platform-tenants]] (burn classification), [[exercise-03-chaos-drill-matrix-and-scorecard]] (rehearsal), [[exercise-04-cost-aware-concurrency-and-admission-control]] (budget enforcement), [[exercise-03-circuit-breaker-and-bulkhead-design]] (breaker surface).
12. **Dry run.** A table-top exercise executed by a non-author on-call can reach "sub-class identified and first action executed" inside 10 minutes using only the playbook.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Sub-class taxonomy | Single class | 2–3 sub-classes | R-A through R-E with distinct containment |
| Severity ladder | None | Numbered | Named triggers per level + downgrade rule |
| Phase structure | Free-form | Some NIST alignment | NIST 800-61r2 four phases explicit |
| Role separation | IC and executor merged | Mentioned | Two roles with explicit handoffs and comms update owner |
| Detection signals | Not tied to SLIs | Referenced loosely | Cross-walked to the SLI catalogue with threshold values |
| Decision tree | Absent | Prose | Shallow (≤ 3 min) tree reaching a sub-class |
| Containment commands | Prose only | CLI mentioned | Named control-plane commands with flags; exercised in chaos drills |
| Evidence preservation | Not mentioned | Snapshot during review | Snapshot before cancel, into a secured audit location |
| Expiry on containment | Open-ended | Mentioned | `--duration` or 24-hour review owner required |
| R-E handling | Treated as runaway | Safety mentioned | Distinct escalation path with security on-call + breach-notification pointer |
| Comms templates | Absent | Single template | Internal first update + tenant notification + cadence |
| Cross-walk | None | One standard | NIST 800-61r2 + NIST AI RMF + OWASP LLM/ML + MITRE ATLAS |
| Post-incident artifacts | Postmortem only | Postmortem + reconciliation | Postmortem + reconciliation + budget update + drill update |
| Dependencies linked | None | Some | All five dependency exercises linked explicitly |
| Dry-run evidence | Absent | Author table-top | Non-author table-top reaches first action in ≤ 10 min |

Pass = 20/30 with no zero on taxonomy, phase structure, containment commands, R-E handling, or cross-walk.

---

## 6. Common mistakes

- **Treating "runaway loop" as one failure.** R-A through R-D are reliability incidents; R-E is a potential security incident with data-exfiltration risk. Reusing R-A's containment for R-E can let an adversary continue to extract.
- **Cancel before snapshot.** The session's last N tool calls, inputs, and outputs are the only evidence; losing them makes the postmortem guesswork. The order is snapshot → cancel → verify-stopped, not cancel → hope.
- **No `verify-stopped`.** A cancel that silently failed because the session is in a model-gateway retry is a known mode drill D-33 exercises. If the playbook does not verify, it is relying on luck.
- **Unbounded analysis.** On-call will keep digging until they understand the cause; while they dig, cost accrues. The playbook must force a decision at 3 minutes.
- **Permanent containment.** A breaker trip or admission tightening with no expiry quietly becomes the tenant's new SLA. Containment is temporary; a deliberate decision is required to make it permanent.
- **No separation between IC and executor.** Typing commands while running a comms channel and watching dashboards is how commands get fat-fingered and comms miss windows.
- **Cost reconciliation handled "case by case."** Case-by-case reconciliation produces disputes and inconsistent treatment. A policy (even a simple one — "platform credits spend past declared budget on cancelled runaway sessions") is required.
- **No drill rehearsal.** A playbook whose commands have not been run against a canary this quarter is a playbook whose commands may have drifted. The readiness checklist is not optional.
- **No intel share after R-E.** If an injection payload worked, the organization needs to know so other tenants' guardrails can be updated. The post-incident intel share is part of the response, not a nice-to-have.
- **Communicating cause during the incident.** First comms is about what you *did*. Cause belongs in the postmortem; speculating about it in the tenant notification creates PR exposure and is often wrong.
- **Playbook not rehearsed by non-authors.** The author of the playbook can execute it from memory; the 03:00 on-call cannot. Dry runs by non-authors are the only honest test.
- **Threshold values treated as universal.** The numeric examples here (N tool calls, 3× budget, 15 minutes) are illustrative. A platform that ships them unchanged will either miss incidents or page constantly; they must be tuned against the platform's observed steady state.

---

## 7. References

Normative standards and frameworks:

- NIST SP 800-61r2 — Computer Security Incident Handling Guide — https://csrc.nist.gov/pubs/sp/800/61/r2/final
- NIST AI Risk Management Framework (AI 100-1), GOVERN 1.4 (incident response plans), MANAGE 2.2 / 3.1, MEASURE 2.6 / 2.7 — https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI 600-1 — Generative AI Profile of the AI RMF — https://doi.org/10.6028/NIST.AI.600-1
- OWASP Top 10 for Large Language Model Applications (LLM01, LLM06, LLM10 in particular) — https://owasp.org/www-project-top-10-for-large-language-model-applications/
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS (AML.TA0012 Impact, AML.TA0007 Defense Evasion, AML.TA0011 Exfiltration, AML.T0034 Cost Harvesting, AML.T0057 LLM Data Leakage) — https://atlas.mitre.org/

SRE and incident-response practice:

- "Site Reliability Engineering," Chapter 14 (Managing Incidents) and Chapter 15 (Postmortem Culture) — https://sre.google/sre-book/managing-incidents/ and https://sre.google/sre-book/postmortem-culture/
- "The Site Reliability Workbook," Chapter 9 (Incident Response) — https://sre.google/workbook/incident-response/

Observability context:

- OpenTelemetry Semantic Conventions for Generative AI — https://opentelemetry.io/docs/specs/semconv/gen-ai/
