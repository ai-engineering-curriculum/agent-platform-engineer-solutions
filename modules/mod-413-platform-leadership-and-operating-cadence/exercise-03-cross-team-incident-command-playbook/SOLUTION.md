# Exercise 03 — Cross-Team Incident Command Playbook (Solution)

> Module: `mod-413-platform-leadership-and-operating-cadence`
> Type: design exercise (worked playbook + roles + comms contract + rubric)

---

## 1. Solution overview

A single-team incident has a clear incident commander, a clear scope, and one
customer audience to update. A **cross-team platform incident** — the kind the
agent platform generates almost by definition — has none of those by default:
the symptom appears in multiple stream teams' products, the proximate cause is
in one plane (runtime, model gateway, safety plane, policy), and the latent
cause is often in a platform–tenant *contract* rather than any single piece of
code. Without a playbook that names roles, decision rights, and comms
contracts *before* the page, response time is dominated by negotiation rather
than by debugging.

This exercise asks the learner to produce a playbook for cross-team incident
command. The deliverable has four parts: (a) a role map that scales from a
single-plane incident to a multi-plane, multi-tenant one; (b) a declared
severity ladder tied to platform and tenant impact; (c) a minute-by-minute
response arc with named decision points and comms SLAs; (d) a post-incident
contract that produces artifacts the roadmap
([[exercise-01-platform-roadmap-authored-against-stream-teams]]) can absorb.

The playbook is structured on **NIST SP 800-61r2**'s incident-handling
lifecycle (Preparation; Detection and Analysis; Containment, Eradication,
and Recovery; Post-Incident Activity) and extended with roles borrowed from
mature IC systems (incident commander, operations lead, communications
lead, scribe) as used in the Google *SRE Workbook*'s incident management
chapter. Agent-platform-specific extensions are drawn from
[[exercise-04-incident-playbook-for-runaway-agent-loop]] and from
**NIST AI RMF** MANAGE 2.2 (ongoing monitoring) and MANAGE 2.3 (incident
response integration).

This playbook does *not* re-define SLIs (that is
[[exercise-01-sli-and-slo-catalog-for-agent-workloads]]) nor the error-budget
policy that classifies burn (that is
[[exercise-02-error-budget-policy-for-platform-tenants]]). It consumes those
and adds cross-team orchestration on top.

---

## 2. Worked implementation

### 2.1 Roles — named, not implied

Role separation is the single highest-leverage discipline in cross-team
incident response. Every role has a named primary and a named backup;
roles do not overlap in one person except at the smallest severity.

| Role | What they do | What they do not do | Backup present from |
|---|---|---|---|
| **Incident Commander (IC)** | Owns the response. Delegates. Makes containment decisions. Declares severity. Calls the resolution. | Debugs. Runs commands. Drafts comms. | SEV-2 and above |
| **Operations Lead (Ops)** | Owns the technical response. Coordinates engineers. Proposes and executes mitigations. | Writes customer comms. Updates the status page. | SEV-2 and above |
| **Communications Lead (Comms)** | Owns external comms — status page, tenant messages, executive updates. | Decides technical mitigations. Debugs. | SEV-2 and above |
| **Scribe** | Timeline capture. Records every action and decision with a timestamp. | Makes decisions. Debugs. | Always (even SEV-3) |
| **Subject-Matter Expert (SME) — per plane** | Deep knowledge of a plane (runtime, model gateway, tool gateway, safety plane, policy). Reports to Ops. | Makes cross-plane decisions. | On-call rotation per plane |
| **Tenant Liaison** | Coordinates with the affected stream team(s). Translates platform impact into tenant-visible impact. | Drafts customer-facing comms. (That is Comms.) | SEV-2 and above with multi-tenant impact |
| **Legal / Security Liaison** | Called in on suspected adversarial cause or data-exposure incidents. Owns the regulatory clock. | Operates the system. | SEV-1 or any suspected-breach incident |

For SEV-3, one engineer may hold IC + Ops; Scribe is still a separate person
or an automated capture tool. For SEV-2 and above, every bold role is a
distinct human.

### 2.2 Severity ladder — platform-shaped

The severity ladder is the ignition sequence for the playbook. Cross-team
incidents are usually classified at SEV-2 or above; SEV-3 can be a single-team
event that does not warrant cross-team coordination.

| Severity | Trigger |
|---|---|
| **SEV-4** | Single tenant, single plane, bounded by existing SLO protection. Logged; no page. |
| **SEV-3** | Single tenant or single plane, bounded impact. Page the plane's on-call. No IC needed unless escalated. |
| **SEV-2** | Multiple tenants impacted, OR multiple planes implicated, OR platform-wide SLO at risk. IC, Ops, Comms, Scribe all stood up. |
| **SEV-1** | Platform-wide outage, OR confirmed data exposure, OR suspected adversarial cause (prompt-injection-induced loop, tool-permission bypass). IC, Ops, Comms, Scribe + Tenant Liaison + Legal / Security Liaison. |

Severity is set at detection by the first responder and confirmed within five
minutes by the IC. The playbook assumes severity can only be upgraded by the
first responder; downgrades require IC sign-off and are logged by the Scribe.

Agent-platform specifics:

- **Suspected adversarial cause** (prompt injection, tool-permission
  bypass, safety-plane evasion) upgrades to SEV-1 regardless of blast
  radius, because the containment surface may be larger than observed
  impact.
- **Cross-plane implication** (symptom in one plane, cause suspected in
  another) upgrades to SEV-2 regardless of tenant count, because
  resolution requires more than one on-call rotation.
- **Shared-resource starvation** (one tenant's incident starves others
  via model-gateway quota, sandbox capacity, rate-limited third-party
  tools) upgrades to SEV-2 — see [[exercise-04-incident-playbook-for-runaway-agent-loop]].

### 2.3 Response arc — the first 90 minutes

Times are illustrative. A real platform tunes them against its SLA
([[exercise-01-safety-plane-architecture-and-sla]], §2.4;
[[exercise-01-sli-and-slo-catalog-for-agent-workloads]]).

#### T+0 to T+5 — Ignite

- First responder opens the incident channel (`#inc-<yyyymmdd>-<short>`) and
  the incident doc from the template (§2.5).
- First responder declares initial severity and pages the IC rotation.
- IC confirms or adjusts severity within 5 minutes.
- Scribe starts the timeline.

#### T+5 to T+15 — Stand up the team

- IC assigns Ops, Comms, Scribe (if not already filled by rotation), and —
  for SEV-2+ — Tenant Liaison.
- SMEs from implicated planes join. If the plane is unknown, the IC calls
  the two most likely on-calls (runtime + model gateway is the usual first
  guess for agent incidents) and lets the symptom narrow the search.
- Comms posts the first status-page entry — "Investigating" + scope — at
  T+15 at the latest.
- Comms notifies the affected tenants via the declared tenant contact
  matrix.

#### T+15 to T+45 — Diagnose and contain

- Ops proposes containment hypotheses with blast-radius estimates.
- IC chooses containment path, authorises Ops to execute.
- Containment actions that touch the platform–tenant contract (freeze a
  tenant's traffic, kill-switch a tool, swap a model route, roll back a
  rule-set) require IC sign-off, named in the timeline.
- For AI-specific incidents: safety-plane evasion requires Legal / Security
  Liaison ack before containment that would alter the evidence surface.
- Comms posts updated status at T+30 and every 30 minutes thereafter.

#### T+45 to T+90 — Mitigate and monitor

- Ops confirms containment via the SLI dashboard
  ([[exercise-01-sli-and-slo-catalog-for-agent-workloads]]).
- IC decides whether to attempt eradication during the incident or defer to
  the follow-up fix. Platform incidents prefer defer-to-fix because
  in-incident eradication tempts cowboy changes.
- Comms announces mitigation and the resolution ETA.
- Tenant Liaison briefs the affected stream-team leads in a parallel
  channel, with a template that translates platform impact to
  product-level user impact.

#### T+90 to Close

- IC declares resolution when SLIs are within objective for ≥ 15 minutes
  and no tenant is reporting continuing impact.
- Comms closes the status page.
- Scribe freezes the timeline and schedules the retrospective (§2.6).

### 2.4 The incident channel contract

Every active incident runs in a dedicated channel. The channel is the
authoritative artifact during the incident; anything decided outside the
channel is treated as if it did not happen.

Channel discipline:

- **Pin the incident doc.** First message pinned is the link to the
  incident doc.
- **No side DMs.** All decisions and actions go in the channel. Scribe
  flags side-conversation attempts.
- **Threads for debugging; main channel for decisions.** Debugging detail
  in threads keeps the main channel scannable. Decisions, status posts,
  and SEV changes always in the main channel.
- **Status cadence.** Every 15 minutes from T+15 to resolution. If the
  Scribe does not see a status post from Ops in the last 15 minutes, the
  Scribe pings Ops. Silence is a smell.
- **Named asks.** Every ask is addressed to a role, not a person. "Ops,
  please roll back rule-set v2.4" — not "@alice."

### 2.5 The incident doc — one artifact, three audiences

```markdown
# INC-2026-0147 — <short title>

## Status
- Severity: SEV-2
- Phase: Mitigating
- IC: @{ic_handle}  Ops: @{ops_handle}  Comms: @{comms_handle}  Scribe: @{scribe_handle}
- Opened: 2026-12-19T15:03Z
- Updated: 2026-12-19T15:48Z

## One-line summary
Model-gateway requests for tenant-tier-A sessions receiving 503s on model `claude-opus-x`; impact limited to retrieval-augmented sessions in region eu-west.

## Impact (tenant-visible)
- Approx. 12% of tenant-tier-A sessions in eu-west failing at model-call step since 14:49Z.
- Non-regional and non-tier-A sessions unaffected.

## Timeline
| Time | Event |
|---|---|
| 14:49Z | First 503s observed; ops dashboard alert fired. |
| 14:52Z | On-call paged; opened INC-2026-0147. |
| 14:57Z | SEV-2 declared by first responder. |
| 15:03Z | IC confirmed SEV-2; Ops, Comms, Scribe, Tenant Liaison stood up. |
| 15:14Z | Hypothesis: upstream provider rate-limit miscounted after fail-over; Ops proposes route-swap. |
| 15:21Z | IC authorises route-swap via model-gateway admin API. |
| 15:28Z | Route-swap applied; 503 rate falling. |
| 15:41Z | SLI back within objective for 13 minutes. |
| 15:48Z | Mitigation confirmed; monitoring to T+30 for resolution. |

## Containment actions taken
1. Route-swap `claude-opus-x` to secondary provider (`alt-pool-B`) at 15:28Z.
2. Pinned route-swap to `region=eu-west` only, to avoid unnecessary blast radius.

## Open hypotheses / outstanding questions
- Why did fail-over rate-limit miscount occur? Hypothesis: shared quota pool collapsed to single pod briefly. Confirm via model-gateway span trace (OTel GenAI conventions).
- Is any tenant retry storm compounding the symptom? Tenant Liaison checking.

## Comms log
- 15:15Z — Status page: "Investigating — model-gateway degradation, eu-west."
- 15:30Z — Status page: "Identified — route-swap in progress."
- 15:45Z — Status page: "Monitoring — SLIs recovering."

## Next review
- Post-incident retro scheduled for 2026-12-22 15:00Z.
```

The doc has three audiences — responders during the incident, tenants after
the incident, and the retro team. Each section is written once and consumed
thrice; that is the economy.

### 2.6 Post-incident — the retrospective contract

The retro is where cross-team incidents either produce institutional learning
or produce theatre. The contract below is the minimum.

- **Scheduled within 24 hours**, held within 5 business days, blameless
  framing stated explicitly at the top of every session.
- **Mandatory attendees**: IC, Ops, Comms, Scribe, SMEs, Tenant Liaison (if
  one was active). Optional but encouraged: a peer platform-team
  representative who was not involved (fresh perspective).
- **Required artifacts**:
  - **Timeline** (copied from the incident doc, cleaned up).
  - **Contributing factors** (plural — the point is not a single root
    cause; the point is the web of conditions). The retro template groups
    factors into four buckets: contract, configuration, code, operator.
  - **Follow-up actions**, each with an owner, a severity (P0–P3), and a
    due date. P0 and P1 actions are tracked on the platform roadmap
    ([[exercise-01-platform-roadmap-authored-against-stream-teams]])
    under the S-4 channel.
  - **What went right.** Mandatory — not a politeness. Cataloguing what
    worked is how the playbook stays tuned.
- **Public summary** published within 10 business days for internal
  consumption (sanitised for external if any tenant impact).
- **Follow-ups are not optional.** The oldest open P0 follow-up is a
  weekly agenda item on platform leadership standup until closed.

### 2.7 Comms — three audiences, three templates

| Audience | Channel | SLA | Template owner |
|---|---|---|---|
| Public status page | Status page + customer docs | First post ≤ T+15; updates every 30 min | Comms |
| Affected tenants (stream-team leads) | Direct message + email | First notify ≤ T+15; synchronous channel open on SEV-1 | Tenant Liaison |
| Internal executives | Pre-declared exec channel | T+30 brief; updates on phase change only | IC (brief) + Comms (publish) |

Status-page posts follow a consistent template: `Investigating →
Identified → Monitoring → Resolved`, each with a one-line summary and a
timestamp. No speculation on cause until the retro.

### 2.8 Agent-platform-specific wrinkles

Three platform-specific wrinkles distinguish this playbook from a generic SRE
IC playbook:

1. **Shared-resource starvation** is a common second-order incident. A
   runaway loop ([[exercise-04-incident-playbook-for-runaway-agent-loop]])
   in one tenant exhausts a model-gateway quota, starving neighbouring
   tenants. The IC's first instinct must include asking "whose budget is
   draining and is anyone else affected?" — otherwise Comms will
   understate scope.
2. **Suspected adversarial cause** auto-escalates to SEV-1 and brings in
   Legal / Security Liaison before containment. Reverting a prompt-injection
   evasion can erase the evidence needed to prove or disprove exploitation;
   evidence-preserving containment is a non-trivial skill
   (NIST AI RMF MANAGE 2.3; MITRE ATLAS techniques enumerated).
3. **Cross-plane telemetry correlation** is the single highest-leverage
   diagnostic skill. Trace propagation (OpenTelemetry Semantic Conventions
   for GenAI) is what lets Ops walk a session end-to-end during the
   incident; without it, the incident fractures into per-plane finger
   pointing. The playbook assumes trace-propagation preparedness is in
   place (preparation phase, per NIST 800-61r2).

### 2.9 Non-goals — what the playbook deliberately is not

- **Not a runbook.** Runbooks are per-plane and per-failure-mode (e.g.,
  [[exercise-04-incident-playbook-for-runaway-agent-loop]]). The IC
  playbook is the orchestration layer above them.
- **Not an alert routing config.** Paging rules are declared in the SLO
  catalogue and the alerting system; the playbook consumes them.
- **Not a tenant-communication script.** Templates are declared here;
  specific wording is produced during the incident by Comms.
- **Not a blameful tool.** Severity is operational, not performative. The
  retro is blameless by charter.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Named roles | IC / Ops / Comms / Scribe / Tenant Liaison / Legal | Single "incident lead" | Role overlap at SEV-2+ is the single most reliable predictor of poor response; separation is cheap. |
| Scribe at every severity | Always separate (human or automated capture) | Scribe optional below SEV-2 | Un-captured decisions become contested facts in the retro. |
| Severity set by first responder | Upgrade-only until IC confirms | IC alone decides at page time | Under-triage at page time delays team stand-up. Upgrade-on-detection is biased toward response. |
| Adversarial cause → SEV-1 | Hard rule | Evaluate at IC's judgment | Blast-radius assessment is slower than paging the right crew; containment on adversarial incidents is a different skill. |
| Cross-plane implication → SEV-2 | Hard rule | SEV-3 if single plane symptomatic | Agent-platform symptoms often appear in one plane while cause lives in another; defaulting to SEV-2 prevents premature scope narrowing. |
| Status page at T+15 | Hard SLA | "When we know what's going on" | Tenants discovering the incident on their own costs more trust than a vague-but-timely status post. |
| Side-DM ban | All decisions in channel | Trusted DMs allowed | Side DMs are the single most common cause of Scribe-missed decisions. |
| Named-role asks | Role, not person | Person-first messaging | Keeps responsibility legible; preserves role separation across rotations. |
| Defer-to-fix bias | In-incident eradication only when necessary | Fix during incident | Cowboy fixes under pressure are a leading cause of repeat incidents. |
| Retro within 5 business days | Fast cadence | "Within two weeks" | Memory decays; cheap cognition is in the first week. |
| Follow-ups land on roadmap | P0/P1 enter roadmap S-4 channel | Follow-ups tracked in retro-only system | Retros without a pipeline into the roadmap produce the "second-time incident" pattern. |
| Four factor buckets (contract / configuration / code / operator) | Explicit taxonomy | Freeform "root cause" | Multi-cause framing is less politically fraught and more accurate for platform incidents. |
| Mandatory "what went right" | Required section | "If we have time" | Praise fades; the retro is the only disciplined moment to catalogue what the playbook did well. |
| Evidence-preservation on adversarial | Contain without erasing evidence | Fastest containment regardless | Reverting the evasion erases the forensic trail needed to confirm or deny exploitation. |
| Shared-resource-starvation first check | IC asks "who else is affected?" within first 10 min | Narrow scope assumption | Shared-resource exhaustion is the dominant second-order incident; the first-check discipline catches it before Comms understates scope. |

---

## 4. Validation steps

A cross-team incident command playbook passes review when:

1. **Roles are named, not implied.** IC, Ops, Comms, Scribe, Tenant
   Liaison, Legal / Security Liaison each have defined scope and a
   backup.
2. **Severity ladder is explicit** and includes AI-specific upgrade
   rules (adversarial cause, cross-plane implication,
   shared-resource starvation).
3. **The response arc has named decision points with time SLAs** (status
   page at T+15, severity confirm at T+5, status updates every 30 min).
4. **The incident channel contract is declared** — side-DM ban, pinned
   doc, 15-minute silence smell, role-addressed asks.
5. **An incident doc template is provided** with status, impact,
   timeline, containment, comms log, next review.
6. **A retro contract is declared** — scheduled within 24 hours, held
   within 5 business days, blameless framing, required artifacts,
   follow-up pipeline into the roadmap.
7. **Comms templates for three audiences are declared** — status page,
   tenants, executives — with SLAs.
8. **Agent-platform wrinkles are addressed** — shared-resource
   starvation, adversarial auto-escalation, cross-plane trace
   correlation.
9. **Non-goals are declared** — not a runbook, not alert routing, not
   a tenant script, not blameful.
10. **Cross-exercise linkage is explicit** to the SLI catalogue, the
    error-budget policy, and the per-failure runbooks.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Role separation | Single lead | IC + Ops only | IC / Ops / Comms / Scribe + Tenant Liaison + Legal, with backups |
| Severity ladder | Single tier | SEV-1 / SEV-2 only | Four tiers + agent-platform upgrade rules |
| Response arc | Prose only | Named phases | Phases with time SLAs and named decision points |
| Channel contract | None | Mentioned | Side-DM ban + pinned doc + silence smell + role-addressed asks |
| Incident doc template | None | Partial | Full template incl. timeline, impact, containment, comms log, next review |
| Retro contract | None | "We retro" | Cadence + blameless framing + required artifacts + follow-up pipeline |
| Comms templates | None | Public only | Three audiences with SLAs |
| AI-platform wrinkles | None | Mentioned | Shared-resource starvation + adversarial auto-escalation + cross-plane trace |
| NIST SP 800-61r2 lifecycle mapping | None | Partial | Preparation / Detection / Containment / Post-incident mapped |
| Non-goals declared | None | Mentioned | Explicit: not runbook, not alert routing, not script, not blameful |

Pass = 14/20 with no zero on Role separation, Retro contract, or
AI-platform wrinkles.

---

## 6. Common mistakes

- **One person holding IC, Ops, and Comms.** Works at SEV-3; fails at
  SEV-2. Response quality is dominated by role overlap more than by
  technical skill.
- **No Scribe.** The retro's timeline is contested without one. An
  automated capture is acceptable only if its output is checked by a
  human during the incident.
- **Side-DM debugging.** Every decision not in the channel is a
  retrospective dispute. The channel is the record.
- **Under-triaging adversarial causes.** Prompt injection,
  tool-permission bypass, and safety-plane evasion deserve SEV-1
  regardless of observed blast radius because evidence preservation
  and legal clock start matter.
- **Containment that erases evidence.** Reverting the evasion without
  snapshotting the state destroys the forensic trail. Legal / Security
  Liaison exists for this reason.
- **Comms silence.** Tenants learning about the incident from their own
  users is the single largest trust-eroder. Public status at T+15 is
  non-negotiable even when the message is "we are investigating."
- **No retro follow-up pipeline.** Follow-ups that live on a retro page
  die on a retro page. P0 and P1 follow-ups must enter the roadmap
  under the S-4 channel.
- **Blameful retro framing.** A single-sentence blameless statement at
  the top of every retro is cheap and load-bearing. Blame conversations
  move to a separate channel.
- **No first-check for shared-resource starvation.** The IC who does
  not ask "who else is affected?" within 10 minutes will understate
  severity and under-brief tenants.
- **Severity set at page time only.** Severity is operational — it can
  and should be upgraded as new facts emerge. Downgrade requires IC
  sign-off and a note in the timeline.
- **No role-addressed asks.** "Can someone roll back the rule-set?"
  produces silence; "Ops, please roll back rule-set v2.4" produces an
  action.
- **No "what went right" section.** Retros that only catalogue failures
  erode morale and lose the chance to tune the playbook toward what
  worked.

---

## 7. References

Normative and incident-management frameworks:

- NIST SP 800-61r2 — *Computer Security Incident Handling Guide* —
  https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final — the
  Preparation / Detection and Analysis / Containment, Eradication, and
  Recovery / Post-Incident Activity lifecycle this playbook follows.
- NIST AI Risk Management Framework (AI 100-1) — MANAGE 2.2 (ongoing
  monitoring) and MANAGE 2.3 (incident response integration) —
  https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI 600-1 — Generative AI Profile —
  https://doi.org/10.6028/NIST.AI.600-1
- OWASP Top 10 for Large Language Model Applications —
  https://owasp.org/www-project-top-10-for-large-language-model-applications/
  — motivates the adversarial-cause auto-escalation.
- MITRE ATLAS — https://atlas.mitre.org/ — the technique catalogue used
  during adversarial-incident containment.

Incident-management practice:

- Google SRE — *Site Reliability Engineering*, Chapter 14 (Managing
  Incidents) — https://sre.google/sre-book/managing-incidents/ — the
  IC / Ops / Comms role separation this playbook extends.
- Google SRE — *The Site Reliability Workbook*, Chapter 9 (Incident
  Response) — https://sre.google/workbook/incident-response/
- Google SRE — *Site Reliability Engineering*, Chapter 15 (Postmortem
  Culture) — https://sre.google/sre-book/postmortem-culture/ — the
  blameless-retro contract.
- OpenTelemetry Semantic Conventions for Generative AI —
  https://opentelemetry.io/docs/specs/semconv/gen-ai/ — the trace
  propagation that makes cross-plane correlation feasible.

Cross-exercise references in this solutions repo:

- [[exercise-01-sli-and-slo-catalog-for-agent-workloads]] — the SLIs
  whose breach declares severity.
- [[exercise-02-error-budget-policy-for-platform-tenants]] — the
  error-budget policy that classifies burn and consequences.
- [[exercise-04-incident-playbook-for-runaway-agent-loop]] — the
  per-failure-mode runbook the IC orchestrates alongside.
- [[exercise-01-safety-plane-architecture-and-sla]] — the safety-plane
  SLA that defines evidence preservation expectations.
- [[exercise-01-platform-roadmap-authored-against-stream-teams]] —
  consumes retro P0 / P1 follow-ups under channel S-4.
