# Exercise 03 — CNCF Platform Maturity Self-Assessment — Solution

## 1. Solution overview

The CNCF Platform Engineering Maturity Model (CNCF TAG App Delivery, Platforms
Working Group) scores a platform across **five aspects** — **Investment,
Adoption, Interfaces, Operations, Measurement** — on **four maturity levels**:
**Provisional → Operational → Scalable → Optimizing**.

The exercise asks the learner to score an agent platform against this model,
with evidence, and to propose the next maturity step for each aspect. A strong
submission:

1. Assesses each of the five aspects at a single level, with concrete evidence.
2. Does not round upward — if some rubric criteria fail, the aspect is at the
   lower level.
3. Names the *one* next action per aspect that would move it up a level.
4. Reconciles aspects that are mismatched (e.g., platform at *Scalable* for
   Interfaces but *Provisional* for Measurement).

## 2. Worked answer — self-assessment for a mid-maturity agent platform

Assume a platform that: ships a paved-road SDK used by 6 of 9 agent-owning
teams, runs a managed runtime + MCP gateway + eval harness, publishes an SLO
dashboard, has a single on-call, bills centrally, and has no formal product
roadmap.

### 2.1 Scoring

| Aspect | Current level | Evidence | Next step → target level |
|---|---|---|---|
| **Investment** | Operational | Dedicated team (6 FTE), named platform PM, FY budget line; **but** no explicit product roadmap and no customer-funded features. | Stand up a formal 6-quarter roadmap and publish it to peer tracks → *Scalable*. |
| **Adoption** | Operational | 6/9 agent teams on the paved-road SDK; onboarding takes ~1 week; onboarding is pulled by teams, not pushed. | Instrument "time to first eval-gated deploy" and drive it under 2 days; onboard the remaining 3 teams → *Scalable*. |
| **Interfaces** | Scalable | Self-service SDK + CLI + REST API; versioned (N and N-1); docs with runnable examples; portal catalog for tools/models; API-stability contract published. | Add internal-developer-platform UI with golden-path templates and ephemeral environments → *Optimizing*. |
| **Operations** | Operational | One 24×7 on-call; SLOs for runtime and gateway; incident reviews within 10 business days; **but** no per-tenant error budgets and no chaos-engineering practice. | Introduce per-tenant error budgets and a monthly game-day → *Scalable*. |
| **Measurement** | Provisional | SLO dashboards exist; **but** no user-satisfaction survey, no DORA-style metrics for platform users, no cost-attribution reports. | Launch a quarterly platform-user NPS/CES survey and publish DORA metrics for platform-using teams → *Operational*. |

### 2.2 Reading the mismatch

The platform is **Interfaces-heavy, Measurement-light** — a common anti-pattern:
good product polish on the outside, thin feedback loop on the inside. Until
Measurement reaches *Operational*, the team cannot credibly claim the
Interfaces score is helping users. The next investment belongs in Measurement,
not in another portal feature.

### 2.3 Composite score and what it means

Taking the lowest aspect as the composite (common convention for maturity
models), this platform is at **Provisional** overall despite Scalable-level
Interfaces. The headline claim in a leadership readout should be: *"We are a
Provisional platform with Scalable interfaces and no measurement loop. First
investment: Measurement."*

## 3. Implementation

How to run the self-assessment so the score is defensible and actionable:

1. **Pick the review panel.** Include the platform PM, the platform tech
   lead, one on-call engineer, and at least one liaison from a stream-aligned
   product team. A one-person self-assessment drifts upward.
2. **Collect dated evidence per aspect.** Before the review, link each aspect
   to a dashboard URL, signed doc, or named ritual. Rows without evidence
   score at the current level - 1.
3. **Score lowest-criterion-wins.** For each aspect, score at the lowest
   level any individual rubric criterion satisfies. No rounding up; no
   averaging.
4. **Record the mismatch read.** Note explicitly where aspects diverge (e.g.,
   Interfaces at *Scalable*, Measurement at *Provisional*); the first
   investment goes to the lowest aspect, not the loudest stakeholder.
5. **Commit the output.** Store the completed matrix as
   `docs/platform/maturity-YYYYQn.md`; link from the team OKRs so the
   next-step column becomes quarterly planning input.
6. **Re-run quarterly.** A date-stamped diff between quarters is the only
   defense against aspirational drift.

## 4. Validation steps

1. For every aspect, is there at least one piece of **evidence** (a dashboard
   URL, a signed doc, a named ritual) — not just a claim?
2. Is the **lowest-aspect-wins** rule applied to the composite score, or does
   the submission average upward?
3. Does every "next step" **move exactly one level**, not two? Jumping levels
   is a planning smell.
4. Does the submission identify at least one **mismatch** between aspects and
   discuss which to invest in first?
5. Are evidence items dated or version-pinned, so the self-assessment is
   reproducible next quarter?

## 5. Rubric / review checklist

| Criterion | 0 — missing | 1 — partial | 2 — strong |
|---|---|---|---|
| Aspect coverage | <5 aspects scored | 5 aspects scored | 5 aspects + explicit composite |
| Evidence quality | Claims only | Some evidence | Every aspect has dated evidence (link, doc, ritual) |
| No-rounding-up discipline | Rounded up on ≥1 aspect | Rounded up on 1 aspect | No rounding; lowest-criterion-wins per aspect |
| Next-step plausibility | Multi-level jumps | Mostly one-level jumps | Every next step is one level, with a named owner |
| Mismatch analysis | Absent | Noted | Analyzed; investment priority argued |

Pass = ≥7/10 **and** no "No-rounding-up discipline" at 0.

## 6. Common mistakes

- **Rounding up the whole platform to the highest aspect.** "We have SLOs so
  we're Operational overall" ignores the Measurement gap.
- **Treating the model as a scorecard, not a planning tool.** The output isn't
  a grade — it's the *one next action per aspect*.
- **No evidence.** Self-assessments without dated artifacts drift upward every
  revision.
- **Confusing Adoption with Reach.** Adoption is "teams using the paved road
  to the exclusion of alternatives." Reach is "teams we've heard of." The
  model asks for the former.
- **Scoring Investment on headcount alone.** Investment at *Scalable*
  implies a roadmap, product management, and an explicit funding model —
  not just more engineers.
- **Ignoring the composite score.** Leadership needs one number; give them the
  lowest-aspect number and explain the mismatches.

## 7. References

- CNCF TAG App Delivery, *Platform Engineering Maturity Model* —
  <https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/>
  (primary source; 4 levels × 5 aspects).
- CNCF TAG App Delivery, *Platforms* whitepaper —
  <https://tag-app-delivery.cncf.io/whitepapers/platforms/> — context for the
  "internal platform" definition.
- Skelton, M. & Pais, M. *Team Topologies*, IT Revolution, 2019 — "thinnest
  viable platform" framing supports the Investment aspect.
- NIST AI Risk Management Framework (AI RMF 1.0) —
  <https://www.nist.gov/itl/ai-risk-management-framework> — Measure function
  motivates the Measurement aspect for AI platforms.
