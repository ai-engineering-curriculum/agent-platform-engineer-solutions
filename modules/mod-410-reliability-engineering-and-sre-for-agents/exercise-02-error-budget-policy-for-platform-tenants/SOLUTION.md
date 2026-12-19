# Exercise 02 — Error-Budget Policy for Platform Tenants (Solution)

> Module: `mod-410-reliability-engineering-and-sre-for-agents`
> Type: design exercise (worked policy + decision rationale + rubric)

---

## 1. Solution overview

An SLO catalogue ([[exercise-01-sli-and-slo-catalog-for-agent-workloads]]) describes what "working" looks like. An **error-budget policy** describes what happens when "working" stops being true. The policy is the contract that turns a number on a dashboard into a decision: who has to stop shipping features, who has to add tests, who has to escalate, who has to pay. Without a written policy, teams relitigate the same argument every outage.

The platform runs multiple tenants on shared infrastructure. A single-tenant error budget is a well-studied problem (the Google SRE Workbook devotes a chapter to it); a *multi-tenant* error budget is not. The core difficulty is that tenants cause each other's incidents (one tenant's runaway loop starves another), and that platform-wide actions (freeze, rollback) punish tenants that had nothing to do with the breach. The policy has to:

- Allocate the platform-wide error budget across tenants in a way that is defensible and auditable.
- Distinguish **tenant-caused** budget burn (the tenant's own agent regressed) from **platform-caused** burn (the platform's substrate failed the tenant) from **neighbor-caused** burn (another tenant's behavior degraded this tenant's service).
- Specify **tiered consequences** — the action for 25% budget burn is different from the action for 100% burn, and different again for 200% overburn (debt).
- Specify **actions that are actually enforceable** — admission control, rollout gating, freeze — rather than abstract ones like "slow down."
- Protect reliability work from being traded off against itself: the response to a burned budget cannot be "reduce the SLO."

The deliverable is a policy document with (a) the budget-allocation model, (b) a burn-rate ladder with concrete consequences, (c) a tenant/platform/neighbor fault-attribution rule, (d) a dispute and exception procedure, and (e) a reporting cadence. It does *not* re-specify SLIs (that belongs to exercise 01) and it does *not* implement enforcement (that belongs to the control plane and [[exercise-04-cost-aware-concurrency-and-admission-control]]).

---

## 2. Worked implementation — the policy

### 2.1 Policy scope and definitions

- **Error budget** for a given SLO over a reporting window = `(1 - SLO) × eligible_events_in_window`. For a 99.9% availability SLO over 30 days with 10M eligible requests, the error budget is 10,000 bad events.
- **Burn** = bad events observed in the window so far.
- **Burn rate** = burn as a multiple of linear consumption. 1× means the budget is on track to be exactly exhausted at the end of the window; 10× means it is being consumed ten times faster than that. (SRE Workbook, Chapter 5.)
- **Tenant** = a billing and policy boundary; a tenant can host multiple agents.
- **Platform-caused** burn: the substrate itself failed (runtime, gateway, policy engine, etc.).
- **Tenant-caused** burn: the tenant's own agent, prompt, or configuration caused the failure (bad deploy, logic bug, runaway loop).
- **Neighbor-caused** burn: another tenant's workload caused this tenant's degradation (noisy neighbor, shared-quota starvation).

Policy coverage: all SLIs in [[exercise-01-sli-and-slo-catalog-for-agent-workloads]] with a paging or SLO-reporting-input consequence class. Dashboard-only SLIs are not under this policy (they are informative, not contractual).

### 2.2 Budget-allocation model

Each SLO has a platform-wide budget — one budget per SLO per the reporting window the catalogue declares for that SLO, **not** a hard-coded 30-day window. Most catalogue SLOs use a 30-day rolling window; some use shorter ones because the failure mode exhausts tenant capacity faster than a monthly accounting period can absorb. The canonical example is E-02 (runaway-session rate), whose 24-hour rolling window is exercised in walkthrough 1 below — replacing it with a 30-day window would permit roughly 30× the runaway events at constant traffic before budget exhaustion, which defeats the whole point of the shorter window. The ladder shape in §2.4 is the same for every SLO; what changes with the catalogue window is the absolute budget size and the long/short alerting windows derived from it. That platform-wide budget is then allocated:

| Allocation | Share | Purpose |
|---|---|---|
| Reserved — platform reliability | 30% | Absorbs platform-caused burn before it is charged to any tenant. This bucket protects tenants from being penalized for the platform's failures. |
| Reserved — chaos drills and intentional degradation | 5% | Pre-approved burn for chaos drills ([[exercise-03-chaos-drill-matrix-and-scorecard]]) and planned maintenance. Keeps intentional work from looking like incidents. |
| Allocated to tenants | 65% | Distributed to tenants per the tenant-share formula below. |

The platform-reserved 30% is *not* a cap on platform-caused failures (the platform cannot refuse to be accountable past that number); it is a **first charge** that absorbs platform-caused burn before any tenant's allocation is touched. If platform-reserved is exhausted, further platform-caused burn becomes a platform-wide policy event (see §2.4 Level 4) rather than being charged to tenants.

Tenant share (for the 65% allocated bucket) is a weighted function of **declared share × actual share × tier**:

```
tenant_share = (declared_share × tier_weight) / sum(declared_share × tier_weight)
tenant_budget_quota = allocated_bucket × tenant_share
```

where:

- **declared_share** is the share the tenant committed to in onboarding (e.g., "we will run up to 2M sessions/month"). It caps the tenant's allocation claim.
- **tier_weight** encodes the tier the tenant purchased (e.g., `platinum=3, gold=2, silver=1`). Tiers are a product decision, not a policy one; the policy only guarantees that the tier weights are applied consistently.
- **actual share** is used only when declared share is unused by multiple tenants simultaneously; the policy allows temporary overdraft against another tenant's unused declared share (see §2.5).

A per-tenant budget is not spent against until fault is attributed (see §2.3).

### 2.3 Fault attribution

Every failed event is tagged with a **fault class**. The tag is produced at the time the event is recorded — not at postmortem — using a decision procedure encoded in telemetry:

| Fault class | Rule (simplified) | Charged to |
|---|---|---|
| `platform` | Error class is in the platform-owned set (5xx from runtime API, gateway unavailable, policy engine failure, trace emit failure, durable-execution divergence) | Platform-reserved bucket first, then platform-wide debt |
| `tenant` | Error correlated with a specific tenant change (deploy within the last T minutes, prompt change, agent config change) *and* the error stays localized to that tenant's traffic | Tenant's allocation |
| `neighbor` | Error on tenant A whose causal chain traces to tenant B's abnormal consumption (e.g., quota starvation, noisy-neighbor latency) | Platform-reserved (because the platform's isolation failed) + a `neighbor-incident` record against tenant B |
| `shared-dep` | Error from a third-party upstream (model provider, vendor tool) not covered by a route-level SLA | Platform-reserved; policy entry on the provider; routed to the relevant model-gateway policy ([[exercise-01-routing-and-fallback-policy-for-tool-loops]]) |
| `chaos` | Error produced during a pre-registered drill window | Chaos-reserved |
| `planned` | Error produced during a pre-announced maintenance window | Chaos-reserved |
| `unknown` | None of the above | Platform-reserved while investigating; reassigned on postmortem close |

The attribution rule must be **mechanical and cheap**. A rule that requires human adjudication per event cannot scale, and will produce inconsistent attribution across incidents. Human review happens only for the `unknown` bucket at postmortem close.

Two anti-abuse rules:

- **No retroactive reclassification without owner sign-off.** Once an event is attributed, changing its class requires sign-off from both the platform SRE lead and the affected tenant's owner. Attribution is an audit trail, not a draft.
- **"Tenant-caused" requires evidence.** A tenant cannot be charged for `tenant` burn without a traceable causal signal (recent deploy, flagged prompt change, policy violation). In the absence of evidence, the class is `unknown` (which charges the platform-reserved bucket), not `tenant`.

### 2.4 Burn-rate ladder with consequences

The policy specifies four burn-rate levels. Each level has a **detection rule**, a **named consequence**, and a **release valve**. The ladder is ordered from least to most severe; consequences are cumulative (level 3 includes level 2 includes level 1).

Detection uses the multi-window multi-burn-rate pattern from the SRE Workbook (Chapter 5): each long window is **paired with a short confirmation window** at the same burn-rate threshold — typically 1/12 of the long window's length (e.g., 5 min paired with 1 h; 30 min paired with 6 h). An alert — and the corresponding policy level — only fires when **both** windows are above threshold, and clears when **either** drops below. The short-window pair is what prevents a transient outage from keeping Level 2's deploy restrictions in force for hours after burn has actually stopped; without it, an OR of two long-window rates can continue enforcing deploy restrictions long past recovery despite no ongoing burn. The specific windows and thresholds come from exercise 01's catalogue and scale with each SLO's reporting window per §2.2.

#### Level 1 — Advisory (budget intact, burn healthy)

- **Trigger:** Any single-window burn rate ≥ 1× sustained for ≥ 6 hours, or ≥ 50% of the per-SLO budget consumed before day 15 of the reporting window.
- **Consequence:** Ticket to the tenant and/or platform SRE depending on fault class. No action on deploys. Dashboard flag.
- **Why:** Early signal; keeps the budget conversation above water before it becomes a crisis.
- **Release valve:** Burn rate returns to ≤ 1× for 24 hours.

#### Level 2 — Elevated burn

- **Trigger (illustrated for a 30-day SLO):** `(1h ≥ 14.4× AND 5m ≥ 14.4×)` **OR** `(6h ≥ 6× AND 30m ≥ 6×)`. Each long window is gated by a short confirmation window at the same burn-rate threshold; the alert — and this level's deploy restrictions — clears as soon as the short window drops below threshold (typically within the short window's length after burn stops), preventing an hours-long freeze tail after a transient outage has already recovered. The quoted rates correspond to consuming 2% and 5% of a 30-day budget in the long windows. **For SLOs with a shorter catalogue reporting window** (e.g., E-02 at 24 h), the long/short window pair and burn-rate thresholds are scaled to that window per §2.2 — the ladder shape is unchanged; only the arithmetic shifts.
- **Consequence:**
  - Page the on-call for the responsible owner (platform SRE or tenant SRE per fault class).
  - **Non-safety deploys for the responsible owner require peer review from an SRE.** Safety-plane and regression-gate deploys ([[exercise-02-promptfoo-based-regression-gate]]) continue.
  - Tenant-caused Level 2: the tenant is on a **soft freeze** — their canary tier cannot ship new agent configurations without SRE sign-off.
  - Platform-caused Level 2: platform-wide feature deploys to the responsible subsystem are frozen; only reliability and reverts proceed.
- **Release valve:** Burn rate returns to ≤ 3× for the window and the responsible postmortem has a filed draft.

#### Level 3 — Budget exhausted

- **Trigger:** Cumulative burn ≥ 100% of per-SLO budget for the reporting window, attributed to the responsible owner.
- **Consequence:**
  - All of Level 2.
  - **Hard freeze on non-safety, non-reliability deploys** for the responsible owner for the remainder of the reporting window or until the breach is repaired (see repair rule below).
  - **Reliability work becomes highest-priority** for the responsible owner. "Highest priority" is operationalized: no new feature work, no refactors, no cleanups that do not demonstrably contribute to reliability. The responsible owner's team allocates ≥ 50% of capacity to reliability for at least two weeks.
  - For tenant-caused Level 3, the tenant is placed on **enforced admission-control stricter settings** (reduced concurrency ceiling, reduced per-session token budget) until repair criteria are met. The exact settings are specified in [[exercise-04-cost-aware-concurrency-and-admission-control]].
  - For platform-caused Level 3, the platform must notify all affected tenants in writing within 4 business hours and must publish a public (to-tenants) incident and remediation plan within 5 business days.
- **Repair rule:** Freeze lifts when (a) the responsible owner files a postmortem with named corrective actions and dated owners, (b) a change is landed that would have prevented the primary cause, and (c) the SRE lead signs off. Freeze does *not* lift simply because the reporting window rolls over.

#### Level 4 — Debt

- **Trigger:** Cumulative burn ≥ 200% of per-SLO budget (debt) or two consecutive reporting windows at Level 3.
- **Consequence:**
  - All of Level 3.
  - For tenant-caused: tenant moved to **remediation plan** jointly signed by platform and tenant leadership. If declared share is persistently unused because of repeated freezes, declared share is reviewed at renewal. The platform does not unilaterally reduce an SLO as a response.
  - For platform-caused: formal review by the platform leadership body; publicly (to tenants) acknowledged with a committed remediation plan whose status is reported at the regular tenant operating review.
  - **The SLO itself is not relaxed as a response to Level 4.** Relaxing an SLO because the budget was burned destroys the budget's purpose. Any proposed SLO change goes through the regular SLO-review process and must be justified on the merits (user behavior, product scope change), not on current burn.

### 2.5 Temporary overdraft against unused declared share

A tenant whose declared share exceeds its actual use has unused budget. The policy allows **temporary overdraft** across tenant boundaries, with hard limits:

- Any tenant may overdraft up to 20% of its own quota from the platform-wide unused pool.
- Overdraft is a **loan** — repaid at the next window by reducing the overdrafting tenant's quota proportionally, unless the debt is explicitly waived by the platform SRE lead.
- Overdraft is **suspended** for any tenant at Level 3 or Level 4.
- Overdraft **cannot be used to avoid Level 3**. A tenant at Level 2 that would otherwise reach Level 3 cannot pull from the pool to prevent the transition. The policy explicitly states this because the natural gaming move is "pull from pool to stay out of Level 3."

Without overdraft, budgets become political; with uncapped overdraft, they become meaningless. 20% is illustrative and should be tuned against observed utilization.

### 2.6 Dispute and exception procedure

Two mechanisms:

- **Dispute** — the responsible owner disagrees with the attribution. Filed within 7 days of the event. Reviewed jointly by platform SRE and tenant representative. Outcome: attribution upheld, attribution changed, or event classified `unknown` (charged to platform-reserved) pending further evidence. Burn-rate levels do **not** pause during a dispute; a level that would trigger triggers.
- **Exception** — the responsible owner requests permission to deploy during a freeze. Granted only for (a) safety fixes, (b) reliability fixes, (c) rollback of the change that caused the burn, (d) time-critical regulatory work. Exception requires written SRE lead approval and is logged.

Exceptions are rare. Teams that exceed a small rolling threshold of exceptions are themselves subject to policy review.

### 2.7 Reporting cadence

- **Weekly** — automated burn and classification report per SLO per tenant. Delivered to tenant SRE / platform SRE.
- **Monthly** — reporting-window close. Each SLO's final burn and classification published. Any Level 3 or Level 4 event reviewed with its postmortem in the operating review.
- **Quarterly** — SLO review. SLOs may be tightened; relaxation requires a product/user justification, not a policy convenience.

### 2.8 Example walkthroughs

Three worked examples make the policy concrete.

**Example 1 — Tenant deploys a runaway-loop regression.** A tenant deploys a prompt change at 14:00. Within 20 minutes, E-02 (runaway-session rate — **24-hour reporting window**, per the catalogue) crosses its Level 2 long-window burn-rate threshold with the paired short-window confirmation also tripped (the thresholds for E-02 scale to its 24-hour window per §2.2, so the specific burn multiple differs from the 30-day numbers quoted in §2.4). Attribution engine tags the events `tenant` (deploy within T=1h; errors isolated to this tenant). Level 2 fires:
- Tenant's on-call is paged.
- Soft freeze on canary configuration changes for this tenant.
- The incident playbook in [[exercise-04-incident-playbook-for-runaway-agent-loop]] is engaged.
If the tenant reverts quickly and total burn stays below 100% of the E-02 budget, no Level 3. The weekly report notes the event.

**Example 2 — Platform-caused control-plane outage.** A deploy to the runtime API introduces a 5xx spike. A-01 burn hits 14.4× on the 1h window. Attribution tags `platform` (5xx class owned by platform). Platform-reserved bucket absorbs the burn. Level 2 fires on the platform SRE side only; no tenant freeze. If the bucket is exhausted and total burn crosses 100%, Level 3 fires platform-wide — all non-safety deploys to the runtime API are frozen, and every affected tenant is notified in writing.

**Example 3 — Noisy neighbor.** Tenant A's spike in tool calls starves tenant B's model-gateway quota. C-01 (model route availability) degrades for tenant B. Attribution: `neighbor` (A caused B's degradation; platform isolation failed). Burn charged to platform-reserved, with a `neighbor-incident` record against A. If `neighbor-incident` accumulates against A beyond a declared threshold, A is treated as `tenant`-caused for that threshold's worth of burn — accumulating neighbor incidents is itself a tenant failure (misconfigured concurrency, non-conformant workload shape).

### 2.9 Standards cross-walk

| Standard | Function / clause | Where in the policy |
|---|---|---|
| NIST AI RMF | GOVERN 1.2 (policies and processes) | The policy document itself, dispute/exception procedures (§2.6) |
| NIST AI RMF | GOVERN 2.1 (roles, responsibilities, accountability) | Fault attribution owner assignment (§2.3), consequence owners (§2.4) |
| NIST AI RMF | MANAGE 1.1 (AI risks ranked and documented) | Burn-rate ladder (§2.4) |
| NIST AI RMF | MANAGE 4.1 (ongoing monitoring) | Reporting cadence (§2.7) |
| OWASP Top 10 for LLM Applications | LLM10 Unbounded Consumption | Admission-control actions at Level 3 for runaway-caused burn |
| OWASP ML Security Top 10 | ML09 Output Integrity Attack | Correctness SLO breaches drive the same ladder; freeze gates further regressions |
| MITRE ATLAS | AML.T0034 Cost Harvesting | Runaway and cost SLIs drive the ladder; admission control is the enforcement surface |

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Allocation model | Reserved platform + reserved chaos + tenant-weighted | Equal split per tenant | Platform-caused burn must not punish tenants; chaos work must not look like incidents. |
| Tenant share weighting | declared × tier | Actual share only | Actual-share-only lets small tenants starve; declared share makes the commitment auditable. |
| Fault attribution | Mechanical at event time | Case-by-case at postmortem | Case-by-case produces inconsistency and relitigation; a mechanical rule is auditable. |
| Default for ambiguous events | `unknown` → platform-reserved | `unknown` → tenant | Attribution without evidence is punishment; the platform eats ambiguous events until investigation. |
| Burn-rate ladder shape | 4 levels with cumulative consequences | Single threshold ("budget exhausted") | Single-threshold triggers after the damage; the ladder lets action start at Level 1. |
| Response to Level 3 | Hard freeze + reliability allocation | Relax SLO | Relaxing the SLO destroys the budget's purpose; freeze is how the SRE book specifies this. |
| Overdraft | Capped loans from unused pool | Uncapped overdraft | Uncapped overdraft makes budgets fictional; no overdraft makes them political. |
| Overdraft at Level 2→3 | Not allowed to prevent the transition | Allowed | Allowing it lets Level 3 be gamed. |
| Dispute procedure | Review joint; level does not pause | Pause level during dispute | Pausing during dispute incentivizes disputes as a stalling tactic. |
| SLO relaxation path | Separate process, not a response to burn | Negotiated at breach | Negotiating under duress produces bad SLOs. |

---

## 4. Validation steps

A policy passes review when:

1. **Every SLO with a paging consequence is covered.** The policy lists the SLOs it governs (cross-referenced with [[exercise-01-sli-and-slo-catalog-for-agent-workloads]]).
2. **Allocation model is complete.** Platform-reserved, chaos-reserved, and tenant-allocated shares are stated and sum to 100%.
3. **Fault attribution has an at-event-time rule** that does not require human judgment except for `unknown` resolution.
4. **Burn-rate ladder has at least three levels** with distinct, enforceable consequences at each level.
5. **"Freeze" is defined operationally.** The policy names what is frozen (deploys to responsible subsystem, tenant config changes) and what is exempt (safety, reliability, rollbacks).
6. **"Reliability priority" is operationalized.** A percentage of capacity, a time horizon, and a sign-off rule — not "we will prioritize reliability."
7. **Overdraft rules exist and are capped.** A policy with no overdraft rule produces political fights; a policy with uncapped overdraft produces fictional budgets.
8. **Dispute procedure exists** and does not pause the ladder.
9. **SLO relaxation is explicitly separate** from the breach response.
10. **Reporting cadence is specified** (weekly, monthly close, quarterly review).
11. **Three worked examples** exercise tenant-caused, platform-caused, and neighbor-caused paths.
12. **Standards cross-walk** to NIST RMF GOVERN / MANAGE functions and to OWASP LLM / MITRE ATLAS risks for consumption-driven breaches.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Allocation model | Flat or unspecified | Reserved buckets only | Reserved platform + reserved chaos + weighted tenant with formula |
| Fault attribution | Postmortem-only | Rule exists but ambiguous | Mechanical, at-event-time, with evidence requirement |
| Burn-rate ladder | 1 level | 2–3 levels, consequences weak | 4 levels with cumulative, enforceable consequences |
| Freeze definition | "No deploys" | Deploys listed | Deploys + exemptions + repair rule + lift criteria |
| Reliability-priority operationalization | "We'll prioritize" | Percentage, no time horizon | Percentage, duration, sign-off, measured |
| Overdraft rule | Absent | Allowed, uncapped | Capped, repayable, blocked at Level 3, cannot prevent level transition |
| Dispute and exception | Absent | Present, pauses ladder | Present, does not pause ladder, exception types enumerated |
| SLO relaxation rule | Response to burn | Separate but underspecified | Separate process, justified on merits, not duress |
| Reporting cadence | Not stated | Weekly only | Weekly + monthly close + quarterly review |
| Standards cross-walk | None | One standard | NIST RMF GOVERN/MANAGE + OWASP/ATLAS for consumption risks |
| Worked examples | None | One | Three covering tenant, platform, neighbor |

Pass = 14/22 with no zero on allocation, attribution, ladder, or freeze.

---

## 6. Common mistakes

- **One number ("99.9%") with no attached policy.** The number is an aspiration; the policy is what makes it a commitment. Budgets without consequences are decoration.
- **Attribution at postmortem instead of at event time.** Delayed attribution is renegotiated attribution. By the time a postmortem is written, memory and incentives have shifted; the mechanical rule at event time is the ground truth.
- **Charging ambiguous events to a tenant.** The tenant has less information than the platform about the platform's internals. The default for `unknown` must favor the platform absorbing cost, not the tenant.
- **No cap on overdraft.** Overdraft is useful (small tenants can occasionally burst), but uncapped overdraft makes budgets meaningless. Cap it and make it repayable.
- **Allowing overdraft to prevent a level transition.** The one case where the policy must say "no" — otherwise the game is to borrow at 99% and never trigger Level 3.
- **Relaxing the SLO as a response to breach.** The temptation is strong, especially after a long week. The SRE book's position — that SLOs change for product reasons, not breach reasons — is a load-bearing one.
- **Describing "freeze" as "slow down."** "Slow down" is not enforceable. Freeze means the deploy pipeline blocks changes from the responsible subsystem, the CI gate rejects them, and exceptions require written sign-off.
- **No noisy-neighbor accounting.** If neighbor-caused burn is silently lumped into platform-caused, tenants that repeatedly misbehave never see consequences and the platform's isolation never improves. Track it, and let it accrue to the misbehaving tenant past a threshold.
- **Weekly reports that nobody reads.** Reports that are never reviewed in a meeting are not reports; they are logs. The monthly close review is where the reports matter.
- **Policy with no written exception path.** Teams will create exceptions anyway, but they will do it in private. Making the path explicit forces it to be auditable.
- **Confusing "cost" with "budget."** Dollar cost and error budget are distinct. A tenant that stays inside its SLOs and inside its quota but spends a large amount of money is not in violation; that is a product and pricing conversation. Error budget is about reliability, not spend.
- **Treating platform-reserved as a cap on platform fault.** The 30% reserve is a *first charge*, not a liability ceiling. A platform that fails harder than its reserve still owes its tenants an incident and remediation plan.

---

## 7. References

Normative standards and frameworks:

- NIST AI Risk Management Framework (AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI 600-1 — Generative AI Profile of the AI RMF — https://doi.org/10.6028/NIST.AI.600-1
- OWASP Top 10 for Large Language Model Applications (LLM10 Unbounded Consumption in particular) — https://owasp.org/www-project-top-10-for-large-language-model-applications/
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS (AML.T0034 Cost Harvesting) — https://atlas.mitre.org/

SRE practice:

- "Site Reliability Engineering" (Beyer, Jones, Petoff, Murphy, eds.), Chapter 3 (Embracing Risk) and Chapter 4 (Service Level Objectives) — https://sre.google/sre-book/embracing-risk/ and https://sre.google/sre-book/service-level-objectives/
- "The Site Reliability Workbook," Chapters 2 (Implementing SLOs) and 5 (Alerting on SLOs) — https://sre.google/workbook/implementing-slos/ and https://sre.google/workbook/alerting-on-slos/
- Google SRE — Example Error Budget Policy — https://sre.google/workbook/error-budget-policy/
