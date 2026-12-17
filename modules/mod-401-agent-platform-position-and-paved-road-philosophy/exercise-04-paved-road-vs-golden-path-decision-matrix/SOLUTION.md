# Exercise 04 — Paved-Road vs. Golden-Path Decision Matrix — Solution

## 1. Solution overview

The two terms are often used interchangeably but should not be:

- **Paved road** — a prescribed, supported path. Teams using it get the best
  support, best SLOs, best integrations. Leaving it is allowed but comes with
  explicit responsibilities (self-support, custom audit, etc.). Netflix
  popularized the phrase in internal engineering writing about reducing choice
  overload for product teams.
- **Golden path** — a recommended, documented sequence (usually tutorial-shaped)
  that gets a new team from zero to running on the platform. Spotify's Backstage
  documentation uses "golden path" in roughly this sense.

A paved road is a **policy** (what we support). A golden path is a **document**
(how to get on it). You can have many golden paths that all converge on the
same paved road.

The exercise asks the learner to produce a **decision matrix**: given a
capability in the agent platform, is it a paved road, a golden path, or
both? And what governance applies?

## 2. Worked answer

### 2.1 Definitions the matrix is built on

| Term | Shape | Enforcement | Owner |
|---|---|---|---|
| Paved road | Policy + tooling | Default-on; opting out requires an exception | Platform |
| Golden path | Tutorial + template | Opt-in; serves discoverability | Platform (authored) + Product (consumed) |
| Off-road | Anything else | Allowed with explicit responsibilities | Product team using it |

### 2.2 Decision matrix across agent-platform capabilities

| Capability | Paved road? | Golden path? | Why |
|---|---|---|---|
| Durable agent runtime | **Yes** — single managed runtime | **Yes** — `create agent` template points at it | Multi-tenant reliability is cheaper centralized; off-road runtimes break observability and incident response. |
| Model access | **Yes** — model gateway is the only sanctioned path | **Yes** — "call a model" tutorial | Central cost attribution, abuse controls, PII logging policy. |
| Tool access (MCP) | **Yes** — tools must be registered in the gateway | **Yes** — "register a tool" tutorial | Audit, OAuth 2.1, schema validation. |
| Code execution | **Yes** — managed sandbox | **Yes** — "run untrusted code" tutorial | Container-escape risk is specialist. |
| Observability (OTel) | **Yes** — OTel SDK with platform defaults | **Yes** — "add tracing to your agent" tutorial | Fleet-wide debuggability depends on shared conventions. |
| Evaluation harness | **Yes** (harness) + **No** (rubrics) | **Yes** — "add an eval suite" tutorial | Harness is reusable; what "good" means is product-specific. |
| Safety / guardrails policy packs | **Yes** (plane) + composable | **Yes** — "opt into a safety pack" tutorial | Policy library is shared; composition is per-agent. |
| Agent framework / library | **Paved road per language** (one supported SDK per language) | **Yes** — hello-world template | Avoid the Tower-of-Babel anti-pattern; constrain, don't diversify. |
| Prompt / rubric content | **No** | **Yes** — "write a system prompt" tutorial | Business logic is product-owned. |
| Retrieval index choice | Shared mechanism (Yes); index content (No) | **Yes** — "add a corpus" tutorial | Platform ships the primitive; teams bring data. |
| Experimental agent patterns (e.g., novel multi-agent topology) | **No** — off-road | Maybe (future) | Paving too early calcifies the wrong shape; incubate in product, graduate to paved once ≥3 teams converge. |

### 2.3 Governance per column

- **Paved road governance.** Deprecation notice ≥ 1 release cycle; migration
  SDK or codemod; weekly adoption dashboard; incident post-mortems that
  identify "paved road did not help" as a required finding category.
- **Golden-path governance.** Every tutorial is CI-executable; broken tutorials
  are a SEV-3; owners rotate per quarter.
- **Off-road governance.** Explicit exception form captures: team, duration,
  risk accepted, support burden (which the product team now owns), sunset
  date. Reviewed quarterly.

### 2.4 Graduation rules (how off-road becomes paved road)

A novel capability graduates from off-road → golden path → paved road when:

1. ≥3 product teams have converged on the same pattern.
2. A platform engineer can name the SLO the paved version will meet.
3. The incremental platform-team cost of operating it is funded (new budget
   line or deprecation of something else).
4. The exception population has a migration plan.

## 3. Implementation

Making the matrix something product teams actually navigate by:

1. **Publish the matrix in the internal developer portal.** Surface the §2.2
   matrix as a searchable page in Backstage (or the equivalent portal)
   alongside the capability catalog; each row deep-links to its SDK/API and
   its tutorial.
2. **Wire paved-road enforcement.** Where a row is "Paved road: Yes,"
   admission control (policy-as-code, CI gate, or portal scaffolding) is the
   default; off-road use requires a signed exception.
3. **CI-execute every golden path.** Each tutorial is a runnable example in
   a scheduled CI job; a broken tutorial pages the owning engineer at
   SEV-3.
4. **Stand up the exception form.** A lightweight form (ticket template or
   PR template) captures team, duration, risk accepted, support burden, and
   sunset date; expired exceptions are flagged weekly.
5. **Track graduation candidates.** A rolling list of off-road patterns and
   their adopting teams; when the §2.4 graduation rules trip (≥3 teams,
   named SLO, funded cost, migration plan), open a paving RFC.
6. **Review quarterly.** The matrix is a living document: every quarter
   check every paved row for continued ownership, every golden path for CI
   health, every off-road exception for expiry.

## 4. Validation steps

1. Walk every capability: is it classified as paved, golden path, off-road, or
   explicitly both?
2. For each "paved road" row, is there a named owner and a named deprecation
   policy?
3. For each "golden path" row, is the tutorial runnable in CI?
4. Is the off-road column non-empty? A platform that paves everything is
   over-prescriptive; a platform that paves nothing is a wiki.
5. Are the graduation rules concrete (numeric, not aspirational)?

## 5. Rubric / review checklist

| Criterion | 0 — missing | 1 — partial | 2 — strong |
|---|---|---|---|
| Term discipline | Uses terms interchangeably | Distinguishes once | Distinguishes consistently; policy vs. document framing explicit |
| Matrix coverage | <6 capabilities | 6–8 capabilities | 9+ capabilities incl. prompts, rubrics, frameworks, safety |
| Governance | Absent | Named for paved only | Named for paved, golden, off-road, with an exception form |
| Graduation rules | Absent | Narrative only | Numeric and gated (≥3 teams, named SLO, funded cost, migration plan) |
| Off-road handling | Treats off-road as failure | Allows off-road | Allows off-road with explicit responsibilities and sunset review |

Pass = ≥7/10 **and** no "Term discipline" or "Graduation rules" at 0.

## 6. Common mistakes

- **Equating the two terms.** If "paved road" and "golden path" mean the same
  thing in a submission, the matrix collapses and governance can't attach
  correctly.
- **Paving everything.** No off-road column signals the platform cannot
  absorb experiments; new patterns will be invented in silence.
- **Paving too early.** A pattern used by one team is not yet a paved road.
- **Golden paths that aren't runnable.** A tutorial not tested by CI is a
  future incident.
- **No exception form.** Without one, off-road use becomes shadow use.
- **No graduation rules.** Off-road patterns that help ≥3 teams but never
  graduate become permanent debt.
- **Treating the paved road as all-or-nothing.** Compose capabilities: a team
  can be on the paved runtime and off-road on the retrieval index for one
  specific experiment.

## 7. References

- CNCF TAG App Delivery, *Platform Engineering Maturity Model* —
  <https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/>
  — the *Adoption* aspect formalizes why paved-road usage (not just reach)
  matters.
- Skelton, M. & Pais, M. *Team Topologies*, IT Revolution, 2019 — "thinnest
  viable platform" supports the graduation rules in §2.4.
- Netflix Technology Blog — origin of "paved road" terminology as used for
  internal developer platforms.
- Spotify Engineering / Backstage docs — origin of "golden path" terminology
  as used in internal developer platforms.
- NIST AI Risk Management Framework (AI RMF 1.0) —
  <https://www.nist.gov/itl/ai-risk-management-framework> — Govern function
  supports paved-road governance.
