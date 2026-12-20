# Exercise 01 — Platform Roadmap Authored Against Stream Teams (Solution)

> Module: `mod-413-platform-leadership-and-operating-cadence`
> Type: design exercise (worked roadmap artifact + discovery method + prioritisation rubric + rubric)

---

## 1. Solution overview

A platform roadmap that is written **for** stream teams (without them) describes the
platform engineering team's internal preferences. A platform roadmap that is written
**against** stream teams is anchored to the actual, observable demands and
constraints of the teams whose work the platform exists to accelerate. The two
look almost identical in format and are completely different in effect.

The exercise asks the learner to produce a platform roadmap that is **demand-sourced**
from stream teams, **prioritised** against a declared rubric, and **delivered** on
a cadence those teams can plan around. The deliverable is not a list of work the
platform team wants to do — it is a compact artifact that carries, for each item:
a named demand signal, a named benefitting stream team (or class of teams), the
paved-road position the item takes, the cost to the platform team, and the
accountability loop that will confirm the item actually helped.

This is a design exercise. The worked artifact uses Team Topologies' vocabulary
(stream-aligned, platform, enabling, complicated-subsystem) because it is the
dominant published frame for structuring platform–stream relationships, and
because the rest of this module and [[exercise-01-platform-vs-product-boundary-mapping]]
already use it. The governance scaffolding is drawn from the **CNCF Platform
Engineering Maturity Model** (adoption, interfaces, operations, measurement) and
the **NIST AI RMF** GOVERN function for the AI-specific items (for example,
model-gateway roadmap commitments and safety-plane coverage).

The deliverables of neighbouring exercises interlock with this one:
[[exercise-02-build-vs-buy-portfolio-rubric]] is how each roadmap row is
*scored* on build-vs-buy; [[exercise-03-cross-team-incident-command-playbook]]
is what the roadmap commits to when a roadmap item ships into shared
on-call surface area; [[exercise-04-platform-adoption-scorecard]] is the
measurement loop that confirms a shipped roadmap item is actually being adopted.

---

## 2. Worked implementation

The worked artifact has five parts. A passing submission need not be identical,
but every part must appear.

### 2.1 The input deck — demand sources the roadmap is authored against

A roadmap "authored against" stream teams means the item population is sourced
from observable signals, not from the platform team's own backlog. Six input
channels cover the credible sources.

| Channel | What it captures | Cadence | Owner |
|---|---|---|---|
| **S-1 Stream-team embed sessions** | Platform engineer sits with each stream team for a half-day per quarter; writes an unfiltered field note on friction points | Quarterly | Platform PM |
| **S-2 Paved-road adoption gaps** | Rows on the adoption scorecard ([[exercise-04-platform-adoption-scorecard]]) where a paved road exists but adoption is stuck | Monthly | Platform PM |
| **S-3 Exception-request log** | Off-road exceptions the platform has granted ([[exercise-04-paved-road-vs-golden-path-decision-matrix]], §2.3) with ≥3 instances of the same shape | Continuous | Platform governance |
| **S-4 Incident retrospectives** | Post-incident actions whose remediation is platform-owned | Per incident | Incident commander → Platform PM |
| **S-5 Compliance / risk asks** | Governance-driven items (NIST AI RMF GOVERN 1.1, 1.2; audit findings) that the platform must absorb | As raised | Risk / Legal partners |
| **S-6 Peer-track roadmaps** | Model-platform, data-platform, security-platform, developer-platform roadmaps for items that cross our boundary | Quarterly | Peer-track leads |

The platform team's own ideas are not an input channel. They appear only as
**S-7 Platform-internal hypotheses** and must find at least one stream-team
confirmation before they are eligible to be scheduled. This rule is the single
lever that turns an inward-facing roadmap into an outward-facing one.

### 2.2 The prioritisation rubric — how a demand becomes a row

Every candidate item is scored on five dimensions. The rubric is a scoring
instrument, not a decision; final sequencing is set in §2.4 under declared
constraints.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **D-A Reach** (how many stream teams benefit) | 1 team | 2–3 teams | 4–8 teams | >8 teams / all |
| **D-B Severity of current friction** | Nice-to-have | Workaround exists | No workaround; teams are stuck | Blocking a committed external delivery |
| **D-C Paved-road fit** ([[exercise-04-paved-road-vs-golden-path-decision-matrix]]) | Pure product work | Golden-path candidate | New paved-road capability | Replaces an existing paved road with a better one |
| **D-D Platform leverage** | Only platform team benefits | Platform team saves effort | Removes a repeated enabling-team intervention | Removes a class of incidents or audit findings |
| **D-E Risk if we don't ship** | None | Minor | Compliance / reliability pressure | Named deadline (incident actions, regulator, contractual) |

Items scoring < 4 total enter the "golden-path only" column (we document the
pattern, we do not build the capability). Items scoring ≥ 10 enter the fast
lane. Items in between are sequenced against capacity in §2.4.

A single rubric dimension is never a decision on its own. A team shouting for an
item scoring 2/15 does not create a roadmap row; the next discovery conversation
should instead figure out what the underlying need actually is.

### 2.3 The row template — what each roadmap item carries

Each row is a compact contract between the platform team and the stream team(s).
Rows are written once, reviewed quarterly, and are the artifact that anchors the
operating cadence.

```yaml
# roadmap-row.yaml
id: PR-2026-014
title: "Managed retrieval index with per-tenant encryption"
status: "scheduled | in-flight | shipped | shadow | retired"
source_signal:                    # which input channel surfaced this
  channel: "S-3 Exception-request log"
  evidence: "5 off-road exceptions in Q3–Q4 for self-hosted vector stores"
benefits:
  teams: ["search", "customer-ops", "knowledge", "legal-review"]
  topology_class: "stream-aligned"      # Team Topologies term; stream-aligned | platform | enabling | complicated-subsystem
paved_road_position:
  kind: "new-paved-road"              # new-paved-road | golden-path | replacement | retirement
  interaction_mode: "X-as-a-Service"  # Team Topologies interaction mode
build_vs_buy:
  score_ref: "[[exercise-02-build-vs-buy-portfolio-rubric]] result: BUILD"
  rationale: "Tenant isolation requirement; no vendor meets contract C-14"
cost_to_platform:
  engineers_fte: 1.5
  wall_clock_weeks: 10
  on_call_surface_added: true
  deprecations_required: ["self-hosted-vector-store-pattern"]
accountability:
  shipping_commitment: "GA 2026-Q2 end"
  adoption_target: "≥3 stream teams on-paved by GA + 1 quarter"
  measurement_ref: "[[exercise-04-platform-adoption-scorecard]] rows A-4 and I-2"
  review_window: "Quarterly OKR check-in; retire if adoption < target at GA+2 quarters"
governance:
  risk_mapping: "NIST AI RMF GOVERN 1.1 (policy), MAP 1.6 (operational context)"
  security_review_required: true
dependencies: ["model-gateway schema v2.3", "observability trace propagation (mod-408)"]
```

The `accountability` block is the row's load-bearing part. A roadmap item
without a named adoption target and a named retirement window is a vanity
project — it will ship, nobody will adopt it, and nobody will remove it.

### 2.4 The quarterly plan — turning rows into a schedule

The team publishes a four-column plan every quarter. Rows move between columns
only at quarter boundaries; mid-quarter drift is logged as a change.

| Column | What is in it | Capacity rule |
|---|---|---|
| **Now** (0–3 months) | Committed; teams can plan against these | ≤ 60% of platform engineering capacity; the rest is incident / enabling / keeping-the-lights-on |
| **Next** (3–6 months) | Scoped; stream-team dependencies being lined up | Candidates only; may change on input signal |
| **Later** (6–12 months) | Scored but not scoped | Signal for prioritisation discussion; not a commitment |
| **Not now** | Explicitly rejected (with reason) | Published so teams stop asking; reviewed annually |

The **Not now** column is the deliberate counter to the "secret backlog" failure
mode where teams waste cycles re-pitching work the platform has already
decided against. Rejection with reason is cheaper than rejection by silence.

### 2.5 The operating cadence — how the roadmap stays honest

| Cadence | Who | What |
|---|---|---|
| **Weekly** | Platform core team | Progress on Now-column items; blockers raised; mid-quarter drift logged |
| **Fortnightly** | Platform + one stream team on rotation | Deep-dive embed; outputs feed S-1 channel |
| **Monthly** | Platform PM + Peer-track leads (S-6) | Cross-platform dependency sync; catches "two platforms building the same capability" |
| **Quarterly** | Platform leadership + stream-team leads | Rubric re-score; column promotion/demotion; adoption scorecard review ([[exercise-04-platform-adoption-scorecard]]) |
| **Semi-annual** | Platform leadership + risk / compliance | Govern-function review; NIST AI RMF GOVERN items on the roadmap are tracked to committed dates |
| **Annual** | Platform leadership + VP engineering / CTO | Platform charter; `Not now` column reviewed in full |

### 2.6 Worked row — sample for review

The sample row below is a self-contained walkthrough a reviewer can use to
verify the discipline.

> **PR-2026-014 — Managed retrieval index with per-tenant encryption**
>
> **Source:** S-3 Exception-request log. In Q3 and Q4 of the prior year, five
> stream teams (search, customer-ops, knowledge, legal-review, risk-platform)
> each filed an off-road exception for a self-hosted vector store. Each team's
> implementation differed on auth model, backup discipline, and encryption
> posture; none had a documented incident runbook. The exception-request log
> is the demand signal; the adoption-gap on the current (off-the-shelf
> third-party) paved road is the secondary signal.
>
> **Rubric score:** D-A=2 (4–8 teams); D-B=2 (teams stuck without
> workaround that meets contract C-14); D-C=3 (replaces today's uneven
> off-road pattern with a paved road); D-D=3 (removes a repeated enabling-team
> intervention — platform security was being pulled into every rollout);
> D-E=2 (contract C-14 compliance pressure). Total 12 → fast lane.
>
> **Build-vs-buy:** scored via [[exercise-02-build-vs-buy-portfolio-rubric]]
> as BUILD on strategic-differentiation and risk-of-buy columns (tenant
> isolation requirement); accept vendor dependency for underlying vector
> engine (component reuse).
>
> **Cost:** 1.5 FTE for 10 weeks of engineering + 0.25 FTE of platform
> security embed + 0.1 FTE of on-call surface absorbed.
>
> **Accountability:** GA by 2026-Q2 end. Adoption target: ≥3 of the five
> requesting teams migrated by GA+1 quarter. Retire criterion: if
> adoption < 3 teams by GA+2 quarters, scrap the paved road and revise the
> exception process — do not keep an un-adopted service running.
>
> **Governance:** NIST AI RMF GOVERN 1.1 (policy and procedure for
> per-tenant data boundary) and MAP 1.6 (operational context of the
> retrieval use cases) mapped as evidence for the annual AI governance
> review.

### 2.7 Non-goals — what this roadmap is deliberately not

- **Not a backlog groomer.** The roadmap carries ≤ 40 rows across all columns.
  Backlog items below the "golden-path only" cut do not appear; they live on
  team-internal boards until they build a demand case.
- **Not a product roadmap.** The platform does not ship business features. A
  row's benefit statement is phrased in terms of leverage ("this removes a
  class of friction for N stream teams"), never in terms of business KPIs the
  platform team does not own.
- **Not a dates calendar.** Dates appear only on the Now column and on
  governance-driven items. A roadmap with dates on every row is a roadmap
  that will be falsified every quarter.
- **Not a political artifact.** Rows are rejected on rubric evidence, not on
  which team's leadership is loudest. The `Not now` column is the honesty
  check on this.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Demand channels enumerated | Six external + one internal | "Platform team ideas" as primary input | Inward-sourced roadmaps drift into the platform team's preferences; the single "internal hypothesis needs stream-team confirmation" rule is the one anti-drift lever. |
| Rubric with five dimensions | Reach, severity, paved-road fit, platform leverage, risk | Single "ROI" number | A single number is unfalsifiable and smuggles assumptions. Five observable dimensions force explicit evidence. |
| `Not now` column published | Explicit rejections visible to stream teams | Silent rejections | Silence costs cycles in repeat pitching and corrodes trust. Named rejections are cheaper than ghosting. |
| 60% capacity cap on Now column | 40% held for incident / enabling | 100% on roadmap commitments | A platform with 100% committed capacity has no room to absorb the incidents the roadmap itself creates. |
| Adoption target on every row | Named target + retirement rule | "We will ship it" | A shipped-but-unadopted capability is a liability. Retirement rule forces the honest call. |
| Row carries build-vs-buy ref | Links to [[exercise-02-build-vs-buy-portfolio-rubric]] | Build-vs-buy decided ad hoc per row | Portfolio consistency requires one rubric; see exercise 02. |
| Governance mapped per row | NIST AI RMF function/clause named | Governance handled outside the roadmap | Governance items that live outside the roadmap are items with no capacity commitment and will slip. |
| Column promotion only at quarter boundaries | Discrete cadence | Rolling column edits | Columns that move continuously are indistinguishable from no columns at all. |
| Weekly + quarterly + annual cadence | Multi-tier | Only one meeting rhythm | Weekly for drift; quarterly for direction; annual for charter. Each tier has a different audience and decision set. |
| Team Topologies vocabulary | Stream-aligned / platform / enabling / complicated-subsystem | Ad-hoc team taxonomy | Industry-standard vocabulary reduces negotiation cost with partner tracks; aligns with [[exercise-01-platform-vs-product-boundary-mapping]]. |

---

## 4. Validation steps

A roadmap artifact passes review when:

1. **Every row names an input channel (S-1..S-6) and the evidence under it.**
   An unsourced row means a platform-team preference is masquerading as
   demand.
2. **Every row names the benefitting stream teams** (by name or
   explicit class). Rows benefitting "platform" only are rejected or moved
   to an internal-work tracker.
3. **Every row carries a rubric score across all five dimensions** and the
   score justifies the column it is in.
4. **Every row carries an adoption target and a retirement rule.** Rows
   that cannot name either are not committable.
5. **The Now column is ≤ 60% of platform engineering capacity.** Fully
   committed capacity is a review failure because it leaves nothing for
   incident load and enabling work.
6. **The Not now column is non-empty and reviewed annually.** An empty
   Not now column is a tell that rejections are happening silently.
7. **Governance-mapped rows (NIST AI RMF GOVERN items)** have committed
   dates and named owners; governance rows cannot sit in Later indefinitely.
8. **Build-vs-buy scoring is linked** from each row to
   [[exercise-02-build-vs-buy-portfolio-rubric]]. Rows without a scored
   decision are at risk of being re-litigated mid-flight.
9. **Operating cadence is declared** (weekly / fortnightly / monthly /
   quarterly / semi-annual / annual) with named owners per tier.
10. **Platform-internal hypotheses (S-7)** are flagged and show an
    attached stream-team confirmation before they are scheduled.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Demand sourcing | Internal backlog only | 1–2 channels | Six external channels + confirmation rule on internal hypotheses |
| Prioritisation rubric | None / single ROI number | 2–3 dimensions | Five dimensions with observable evidence per score |
| Row template completeness | Freeform rows | Partial template (title + owner only) | Full template incl. source signal, rubric score, cost, accountability, governance |
| Scheduling discipline | Single list | Quarterly list | Four columns (Now, Next, Later, Not now) with promotion rules |
| Capacity realism | Fully committed | Named reserve | ≤ 60% on Now column with named reserve for incident / enabling |
| Accountability loop | Ship date only | Adoption target | Adoption target + retirement rule tied to [[exercise-04-platform-adoption-scorecard]] |
| Governance integration | None | Mentioned | Per-row NIST AI RMF (GOVERN / MAP) mapping with owners and dates |
| Cadence | Single meeting | 2–3 cadences | Multi-tier (weekly / fortnightly / monthly / quarterly / semi-annual / annual) with named owners |
| Peer-track interlock | None | Single sync | Monthly peer-track sync with named counterpart leads |
| Non-goals declared | None | Mentioned | Explicit: not a backlog, not a product roadmap, not a dates calendar, not political |

Pass = 14/20 with no zero on Demand sourcing, Accountability loop, or
Capacity realism.

---

## 6. Common mistakes

- **Writing the roadmap in a conference room.** A roadmap that was never
  reviewed with the stream teams it serves is a wishlist in table form.
  The embed cadence (S-1) is the lever; skip it and the rest of the
  structure is theatre.
- **Treating adoption as a lagging indicator only.** Adoption target is a
  commitment, not a hope. A row without a named target will ship without
  adoption and nobody will notice.
- **Platform team's own ideas as primary input.** S-7 (internal hypothesis)
  is legal only with a stream-team confirmation. Skipping this rule
  converts the roadmap into platform-team self-expression.
- **Fully committed Now column.** 100% capacity on roadmap items means
  every incident becomes a schedule slip. Reserve ≥ 40% of capacity.
- **Silent rejections.** The Not now column exists precisely so stream
  teams can see what has been rejected and why. Without it, teams waste
  cycles re-pitching the same rejected idea.
- **Rows without a retirement rule.** Shipped-and-unadopted capabilities
  accumulate forever. The retirement rule is the forcing function.
- **One-dimensional ROI.** A single ROI score is pseudo-objective. Five
  observable dimensions with evidence are harder to game and easier to
  defend.
- **Dates on every row.** Dates belong on Now items and governance-driven
  rows. Dates on Later-column rows will be falsified and corrode trust in
  the document.
- **No peer-track sync.** Two platforms building the same capability in
  parallel is the predictable outcome of no monthly peer-track sync.
- **Mixing product and platform benefits.** Rows that borrow business KPIs
  the platform does not own ("this will raise retention by 2%") will be
  measured against those KPIs and fail; keep benefit statements in
  leverage terms.
- **Team Topologies vocabulary dropped on top without the interaction mode.**
  Naming a team "stream-aligned" without declaring the interaction mode
  (collaboration, X-as-a-Service, facilitating) loses the main
  decision-forcing value of the frame.
- **Treating the roadmap as the only communication channel.** The roadmap
  is the artifact; the operating cadence is where it earns trust. A
  roadmap without a cadence is a PDF.

---

## 7. References

Normative and platform-engineering frameworks:

- NIST AI Risk Management Framework (AI 100-1) — GOVERN function (policy,
  accountability, workforce, roles) and MAP function (operational context)
  — https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI 600-1 — Generative AI Profile of the AI RMF —
  https://doi.org/10.6028/NIST.AI.600-1
- CNCF TAG App Delivery — *Platform Engineering Maturity Model* —
  https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/
  — adoption, interfaces, operations, measurement aspects.
- CNCF — *Platforms White Paper* —
  https://tag-app-delivery.cncf.io/whitepapers/platforms/ — platform
  thinking vocabulary.

Operating practice:

- Skelton, M. & Pais, M. *Team Topologies*, IT Revolution, 2019 — team
  types (stream-aligned, platform, enabling, complicated-subsystem) and
  interaction modes; "thinnest viable platform."
- Google SRE — *The Site Reliability Workbook*, Chapter 18 (SRE Team
  Lifecycles) — informs the multi-tier cadence —
  https://sre.google/workbook/sre-team-lifecycles/
- Google SRE — *Site Reliability Engineering*, Chapter 32 (Evolving SRE
  Engagement Model) — informs the peer-track sync pattern —
  https://sre.google/sre-book/evolving-sre-engagement-model/

Cross-exercise references in this solutions repo:

- [[exercise-01-platform-vs-product-boundary-mapping]] — defines the
  platform vs. product boundary the roadmap authors to.
- [[exercise-04-paved-road-vs-golden-path-decision-matrix]] — defines the
  paved-road position each roadmap row takes.
- [[exercise-02-build-vs-buy-portfolio-rubric]] — scoring instrument for
  each row's build/buy call.
- [[exercise-04-platform-adoption-scorecard]] — measurement loop that
  closes the accountability block on each roadmap row.
- [[exercise-03-cross-team-incident-command-playbook]] — the on-call
  contract shipped roadmap items absorb.
