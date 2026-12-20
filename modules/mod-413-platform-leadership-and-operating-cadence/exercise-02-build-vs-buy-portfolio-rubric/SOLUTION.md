# Exercise 02 — Build-vs-Buy Portfolio Rubric (Solution)

> Module: `mod-413-platform-leadership-and-operating-cadence`
> Type: design exercise (worked rubric + portfolio worked examples + decision rationale + rubric)

---

## 1. Solution overview

Build-vs-buy decisions on an agent platform are not a sequence of independent
one-offs. They form a **portfolio** whose shape determines the platform's
operating cost, risk posture, and strategic surface. A build-vs-buy rubric
applied row-by-row without portfolio awareness produces the common failure mode:
every capability looks "unique enough to build," the team's integration
surface explodes, and nothing is funded to maintain.

This exercise asks the learner to produce a **portfolio-level rubric**: a
scoring instrument that is consistent across capabilities, surfaces the
non-obvious costs of "buy" (lock-in, data boundary, supply-chain risk) and of
"build" (recurring maintenance, oncall absorption, talent concentration),
distinguishes four decisions (not two), and declares the operating cadence that
revisits the decision when the ground shifts.

The rubric is explicit about AI-platform-specific stakes. Buying a safety plane
means trusting a vendor's evasion test discipline for techniques enumerated in
**MITRE ATLAS** and **OWASP LLM Top 10 / ML Top 10**. Buying a model gateway
means accepting a vendor's rate-limiting behaviour under shared load. Building
either means owning the detection coverage SLO and the oncall rotation forever.
These are not dimensions the generic "SaaS vs. in-house" rubrics capture.

Four sibling exercises interlock: [[exercise-01-platform-roadmap-authored-against-stream-teams]]
is what delivers each decision into committed work; this rubric is the
*scoring* step upstream of that commitment. [[exercise-03-cross-team-incident-command-playbook]]
is what the platform team absorbs on-call when a row scores `BUILD`.
[[exercise-04-platform-adoption-scorecard]] is how the scored decision is
validated in the market of stream teams a quarter later.

---

## 2. Worked implementation

### 2.1 Four decisions, not two

The first discipline the rubric imposes is a four-way decision space. Framing
every capability as "build or buy" collapses two important middle options.

| Decision | Shape | Platform team owns | Vendor owns |
|---|---|---|---|
| **BUILD** | Internal service, our codebase | Everything (design, code, operate, evolve) | Nothing |
| **BUY** | Vendor product, we are a tenant | Integration, configuration, exit plan | Design, code, operate, evolve |
| **ASSEMBLE** | Open-source components + glue we own | Selection, integration, upgrade cadence, operate | Upstream project owns code; we own the deployment |
| **PARTNER** | Joint build with a peer track or sister org | Our half + joint governance | Their half + joint governance |

A portfolio with everything in `BUILD` is a team that will fail on maintenance
capacity. A portfolio with everything in `BUY` is a team that has outsourced
its differentiators. The healthy shape is mixed, and the rubric's job is to
make the mix observable.

### 2.2 The rubric — seven scored dimensions

Each dimension is scored for each capability on the same 0–3 scale. Scores are
evidence-backed, not opinions; the "evidence" column on the row is mandatory.

| Dimension | 0 | 1 | 2 | 3 | Favours |
|---|---|---|---|---|---|
| **D-1 Strategic differentiation** — does this capability differentiate our platform or is it a commodity we happen to need? | Pure commodity | Mostly commodity | Differentiator for ≥1 tenant class | Core differentiator across portfolio | High → BUILD; low → BUY/ASSEMBLE |
| **D-2 Total cost of ownership (3-year horizon)** — includes engineers, oncall, infra, licences | Build-TCO << Buy-TCO | Build-TCO < Buy-TCO | Build-TCO ≈ Buy-TCO | Build-TCO >> Buy-TCO | High → BUY; low → BUILD |
| **D-3 Data boundary / compliance** — does the capability see tenant data that cannot cross our boundary? | No tenant data | Metadata only | Tenant data but not regulated | Tenant data under regulatory boundary (PII, PHI, export-controlled) | High → BUILD or self-hosted ASSEMBLE |
| **D-4 Vendor risk** — maturity, concentration, lock-in posture of available vendors | One mature vendor; low lock-in | Two or more mature vendors; medium lock-in | Mature vendors but switching cost high | No mature vendor or switching cost prohibitive | High → BUILD or ASSEMBLE |
| **D-5 Rate of change in the underlying technology** — how fast is the state of the art moving? | Stable for ≥3 years | Minor annual releases | Major releases per year | Material changes quarterly or faster | Low → BUILD; high → BUY (so the vendor absorbs the drift) |
| **D-6 Oncall / operations surface** — how much oncall capacity does owning this capability absorb? | Near-zero | Business hours only | 24/7 but low-volume | 24/7 high-volume, cross-plane | High → BUY or ASSEMBLE |
| **D-7 Talent availability** — can we hire or retain the engineers needed? | Ample, generalist | Available with effort | Scarce specialists | No one on market | Favourable → BUILD; unfavourable → BUY |

The dimensions do not combine into a single arithmetic score. Instead they
feed a **decision matrix** (§2.3) that respects their asymmetries: a 0 on
D-3 cannot be outweighed by a 3 on D-2, because data boundary is non-negotiable.

### 2.3 Decision matrix

The matrix encodes the common asymmetries explicitly.

| Condition on scored row | Decision candidate |
|---|---|
| D-3 ≥ 3 (regulated data boundary) | `BUILD` or self-hosted `ASSEMBLE` only. No `BUY`. |
| D-1 = 3 (core differentiator) | `BUILD` or `PARTNER`. No `BUY`. |
| D-4 = 3 (no mature vendor) and D-7 ≤ 1 (no talent) | Defer; revisit in next quarter. Document as off-road exception until defer condition clears. |
| D-5 ≥ 2 (fast tech drift) and D-1 ≤ 1 (commodity) | `BUY`. Let the vendor absorb the drift tax. |
| D-6 = 3 (heavy 24/7) and (D-1 ≤ 1 OR D-2 ≥ 2) | `BUY` or `ASSEMBLE`. Reserve `BUILD` for differentiators worth the oncall. |
| D-2 = 0 (cheap to build) and D-1 ≥ 2 | `BUILD`. |
| None of the above binding | Score the sum; `BUILD` if ≥ 14/21, otherwise `ASSEMBLE` default. |

The matrix is biased toward `ASSEMBLE` as the default for ambiguous rows.
Pure `BUILD` is reserved for capabilities that are either cheap or
differentiating; pure `BUY` is reserved for commodities under a fast
technology drift or heavy operations surface. The rubric's purpose is to
force the evidence onto the table, not to automate the call.

### 2.4 The row template — one capability, one page

```yaml
# portfolio-row.yaml
id: PRT-2026-008
capability: "LLM-based prompt-injection classifier"
owner_track: "safety-plane"
current_state: "built in-house 2024-Q4; one FTE maintains"
scores:
  D-1: 3     # Differentiator — detection coverage is a platform promise
  D-2: 2     # Vendor pricing comparable; our TCO grew post-launch
  D-3: 3     # Classifier sees raw tenant prompts
  D-4: 2     # Two vendors viable, switching cost high (rule-set format)
  D-5: 3     # OWASP LLM01 / MITRE ATLAS corpus churns quarterly
  D-6: 3     # 24/7 hot path, part of safety-plane SLA
  D-7: 1     # Available with effort; small guild
decision: "BUILD"      # D-3=3 and D-1=3 preclude BUY
rationale:
  - "D-3 regulated prompt data crosses the classifier; buy would require exporting prompts"
  - "D-1 detection coverage is a safety-plane differentiator ([[exercise-01-safety-plane-architecture-and-sla]])"
  - "D-5 fast-drift favours buy — mitigated by keeping classifier plug-architecture and adopting vendor rules as data"
evidence:
  - "Vendor eval 2025-Q3 vs. our pinned corpus: delta +2% recall, -1% precision"
  - "Legal boundary memo 2025-Q2: prompt export to vendor is a Schedule B item"
  - "Oncall load 2025-H2: 0.4 FTE amortised on safety-plane rotation"
exit_plan:               # mandatory; see §2.5
  reversibility: "medium"
  dry_run_cadence: "annual"
  switching_estimate: "6 weeks eng + 2 weeks compliance review"
revisit_trigger:
  - "D-5 stabilises (no OWASP LLM01 top-10 reshuffle for 12 months)"
  - "Vendor on-premise option appears that satisfies D-3"
  - "Our pinned-corpus recall falls below vendor eval"
```

### 2.5 Exit plans are mandatory — including for BUILD

Every row carries an exit plan. The bias is to treat `BUILD` as reversible and
`BUY` as locked-in, which is backwards: `BUILD` rows accumulate internal
coupling that makes retirement politically hard; `BUY` rows accumulate
integration coupling that makes switching technically hard. The exit plan
captures both.

| Decision | Exit plan content |
|---|---|
| `BUILD` | What capability would we buy if we retired this? Which vendor is the warm backup? What API shape must we preserve to keep that option? Who owns the annual "could we retire this?" review? |
| `BUY` | What is the switching cost estimate (eng weeks + data migration)? Is there a dry-run import to a second vendor? What contract clauses protect against vendor exit, price change, SLA degradation? What is the declared re-tender cadence? |
| `ASSEMBLE` | What is the upgrade cadence of the upstream? Who is the named internal contributor so we can influence the project? What is the fork plan if upstream stalls? |
| `PARTNER` | What is the exit protocol (joint retro + split-the-asset agreement)? Who owns the joint RACI? What happens on org change at the partner? |

A row without an exit plan is a row that will be renegotiated at the worst
moment — during an incident, a budget cut, or a partner reorg.

### 2.6 The portfolio view — shape at a glance

Rows aggregate into a portfolio dashboard. The point is not a vanity count but
to catch portfolio-level failure modes early.

| Metric | What it tells you | Unhealthy shape |
|---|---|---|
| **Decision mix** (BUILD / BUY / ASSEMBLE / PARTNER percentages) | Is the team overcommitted on BUILD? | ≥ 70% BUILD across the portfolio |
| **Capability ownership concentration** | How many capabilities depend on the same small guild? | ≥ 3 BUILD capabilities with the same single-point owner |
| **Vendor concentration** | How many critical BUY rows go to one vendor? | ≥ 3 critical BUY rows on one vendor |
| **Exit-plan freshness** | Oldest exit plan's age | ≥ 1 row with an exit plan older than 24 months |
| **Dry-run compliance** | % rows whose exit plan has been exercised in the last 18 months | < 50% |
| **D-3 coverage** | % regulated-data rows with their decision justified against D-3 | < 100% |
| **Deferred-row pile-up** | Count of rows in defer state | > 15% of portfolio |

These metrics surface the common portfolio pathologies directly: BUILD
monoculture, bus-factor concentration, vendor concentration, exit plans that
exist on paper only.

### 2.7 Operating cadence

| Cadence | Who | What |
|---|---|---|
| **Per roadmap item** | Platform PM + capability owner | Score a new row; decide `BUILD`/`BUY`/`ASSEMBLE`/`PARTNER`; publish rationale |
| **Quarterly** | Platform leadership | Portfolio dashboard review; recent decisions in retrospect; deferred-row review |
| **Semi-annual** | Platform leadership + Procurement + Security + Legal | BUY rows: contract renewal pipeline; exit-plan freshness audit; vendor concentration |
| **Annual** | Platform leadership + VP engineering / CTO | BUILD-row "could we retire this?" review; portfolio mix target for the next year |
| **Trigger-based** | Capability owner | Revisit on named trigger (price change, vendor exit, D-5 drift, incident finding) |

The revisit trigger is the discipline that keeps a two-year-old decision from
becoming a self-perpetuating fact of life. Every row names its triggers; when
one fires, the row re-enters scoring.

### 2.8 Worked portfolio — five rows for review

| Capability | D-1 | D-2 | D-3 | D-4 | D-5 | D-6 | D-7 | Sum | Binding rule | Decision |
|---|---|---|---|---|---|---|---|---|---|---|
| Model gateway (routing, quota, cost) | 3 | 2 | 2 | 2 | 2 | 3 | 1 | 15 | D-1=3 | `BUILD` |
| OTel GenAI span exporter | 0 | 0 | 0 | 0 | 2 | 1 | 2 | 5 | D-5≥2 & D-1≤1 | `BUY` (adopt upstream SDK) |
| Managed vector store | 1 | 3 | 3 | 1 | 2 | 2 | 2 | 14 | D-3=3 | `ASSEMBLE` (self-hosted OSS) |
| Policy-as-code engine | 1 | 3 | 2 | 1 | 1 | 2 | 1 | 11 | D-6=3 & D-1≤1 → `BUY`; but D-4≤1 | `BUY` (OSS with vendor support) |
| LLM-based prompt-injection classifier | 3 | 2 | 3 | 2 | 3 | 3 | 1 | 17 | D-3=3 and D-1=3 | `BUILD` |

The portfolio shape across these five rows is `BUILD×2`, `BUY×2`, `ASSEMBLE×1` —
a shape that looks healthy on the dashboard: no BUILD monoculture, no single
vendor concentration, D-3 rows are all either BUILD or self-hosted ASSEMBLE.

### 2.9 Non-goals — what the rubric deliberately is not

- **Not a vendor eval scorecard.** The rubric decides *whether* to buy;
  vendor selection runs under a separate scorecard once `BUY` is the
  decision.
- **Not a procurement checklist.** Procurement, contracting, and legal review
  are downstream of the decision; the rubric is upstream.
- **Not an ROI calculator.** Row D-2 absorbs cost intuition, but no single
  number drives the decision. The matrix's asymmetries exist precisely to
  prevent "cheap to buy" from overriding "regulated data boundary."
- **Not a one-shot decision.** Every row has revisit triggers and a cadence.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Four decisions instead of two | BUILD / BUY / ASSEMBLE / PARTNER | BUILD / BUY | The middle two options are where most portfolios actually live; collapsing them hides the real choice. |
| Seven dimensions with evidence | Scored matrix | "Make-or-buy ROI" single number | Single numbers are unfalsifiable. Explicit dimensions force the evidence onto the table. |
| D-3 (data boundary) as veto | D-3=3 precludes BUY | Weighted sum where D-3 can be outweighed | Regulatory data boundary is not a trade-off; it is a hard rule. |
| D-1 (differentiation) as veto on commoditisation | D-1=3 precludes BUY | Sum-based | Outsourcing a differentiator is strategic self-harm; the matrix forbids it structurally. |
| Fast-drift favours BUY | D-5≥2 and D-1≤1 → BUY | Build everything in-house | Keeping pace with OWASP LLM01 / ML Top 10 / MITRE ATLAS corpus churn is expensive; vendors amortise it across their customer base. |
| ASSEMBLE as default | Ambiguous rows default to ASSEMBLE | Defaulting to BUILD or BUY | ASSEMBLE preserves option value — can be pulled in to BUILD or pushed out to BUY later with lower cost than reversing a BUILD or BUY commitment. |
| Mandatory exit plan even for BUILD | Reversibility treated symmetrically | Exit plan only on BUY | BUILD rows are harder to retire than most teams expect. Naming the retirement plan at scoring time is the only way the team believes retirement is possible. |
| Portfolio dashboard | Aggregate metrics with unhealthy-shape heuristics | Just a list of rows | The single-row view misses BUILD monoculture, bus-factor, vendor concentration. The portfolio view is where those surface. |
| Revisit triggers per row | Named triggers + cadence | Review all rows annually | Annual reviews miss the moment the trigger fires. Named triggers put the responsibility on the capability owner. |
| Dry-run compliance metric | Exit plans must be exercised | Exit plans on paper | Un-exercised exit plans fail when needed. Dry runs are the credibility test. |
| Scoring is upstream of roadmap | Rubric feeds [[exercise-01-platform-roadmap-authored-against-stream-teams]] | Rubric embedded in roadmap | The rubric is a portfolio artifact; the roadmap is a delivery artifact. Separating them keeps portfolio consistency visible without clogging the roadmap. |
| Compliance / security / procurement partners in the cadence | Semi-annual joint review | Platform team decides alone | BUY rows are governance-heavy; adequately-staffed semi-annual reviews prevent surprises at renewal. |

---

## 4. Validation steps

A portfolio rubric artifact passes review when:

1. **The four decisions (BUILD / BUY / ASSEMBLE / PARTNER) are declared.**
   A binary rubric fails at the structural level.
2. **Every dimension has observable, evidence-backed scoring criteria.**
   A dimension described only as "high / medium / low" is a dimension that
   will be scored politically.
3. **D-3 (data boundary) and D-1 (differentiation) are declared as
   vetoes**, not weighted inputs. A rubric that lets a cheap vendor beat a
   regulatory boundary is broken.
4. **Every row carries the full score across all seven dimensions.**
   Partial scoring means the missing dimensions default to the scorer's
   preference.
5. **Every row carries an exit plan**, including `BUILD` rows.
6. **Every row names its revisit triggers.** Rows without triggers become
   permanent regardless of ground truth change.
7. **A portfolio dashboard surfaces the aggregate shape**, including BUILD
   monoculture, bus-factor concentration, vendor concentration, D-3
   coverage, and exit-plan freshness.
8. **A multi-tier operating cadence is declared**, including trigger-based
   revisit.
9. **Non-goals are declared** — the rubric is not a vendor scorecard, not
   a procurement checklist, not an ROI calculator.
10. **Cross-exercise linkage is explicit.** The rubric feeds
    [[exercise-01-platform-roadmap-authored-against-stream-teams]] and is
    validated downstream by
    [[exercise-04-platform-adoption-scorecard]].

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Decision space | BUILD/BUY only | Three decisions | Four: BUILD / BUY / ASSEMBLE / PARTNER |
| Scoring dimensions | ≤ 3 | 4–6 | Seven incl. data boundary, vendor risk, tech drift, oncall surface, talent |
| Asymmetries encoded | Weighted sum only | Partial (D-3 veto) | D-3 + D-1 both act as vetoes; matrix encodes other asymmetries |
| Row template | Freeform | Partial | Full YAML incl. scores, rationale, evidence, exit plan, revisit triggers |
| Exit plans | Absent | BUY only | Mandatory for all four decisions |
| Portfolio view | No aggregate | Count only | Dashboard with decision mix, concentration, exit-plan freshness, D-3 coverage |
| Operating cadence | Annual only | Quarterly + annual | Per-item + quarterly + semi-annual + annual + trigger-based |
| Revisit discipline | None | Named cadence | Per-row named triggers in addition to cadence |
| Partner integration | Platform team alone | Procurement at renewal | Security + Legal + Procurement in semi-annual |
| Non-goals declared | None | Mentioned | Explicit: not vendor eval, not procurement, not ROI, not one-shot |

Pass = 14/20 with no zero on Decision space, Asymmetries encoded, or
Exit plans.

---

## 6. Common mistakes

- **Collapsing to BUILD-vs-BUY.** The middle options (ASSEMBLE, PARTNER)
  are where most sane decisions live. Collapsing to two values biases the
  rubric toward poles.
- **Weighted-sum matrices.** A pure weighted sum lets a cheap-to-buy score
  override a regulated data boundary. Hard rules on D-1 and D-3 exist to
  prevent this.
- **Build-everywhere bias.** Engineering teams default to "we can build
  that." The ASSEMBLE default on ambiguous rows is the structural
  counter.
- **No exit plan for BUILD.** BUILD rows are harder to retire than most
  teams expect; the political cost is real. Naming the retirement plan at
  scoring time is the only way the team believes retirement is possible.
- **Exit plans on paper only.** Un-exercised exit plans fail when needed.
  The dry-run compliance metric exists to force the plans into exercise.
- **No portfolio view.** Row-by-row scoring misses the aggregate
  pathologies — BUILD monoculture, vendor concentration, bus-factor.
- **No revisit triggers.** A two-year-old decision persists as a fact of
  life unless the row names what would make us re-score.
- **D-5 (tech drift) under-weighted for AI capabilities.** Prompt-injection
  detection, model-gateway ergonomics, and eval harnesses churn on
  quarter-scale timescales. A rubric blind to D-5 will BUILD capabilities
  that cannot keep up.
- **Talking BUY when the data boundary says BUILD.** This is the single
  most common failure. D-3 is a veto on BUY precisely because the business
  pressure to buy a classifier and ship prompts to a vendor is immense.
- **No partner-track cadence.** BUY rows have renewal pipelines, exit
  dependencies, and compliance obligations; a cadence that excludes
  procurement / legal / security produces surprises at renewal.
- **Scoring in private.** Scores invisible to stream teams invite
  re-litigation. Publish the rubric and the scores.
- **One number per capability.** "ROI 2.3x" is not a decision; seven
  scored dimensions with evidence are.

---

## 7. References

Normative and governance frameworks:

- NIST AI Risk Management Framework (AI 100-1) — GOVERN function (policy,
  accountability, workforce) and MAP function (operational context,
  third-party risk) — https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI 600-1 — Generative AI Profile — including considerations for
  third-party data and models — https://doi.org/10.6028/NIST.AI.600-1
- NIST SP 800-161r1 — *Cybersecurity Supply Chain Risk Management
  Practices for Systems and Organizations* — informs vendor-risk (D-4) —
  https://csrc.nist.gov/publications/detail/sp/800-161/rev-1/final
- OWASP Top 10 for Large Language Model Applications —
  https://owasp.org/www-project-top-10-for-large-language-model-applications/
  — motivates D-5 (fast drift) for safety classifiers.
- OWASP Machine Learning Security Top 10 —
  https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/ — the adversarial corpus whose
  churn drives D-5 for safety classifiers.

Platform-engineering and operating frameworks:

- CNCF TAG App Delivery — *Platform Engineering Maturity Model* —
  https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/
  — adoption, interfaces, operations, measurement aspects.
- Skelton, M. & Pais, M. *Team Topologies*, IT Revolution, 2019 —
  "thinnest viable platform" argument used in §2.3 defaulting to
  ASSEMBLE for ambiguous rows.
- Google SRE — *Site Reliability Engineering*, Chapter 30 (Communications
  and Collaboration in SRE) — informs partner-track cadence —
  https://sre.google/sre-book/communications-and-collaboration/

Cross-exercise references in this solutions repo:

- [[exercise-01-platform-roadmap-authored-against-stream-teams]] —
  consumes each rubric decision as a scored roadmap row.
- [[exercise-04-paved-road-vs-golden-path-decision-matrix]] — paved-road
  position of a capability constrains its build-vs-buy shape.
- [[exercise-01-safety-plane-architecture-and-sla]] — the differentiation
  argument on safety-plane rows is grounded in this SLA contract.
- [[exercise-04-platform-adoption-scorecard]] — validates each scored
  decision downstream.
- [[exercise-03-cross-team-incident-command-playbook]] — the oncall
  surface a `BUILD` decision commits to absorbing.
