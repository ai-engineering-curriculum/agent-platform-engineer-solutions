# Exercise 04 — Platform Adoption Scorecard (Four-Instrument Composition) — Solution

> Module: `mod-413-platform-leadership-and-operating-cadence`
> Type: design exercise (worked scorecard + four composed instruments + review cadence + rubric)

---

## 1. Solution overview

A platform-adoption number is almost always a lie by itself. "70% of agent
workloads are on the paved road" is a usage statistic; it says nothing about
whether the paved road is *helping*, whether the 30% off-road are the teams
with the hardest work, whether the engineers using the paved road would
recommend it to a peer, or whether the governance claims (NIST AI RMF GOVERN
policies, safety SLAs) are being enforced where the usage is happening. Each
of those is a separate signal with its own failure mode. Composed, they are
a scorecard; alone, each is a vanity metric.

This exercise asks the learner to design a **four-instrument adoption
scorecard**. Four was not chosen for aesthetic reasons: four is the minimum
coverage across the credible observation surfaces of a platform — what it
*emits* (system telemetry), what it *produces* (stream-team delivery
outcomes), what it *feels like* (developer sentiment), and what it
*guarantees* (governance and SLA coverage). Dropping any one of the four
produces a known pathology:

- No system-emitted measurement → adoption claims become executive narrative.
- No outcome measurement → the platform cannot answer "is it helping?"
- No sentiment measurement → the platform is blind to UX debt until the
  exceptions queue bursts.
- No governance measurement → the compliance story is paper, not evidence.

The scorecard composes the four instruments so that each one's weaknesses are
checked by the others. It drives the operating cadence
[[exercise-01-platform-roadmap-authored-against-stream-teams]] uses to score
the demand signal `S-2 Paved-road adoption gaps`. It validates each
build-vs-buy decision ([[exercise-02-build-vs-buy-portfolio-rubric]]) in the
quarter after the decision ships. And it feeds the retro inputs for any
cross-team incident ([[exercise-03-cross-team-incident-command-playbook]])
where a paved road underperformed.

The scorecard uses the **CNCF Platform Engineering Maturity Model** as its
frame — adoption, interfaces, operations, measurement aspects — and borrows
operational discipline from Google's *Site Reliability Workbook* (SLO
measurement) and the **NIST AI RMF** MEASURE function for the
governance-coverage instrument.

---

## 2. Worked implementation

### 2.1 The composition principle — four instruments, no single number

The scorecard refuses to collapse into a single composite. A single number
invites three failure modes: it is gameable (optimise the cheap input), it is
opaque (consumers cannot tell what moved), and it is lossy (a 70 that hides a
collapsed sentiment score is worse than a dashboard that shows both). The
scorecard publishes the four instruments as a **vector**, and each quarter's
narrative explains the movement in each.

The four instruments are **mutually constraining**:

- Instrument A (System-emitted usage) is a necessary signal but not
  sufficient on its own. It must be paired with B to prove benefit.
- Instrument B (Outcome deltas) is credible only when compared on-paved vs.
  off-paved — not as a raw team-level metric.
- Instrument C (Developer sentiment) is slow and biased — but is the only
  signal that catches UX debt before exception requests spike.
- Instrument D (Governance coverage) can look complete on paper — but only
  when A shows usage does D represent enforcement rather than theory.

A healthy scorecard moves all four in the right direction over time. A row
that moves A and D but not B or C is a row that is adopted and compliant and
not actually helping — which is a platform-engineering failure, not a
success.

### 2.2 Instrument A — System-emitted usage

**What it measures.** The observable fact that stream teams are routing
workloads through platform-sanctioned paths.

**Where it comes from.** The platform itself — the agent runtime's session
counter, the model gateway's request counter, the tool gateway's
authorisation events, the policy-plane decisions. System-emitted means
*derivable from platform telemetry*; no survey, no self-report.

| Metric | Definition | Target shape |
|---|---|---|
| **A-1 Paved-road reach** | Fraction of agent workloads (sessions, not teams) that run on the paved runtime | Rising; benchmark against a published quarterly goal |
| **A-2 Paved-road breadth** | Count of distinct stream teams with ≥1 production workload on each major paved capability (runtime, model gateway, tool gateway, safety plane, eval harness) | Rising; benchmark per capability |
| **A-3 Golden-path CI health** | % of documented golden paths whose CI-executable version passed in the last 24 h | ≥ 95% rolling 7-day |
| **A-4 Managed-SDK adoption** | Fraction of agents built on the sanctioned SDK family | Rising |
| **A-5 Off-road exception count** | Active off-road exceptions ([[exercise-04-paved-road-vs-golden-path-decision-matrix]], §2.3) | Declining or stable; spikes are a demand signal |
| **A-6 Deprecation ladder health** | Fraction of deprecated capability usage that has reached the migration deadline without migration | ≤ 5% |

Failure mode: Instrument A rewards usage regardless of whether users are
happy or productive. It must never be the only signal in a leadership
conversation.

### 2.3 Instrument B — Outcome signals from stream teams

**What it measures.** Whether being on the paved road is actually making
stream teams deliver better or faster. Outcomes are differential — the
credible comparison is **on-paved vs. off-paved for comparable work**, not a
raw productivity statement.

**Where it comes from.** Stream-team delivery systems — CI, deploy, incident,
change-management. The platform does not ask teams for this data; it
instruments the shared surfaces.

| Metric | Definition | Target shape |
|---|---|---|
| **B-1 Lead time delta** | Median lead time from PR open to production for agent features on-paved vs. off-paved | On-paved faster by a declared margin |
| **B-2 Change failure rate delta** | Change failure rate on-paved vs. off-paved | On-paved lower |
| **B-3 MTTR delta** | Mean time to restore on-paved incidents vs. off-paved incidents | On-paved lower |
| **B-4 Incident contribution share** | Fraction of SEV-1/2 incidents whose contributing factor was a paved-road capability | Declining; benchmark per plane |
| **B-5 Toil displacement** | Fraction of per-team custom infrastructure retired because the paved road absorbed it | Rising cumulative |
| **B-6 First-week-to-first-call** | Time from a new stream engineer's onboarding to a successful agent call on the paved road | Falling |

Failure mode: B requires that teams are measured on comparable work. B is
easily confounded (team composition, work mix, novelty). The paired A / C
evidence is how it stays honest.

Metric B-1, B-2, and B-3 are drawn from the DORA-style delivery signals
rather than from an AI-specific standard, because these are
delivery-pipeline questions — not AI-model questions. No published
agent-workload benchmarks exist for B-1..B-3 yet; the scorecard uses the
team's own historical comparison as evidence until one emerges.

### 2.4 Instrument C — Developer sentiment and experience

**What it measures.** Whether the people using the paved road would
recommend it, whether they feel more effective, and whether they are
spending time wrestling with the platform or with the business problem.

**Where it comes from.** A structured survey, run on a declared cadence,
plus signals that proxy sentiment between surveys (support-ticket volume,
exception-request velocity, Slack channel question volume).

| Metric | Definition | Target shape |
|---|---|---|
| **C-1 Platform NPS** | Standard NPS from stream engineers on the paved road | Positive, trending up |
| **C-2 "Can I ship in a day?" rate** | Share of surveyed engineers who say they can take an agent idea to a production-grade first version in ≤ 1 workday | Rising |
| **C-3 Flow fraction** | Fraction of self-reported "deep work time" vs. platform-wrestling time among on-paved engineers | Rising |
| **C-4 Support-ticket rate per 100 workloads** | Platform support tickets / 100 active workloads | Falling |
| **C-5 Slack question half-life** | Median time to a useful answer in the platform-help channel | Falling |
| **C-6 Golden-path tutorial completion rate** | % of new engineers who complete the first-time tutorial without opening a support ticket | Rising |

The SPACE framework (Forsgren, Storey, Maddila, Zimmermann, Houck, Butler —
*ACM Queue*, 2021) is the published reference for the shape of C —
Satisfaction, Performance, Activity, Communication, Efficiency. The scorecard
adopts SPACE's principle of multi-instrument sentiment rather than a single
composite number.

Failure mode: C is slow, biased toward respondents who are willing to
answer, and vulnerable to recency effects. Pairing with A (do they actually
use what they say they like?) and B (does their reported sentiment track
delivery outcomes?) is how it stays honest.

### 2.5 Instrument D — Governance and SLA coverage

**What it measures.** Whether the compliance and reliability promises the
platform makes to tenants are observably met where the usage is actually
happening.

**Where it comes from.** The policy plane, the safety plane, the SLO
dashboards, and the audit log.

| Metric | Definition | Target shape |
|---|---|---|
| **D-1 SLO adherence by plane** | Fraction of SLIs within objective in the quarter (per [[exercise-01-sli-and-slo-catalog-for-agent-workloads]]) | ≥ declared threshold per plane |
| **D-2 Safety-plane coverage** | Fraction of agent workloads with the mandated guardrail families active (per [[exercise-01-safety-plane-architecture-and-sla]], §2.2) | ≥ 99% for mandatory families |
| **D-3 Policy-plane coverage** | Fraction of tool invocations evaluated by the policy plane (per [[exercise-01-tool-permission-policy-plane]]) | ≥ 99% |
| **D-4 Audit-trace completeness** | Fraction of sessions with end-to-end trace propagation (OTel Gen AI) | ≥ 99% |
| **D-5 NIST AI RMF GOVERN coverage** | Named GOVERN-function items on the roadmap ([[exercise-01-platform-roadmap-authored-against-stream-teams]]) with evidence of enforcement | 100% of in-scope items |
| **D-6 Deprecation discipline** | Fraction of deprecation announcements that met their migration deadline | ≥ 95% |
| **D-7 Off-road exception discipline** | Fraction of active off-road exceptions whose sunset date is in the future and whose quarterly review is on time | 100% |

Failure mode: D can look complete on paper (policies written, SLOs defined)
while the actual enforcement is absent. D is only credible when paired with
A — enforcement without usage is theory; usage without enforcement is a
compliance incident waiting to happen.

### 2.6 The scorecard — one page, four instruments

```
┌──────────────────────────────────────────────────────────────────────┐
│  Platform Adoption Scorecard — Q4 2026                               │
├──────────────────────────────────────────────────────────────────────┤
│  A — Usage           │  B — Outcome deltas  │  C — Sentiment         │
│  A-1  72%     ▲ +6pp │  B-1 −38% on-paved   │  C-1 +31  ▲ +4         │
│  A-2  11 teams ▲ +2  │  B-2 −62% on-paved   │  C-2 61%  ▲ +8pp       │
│  A-3  97%     ▲ +2pp │  B-3 −44% on-paved   │  C-3 68%  ▲ +3pp       │
│  A-4  83%     ▲ +5pp │  B-4 safety 18%▼-5pp │  C-4 1.9  ▼ −0.4       │
│  A-5  14 exc. ▼ −3   │  B-5 cumulative ++   │  C-5 19 min ▼ −8 min   │
│  A-6  2.1%    ▼ −0.3 │  B-6 3.2 days ▼−1.1  │  C-6 78%  ▲ +6pp       │
├──────────────────────────────────────────────────────────────────────┤
│  D — Governance / SLA coverage                                       │
│  D-1 runtime 99.92% / gateway 99.88% / safety 99.94% / policy 99.91% │
│  D-2 99.6%  D-3 99.4%  D-4 99.1%  D-5 100%  D-6 97%  D-7 100%        │
├──────────────────────────────────────────────────────────────────────┤
│  Narrative:                                                          │
│    • Reach (A-1) moved on the back of the managed-retrieval capability│
│      shipping at Q3 end.                                             │
│    • Sentiment moved positively; C-3 flow fraction confirms B-1 is   │
│      a genuine improvement, not a measurement artefact.              │
│    • Exception count (A-5) fell as the managed-retrieval capability  │
│      absorbed four self-hosted off-road rows.                        │
│    • Watch: D-4 trace completeness lags target — see INC-2026-0147   │
│      follow-ups.                                                     │
│                                                                      │
│  Roadmap inputs this quarter: S-2 rows filed for A-4 gap in          │
│  payments-platform team, B-4 safety-plane contribution share in      │
│  knowledge-platform team.                                            │
└──────────────────────────────────────────────────────────────────────┘
```

Numbers are illustrative. The shape — four quadrants, movement indicators,
narrative tying the quadrants together, roadmap inputs — is the artifact.

### 2.7 The cadence — how the scorecard earns its keep

| Cadence | Audience | What happens |
|---|---|---|
| **Daily** | Automated | Instrument A and D streaming metrics refresh |
| **Weekly** | Platform core team | A-5 (exceptions) and D-4 (trace completeness) watched for spikes |
| **Monthly** | Platform leadership + stream-team leads | Monthly deltas on all four instruments; roadmap-signal (S-2) items filed |
| **Quarterly** | Platform leadership + executive sponsor | Full scorecard with narrative; benchmark against prior quarter and declared targets; adoption gaps feed [[exercise-01-platform-roadmap-authored-against-stream-teams]] |
| **Semi-annual** | Platform leadership + risk / compliance | D-5 (NIST AI RMF GOVERN) deep review |
| **Annual** | Platform leadership + VP engineering / CTO | Set next year's targets per instrument, retire stale metrics, publish year-over-year trend |

The scorecard's credibility is cumulative. The first few quarters produce a
baseline; the ones after produce trend. Teams discount a new scorecard until
they have seen it survive two or three quarters; the operating cadence is
the mechanism by which it does.

### 2.8 Common instrument-pairing patterns

A practised reader of the scorecard reads *pairs*, not single numbers. Six
pairs are especially diagnostic.

| Pair | Pattern | Interpretation |
|---|---|---|
| A up + B up | Usage rising, delivery better | Healthy adoption — paved road is helping. |
| A up + B flat | Usage rising, no delivery improvement | Usage is forced or performative; paved road is not yet a help. |
| A up + C down | Usage rising, sentiment falling | The paved road is being imposed. Expect exception-request spike (A-5) in ≤ 2 quarters. |
| A flat + C up | Usage flat, sentiment rising | Teams are discovering the paved road favourably but there is a frictional first-mile gap. Check A-3 (golden-path CI) and C-6 (tutorial completion). |
| A up + D flat | Usage rising, governance coverage not catching up | Governance gap; file roadmap row under S-5. |
| B up + D down | Delivery better, governance regression | Platform is trading off compliance for velocity; reviewed at semi-annual joint. |

These patterns are the main daily skill of the platform PM reviewing the
scorecard. The pairs are what turn four columns of numbers into a story.

### 2.9 Non-goals — what the scorecard deliberately is not

- **Not a composite index.** The scorecard refuses to collapse into a
  single number because single numbers hide the pairings in §2.8.
- **Not a team ranking.** Instruments are aggregated at platform or
  capability level, not per team. Team-level numbers surface in retros
  and embed sessions, never on the scorecard.
- **Not a performance review input.** The scorecard's job is to tune the
  platform, not to evaluate individuals. Confusing the two is how the
  scorecard dies.
- **Not static.** Instruments evolve. A metric that is no longer
  informative is retired at the annual review; a new one is added with
  explicit baselining.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Four instruments | A / B / C / D vector | Single composite score | Composite scores invite gaming and hide the pairings that are the actual signal. |
| Usage as a necessary but not sufficient instrument | A always paired with B and C | A alone as "adoption" | Usage-only measurement rewards forced adoption and hides frictional UX debt. |
| Outcome deltas instead of raw outcomes | B measured on-paved vs. off-paved | Raw DORA-style team metrics | Team-level DORA numbers are confounded by team composition and work mix; the credible signal is the differential. |
| Sentiment is multi-metric | C has six items, not one score | Single-item NPS | A single-item sentiment number is a single-item sentiment story; six items catch different failure modes. |
| Governance coverage is a usage-conditioned metric | D is credible only when paired with A | D alone as "we are compliant" | Policies that are not enforced where usage happens are paper policies. |
| Scorecard is a vector | Publish four quadrants | Publish one number | A vector forces the pairings into the conversation. |
| Pairings as the reading skill | §2.8 pair interpretation | Each metric read in isolation | The scorecard's practical use is in the pairings; teaching the pairings makes the scorecard a tool, not a dashboard. |
| Cadence spans daily to annual | Six tiers | Quarterly only | Different audiences; different decision sets; streaming instruments change at a different rhythm than governance ones. |
| Scorecard feeds roadmap S-2 | Explicit integration | Scorecard as standalone document | A scorecard that does not drive change is theatre. The S-2 channel ([[exercise-01-platform-roadmap-authored-against-stream-teams]], §2.1) is where it drives change. |
| Scorecard is platform-level, not team-level | Aggregates | Team ranking | Team-level public scoring turns adoption into a political act and corrupts the signal. |
| D-5 names NIST AI RMF GOVERN items | Named clauses | "Compliance stuff" | Named clauses are what auditors ask about; the scorecard answers at the clause level. |
| Narrative required every quarter | Short written explanation of movement | Numbers only | Numbers without narrative are read by nobody; a 2-paragraph narrative is what makes the scorecard a conversation. |
| Off-road exception count as a signal | A-5 declining or stable | A-5 ignored | Exception requests are the richest demand signal the platform has; dropping them to zero is also a signal (nobody trusts the exception process). |
| Deprecation discipline tracked explicitly | D-6 | Deprecations as someone else's problem | Deprecations ship adoption signals downstream; D-6 keeps them honest. |

---

## 4. Validation steps

A platform-adoption scorecard passes review when:

1. **All four instruments are declared and distinct** — system-emitted
   usage, outcome deltas, sentiment, governance coverage. Missing any
   one is a review failure.
2. **Every metric in each instrument has a definition and a target
   shape.** A metric without a target shape is a metric that will be
   argued about every quarter.
3. **No composite single number.** The scorecard publishes the vector.
4. **The pairing-pattern table (§2.8) is included.** A scorecard without
   taught pairings is a dashboard.
5. **System-emitted metrics are derivable from platform telemetry**
   (runtime, gateways, policy plane, safety plane, audit log), not from
   surveys or self-report.
6. **Outcome deltas are on-paved vs. off-paved**, not raw team-level
   productivity numbers.
7. **Sentiment is multi-metric.** Single-item NPS alone is a review
   failure.
8. **Governance coverage is usage-conditioned** — D is paired with A so
   that compliance is evidenced where the usage actually is.
9. **A multi-tier cadence is declared** (daily / weekly / monthly /
   quarterly / semi-annual / annual) with named audiences.
10. **The scorecard feeds the roadmap**, with an explicit S-2 pipeline
    into [[exercise-01-platform-roadmap-authored-against-stream-teams]].
11. **Non-goals are declared** — not a composite index, not a team
    ranking, not a performance-review input, not static.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Instrument coverage | 1–2 instruments | 3 instruments | All four — usage / outcome / sentiment / governance |
| Metric definition per instrument | Vague | Defined but no target | Definition + target shape per metric |
| No-composite discipline | Single number | Both composite and vector | Vector only; composite refused |
| Pairing patterns | None | Mentioned | Full pairing table (≥6 patterns) as reading skill |
| System-emitted vs. self-report distinction | None | Mentioned | Instrument A is strictly telemetry-derived; C is clearly separated |
| Outcome-delta framing | Raw team metrics | Partial | On-paved vs. off-paved with named margin |
| Governance-coverage usage conditioning | D stands alone | Mentioned | D always paired with A; usage-conditioned claim required |
| Cadence | Quarterly only | 2–3 tiers | Six tiers (daily / weekly / monthly / quarterly / semi-annual / annual) with audiences |
| Roadmap pipeline | None | Mentioned | Explicit S-2 channel into [[exercise-01-platform-roadmap-authored-against-stream-teams]] |
| Narrative requirement | Numbers only | Optional narrative | Mandatory per-quarter narrative tying the four instruments |
| Standards cross-walk | None | One standard | CNCF PE Maturity + NIST AI RMF MEASURE + GOVERN + SPACE-style sentiment |
| Non-goals declared | None | Mentioned | Explicit: not composite, not team ranking, not performance review, not static |

Pass = 16/24 with no zero on Instrument coverage, No-composite discipline,
Pairing patterns, or Governance-coverage usage conditioning.

---

## 6. Common mistakes

- **Reporting a single "adoption number."** 70% paved-road reach is a
  vanity metric unless it is paired with outcome and sentiment. The
  single-number trap is the most common scorecard failure.
- **Treating usage as adoption.** Usage is a necessary condition for
  adoption, not a synonym. Usage + positive sentiment + delivery
  improvement is adoption.
- **Comparing raw team productivity across teams.** Teams differ in
  composition, work mix, and novelty. The credible outcome signal is
  the **delta** between on-paved and off-paved for comparable work
  within the same teams or team classes.
- **One-item NPS as sentiment.** NPS without supporting items
  (flow fraction, tutorial completion, support-ticket rate) is a
  single-item story that rises and falls on recency effects.
- **Governance coverage without usage conditioning.** 100% policy
  coverage means nothing if 20% of workloads are off-paved. D is only
  credible paired with A.
- **Dropping off-road exceptions to zero.** A-5 at zero is not a
  success; it usually means the exception process is broken or
  unused. Exceptions are the richest demand signal; drive them down
  only when the paved road has absorbed their cause.
- **Scorecard as team scoreboard.** Publishing per-team adoption
  rankings turns adoption into a political act. Stick to platform-
  and capability-level aggregates.
- **Scorecard that does not drive change.** A scorecard whose quarterly
  outputs never land on the roadmap is a report. The S-2 channel
  integration is the forcing function.
- **No narrative.** Numbers without a 2-paragraph narrative are read
  by nobody. The narrative is where the pairings become a story.
- **Set-it-and-forget-it metrics.** Metrics that stop being informative
  (saturating at 99.9%, drifted off their original question) must be
  retired at annual review. Keeping them clogs the dashboard.
- **DORA metrics without agent-specific context.** Lead time, change
  failure rate, and MTTR apply to agent workloads but mean different
  things when the shipped artifact is a prompt + a safety rule set.
  The scorecard explains what "change failure" means in context.
- **Mixing scorecard and performance review.** The scorecard's
  authority comes from its blame-free use. Using it as a performance
  review input destroys the honesty of the inputs.

---

## 7. References

Normative and governance frameworks:

- NIST AI Risk Management Framework (AI 100-1) — MEASURE 2.2 (ongoing
  monitoring), MEASURE 4.2 (feedback mechanisms), GOVERN 1.4 (workforce
  training and competency) — https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI 600-1 — Generative AI Profile —
  https://doi.org/10.6028/NIST.AI.600-1
- OWASP Machine Learning Security Top 10 —
  https://owasp.org/www-project-machine-learning-security-top-10/ —
  informs the safety-plane coverage portion of Instrument D.
- MITRE ATLAS — https://atlas.mitre.org/ — informs the adversarial-
  robustness portion of Instrument D for safety-plane coverage.

Platform-engineering and measurement frameworks:

- CNCF TAG App Delivery — *Platform Engineering Maturity Model* —
  https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/
  — adoption, interfaces, operations, measurement aspects.
- CNCF — *Platforms White Paper* —
  https://tag-app-delivery.cncf.io/whitepapers/platforms/
- Google SRE — *The Site Reliability Workbook*, Chapter 2 (Implementing
  SLOs) — https://sre.google/workbook/implementing-slos/ — informs
  Instrument D's SLO-adherence metric.
- Google SRE — *Site Reliability Engineering*, Chapter 4 (Service Level
  Objectives) — https://sre.google/sre-book/service-level-objectives/

Delivery and developer-experience frameworks:

- DORA — *Accelerate State of DevOps* programme — lead time, change
  failure rate, MTTR as paired delivery metrics —
  https://dora.dev/
- Forsgren, N., Storey, M.-A., Maddila, C., Zimmermann, T., Houck, B.,
  Butler, J. — *The SPACE of Developer Productivity* — *ACM Queue*, vol.
  19, no. 1, 2021 — multi-metric framework for sentiment / performance /
  activity / communication / efficiency —
  https://queue.acm.org/detail.cfm?id=3454124

Observability:

- OpenTelemetry Semantic Conventions for Generative AI —
  https://opentelemetry.io/docs/specs/semconv/gen-ai/ — the trace
  propagation Instrument D-4 is measured against.

Cross-exercise references in this solutions repo:

- [[exercise-01-platform-roadmap-authored-against-stream-teams]] —
  consumes S-2 signal (adoption gaps) from this scorecard.
- [[exercise-02-build-vs-buy-portfolio-rubric]] — portfolio decisions
  validated downstream by this scorecard.
- [[exercise-03-cross-team-incident-command-playbook]] — retros feed
  Instrument B-4 (safety-plane / plane incident contribution share).
- [[exercise-04-paved-road-vs-golden-path-decision-matrix]] — defines
  the paved-road vs. off-road framing the scorecard measures.
- [[exercise-01-sli-and-slo-catalog-for-agent-workloads]] — Instrument
  D-1 (SLO adherence) consumes this catalogue.
- [[exercise-01-safety-plane-architecture-and-sla]] — Instrument D-2
  (safety-plane coverage) consumes this SLA.
- [[exercise-01-tool-permission-policy-plane]] — Instrument D-3
  (policy-plane coverage) consumes this plane's enforcement signal.
