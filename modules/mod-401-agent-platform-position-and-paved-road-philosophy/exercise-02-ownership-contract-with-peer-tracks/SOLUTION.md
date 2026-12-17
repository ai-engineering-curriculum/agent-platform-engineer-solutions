# Exercise 02 — Ownership Contract With Peer Tracks — Solution

## 1. Solution overview

The Agent Platform does not run in isolation. It sits next to peer tracks —
ML Engineering (model training / fine-tuning), Data Engineering (pipelines,
features, retrieval corpora), SRE / Platform-Infra (clusters, networking,
identity), Security / GRC, and the stream-aligned **product** teams that build
specific agents. Many agent-platform incidents trace to an unwritten assumption
about who owns which seam.

The exercise asks the learner to produce an **ownership contract**: a document
the Agent Platform team and each peer track can both sign off on. A strong
answer contains:

1. A **RACI (or DACI) matrix** for the hand-offs that actually matter —
   model lifecycle, data lifecycle, incident response, policy updates,
   evaluation rollout, cost attribution.
2. A short **boundary statement** per peer track: "We own X up to interface Y;
   they own everything downstream."
3. A **working agreement** section: SLAs, escalation, change-notice periods,
   shared on-call rotations where applicable.
4. **Review cadence** — when the contract is re-opened (e.g., quarterly, after
   SEV-2+ incidents, or when a new peer track appears).

## 2. Worked answer

### 2.1 Peer tracks in scope

- **ML Engineering (MLE)** — trains, fine-tunes, and releases models.
- **Data Engineering (DE)** — owns upstream data, retrieval corpora, feature
  stores, and labeling pipelines.
- **SRE / Platform-Infra (SRE)** — owns Kubernetes, service mesh, identity,
  networking, build/release.
- **Security & GRC (SEC)** — owns auth standards, policy framework, audit,
  compliance evidence.
- **Product / Agent-owning teams (PROD)** — stream-aligned teams building
  specific agents.

### 2.2 RACI matrix for high-friction activities

R = Responsible, A = Accountable (single owner), C = Consulted, I = Informed.

| Activity | Agent Platform | MLE | DE | SRE | SEC | PROD |
|---|---|---|---|---|---|---|
| Promote a new base model to the gateway | R | A | I | C | C | I |
| Add a fine-tuned model variant for one product | C | R | I | I | C | A |
| Register a new MCP tool in the gateway | A/R | I | I | I | C | C |
| Grant an agent permission to call a tool | C | I | I | I | C | A/R |
| Add / rotate a retrieval corpus | C | I | A/R | I | C | C |
| Change the sandbox image used by `exec` | A/R | I | I | C | C | I |
| Roll out an OTel semantic-convention change | A/R | C | C | C | I | C |
| Add a safety / guardrail policy pack | A/R | C | I | I | C | C |
| Opt into a safety policy pack for an agent | C | I | I | I | C | A/R |
| Define a new eval suite | C | C | C | I | I | A/R |
| Run the eval suite in CI gate | A/R | I | I | I | I | C |
| On-call for runtime SEV-1 | A/R | I | I | C | I | I |
| On-call for model-provider outage | C | A/R | I | C | I | I |
| On-call for data-pipeline freshness SLO breach | I | I | A/R | C | I | C |
| Cluster / network SEV-1 | I | I | I | A/R | I | I |
| Compliance evidence collection for an audit | R | R | R | R | A | R |
| Cost attribution & chargeback report | A/R | I | I | C | I | I |

Reading the matrix: there is exactly one `A` per row. Where two owners are
tempting (e.g., model promotion), the contract splits it — MLE is accountable
for the model artifact's quality; Agent Platform is responsible for the
operational rollout through the gateway.

### 2.3 Boundary statements

- **Agent Platform ↔ MLE.** MLE delivers a model with a model card, eval
  results, and a weights/container artifact; Agent Platform wraps it behind
  the gateway, meters it, and routes to it. MLE does not operate the
  gateway; Agent Platform does not retrain models.
- **Agent Platform ↔ DE.** DE delivers freshness-SLO-backed datasets through
  named interfaces (table, topic, vector index). Agent Platform does not
  ingest raw sources; DE does not call model APIs on the critical path.
- **Agent Platform ↔ SRE.** SRE delivers managed Kubernetes, mesh, and
  identity. Agent Platform runs its own services on top and owns their
  SLOs; SRE owns the SLO of the substrate. No shared root-cause fuzziness:
  if a pod can't schedule, SRE; if the runtime panics, Agent Platform.
- **Agent Platform ↔ SEC.** SEC publishes the policy framework (OAuth 2.1
  profiles, policy-as-code DSL, audit schema). Agent Platform implements
  the enforcement points. SEC audits; Agent Platform remediates.
- **Agent Platform ↔ PROD.** Agent Platform publishes paved-road SDKs and
  self-service interfaces. PROD teams own prompts, tool bindings, rubrics,
  and their agent's user-facing SLOs. Agent Platform owns the SLOs of the
  interfaces PROD depends on.

### 2.4 Working agreement

- **Change notice.** 2 weeks for non-breaking changes with a feature flag;
  1 release cycle (6 weeks suggested) for breaking changes with migration
  SDK or codemod; emergency security changes may skip the window but require
  a retrospective.
- **Escalation.** Each peer track names a primary + backup liaison engineer.
  A shared `#agent-platform-peer-tracks` channel is the default room for
  non-urgent questions.
- **Incident reviews.** Any SEV-1 or SEV-2 that crosses a boundary gets a
  joint post-incident review within 10 business days.
- **Shared on-call.** Agent Platform + MLE run a joint on-call for the model
  gateway; Agent Platform + SRE share a joint on-call for mesh identity on
  the agent data plane.
- **Backlog surface.** Each peer track gets one standing weekly slot on the
  Agent Platform intake to triage shared items.
- **Metrics the contract watches.** Time-to-model-promotion, rate of
  product-team change-requests the platform blocks, tool-registry SLA,
  eval-suite CI-gate green rate, number of shadow / unsanctioned tool
  integrations discovered per quarter (target: trending down).

### 2.5 Review cadence

- **Quarterly** contract review with all liaisons.
- **Event-driven** review after any SEV-2+ where ownership was unclear at
  incident start.
- **New-entrant** review within 30 days of a new peer track or a new
  high-impact product team onboarding.

## 3. Implementation

Operationalizing the contract so it stays live, not shelfware:

1. **Store the contract as code.** Commit `docs/ownership-contract.md` to the
   agent-platform repo; co-own with liaison engineers from each peer track
   via `CODEOWNERS`. Every change ships via PR with all liaisons as required
   reviewers.
2. **Instantiate the liaisons.** Each peer track names one primary + one
   backup engineer; record names and pager handles in the contract. A row
   without a named human is unsigned.
3. **Stand up the shared channels.** Create `#agent-platform-peer-tracks`
   (non-urgent) and per-track `#ap-<track>-ops` (incident/liaison use).
   Pin the contract and the RACI matrix to the channel.
4. **Enforce change-notice in CI.** A changelog bot posts to the peer-track
   channel 2 weeks before any release that carries a `breaking:` label;
   releases without the window fail the release gate.
5. **Run the review cadence.** Schedule the quarterly contract review in the
   team calendar; add a post-incident template that asks "did a boundary
   violation contribute to this SEV?" so event-driven reviews actually fire.
6. **Track the §2.4 metrics.** Surface the five metrics in the platform
   health dashboard; a trend worse than last quarter is a recurring agenda
   item in the review.

## 4. Validation steps

1. Walk the RACI column-by-column: does any row have 0 or ≥2 `A`s?
2. For each boundary statement, can both teams veto? If only one side
   drafted it, re-open.
3. Can an engineer who just joined any peer track answer "who do I ping if X
   is broken?" after reading only this document?
4. Is there a named liaison engineer per peer track with a backup?
5. Does the working agreement name a numeric change-notice window?

## 5. Rubric / review checklist

| Criterion | 0 — missing | 1 — partial | 2 — strong |
|---|---|---|---|
| Peer-track coverage | <3 tracks | 3–4 tracks | ≥5 tracks (MLE, DE, SRE, SEC, PROD) |
| RACI integrity | Rows with 0 or >1 `A` | Mostly one `A` per row | Every row has exactly one `A`; `R`/`C`/`I` populated meaningfully |
| Boundary clarity | Prose only | Named per track | Named per track with an explicit "I don't own X" clause |
| Working agreement | Absent | Mentions escalation | Numeric change-notice window, named liaison per track, incident-review SLA |
| Review cadence | Absent | Named frequency | Frequency + event triggers (SEV-2, new entrant) |

Pass = ≥7/10 **and** no RACI row with 0 or >1 `A`.

## 6. Common mistakes

- **Two `A`s on one row.** Dual accountability is unaccountability. Split the
  activity into two rows instead.
- **"We'll figure it out in Slack."** No numeric change-notice window is a
  guarantee that boundary violations will recur.
- **Signing on behalf of a peer track.** The contract isn't real until each
  peer-track lead signs it.
- **Forgetting Data Engineering.** Retrieval-corpus freshness and labeling
  are classic unowned seams.
- **Treating Security as "consulted, always."** Give SEC explicit `A` roles
  (policy framework, audit) rather than token `C` roles everywhere; otherwise
  they become a review bottleneck.
- **No metrics on the contract itself.** Without the metrics in §2.4, you
  will not know whether the contract is working.

## 7. References

- Skelton, M. & Pais, M. *Team Topologies: Organizing Business and Technology
  Teams for Fast Flow*. IT Revolution, 2019 — team-interaction modes
  (collaboration, X-as-a-Service, facilitating) map directly onto the
  boundary statements in §2.3.
- CNCF TAG App Delivery, *Platform Engineering Maturity Model* —
  <https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/>
  — the *Operations* and *Investment* aspects map onto §2.4.
- NIST AI Risk Management Framework (AI RMF 1.0) —
  <https://www.nist.gov/itl/ai-risk-management-framework> — Govern and
  Manage functions require named accountable owners; the RACI above is the
  mechanism that satisfies that for an agent platform.
