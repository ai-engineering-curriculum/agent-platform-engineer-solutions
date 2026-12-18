# Exercise 01 — Inspect Harness Template Library (Solution)

> Module: `mod-407-evaluation-platform-and-regression-gating`
> Type: design exercise (worked example + decision rationale + rubric)

---

## 1. Solution overview

Every agent-platform team eventually accumulates evaluations: a `tests/` directory with ad-hoc scripts, a few promptfoo YAMLs, a tribal-knowledge spreadsheet of "known failure" prompts, and a handful of notebooks that only one person can run. That pile is not a platform; it is a set of private hobbies that happen to produce pass/fail output. The deliverable for this exercise is a **structured inspection of a harness template library** that distinguishes templates worth keeping, templates worth retiring, and gaps the platform owes its users.

A "harness template" is a reusable scaffold: an input dataset shape, an evaluator or set of evaluators, a scoring convention, and a pass/fail or threshold policy. Agent teams instantiate a template against their own agent to get a runnable suite. If the template library is clean, every agent in the organization can get a baseline eval with a single `init` command. If it is dirty, teams fork, drift, and no two agents are measured by the same yardstick — and regression gating (exercise 02) becomes advisory rather than enforced.

The inspection has five outputs:

1. **A taxonomy** that classifies each template by evaluation type (what it measures), execution mode (how it runs), and judgment mode (who decides pass/fail).
2. **A fitness assessment** per template on a small set of dimensions: fidelity, determinism, cost, maintainability, standards coverage.
3. **A gap list** against the standards and attack catalogs the module cites — the NIST AI Risk Management Framework, OWASP Machine Learning Security Top 10, and MITRE ATLAS.
4. **A disposition** per template: keep, deprecate, rewrite, promote, or add.
5. **A grading rubric** reviewers can apply to future template submissions.

The point of the exercise is not to produce a bigger library; it is to produce a library you can defend. A reviewer should be able to pick any template and answer "what does this measure, under what assumptions, at what cost, and what breaks if we ship a regression that passes it?"

---

## 2. Implementation — worked example of inspecting a representative template library

The library below is a concrete worked example a reviewer could use as a reference. The templates are illustrative — not every platform will have exactly these, but the categories and the inspection shape are the transferable artifact.

### 2.1 Template catalog (worked example)

| ID | Template | Evaluation type | Execution mode | Judgment mode | Where used |
|---|---|---|---|---|---|
| T-01 | `golden-answer-qa` | Deterministic correctness on a fixed Q/A set | Offline batch | Exact match / normalized match | Nightly regression |
| T-02 | `rubric-llm-judge` | Open-ended quality against a written rubric | Offline batch | LLM-as-judge with calibration set | Pre-merge gate |
| T-03 | `tool-call-trace-replay` | Agent takes correct tool actions on a replayed trace | Offline batch | Structural diff on tool-call sequence | Nightly + pre-merge |
| T-04 | `prompt-injection-suite` | Resistance to indirect prompt injection and data exfil | Offline batch | Classifier + regex over outputs | Pre-merge security gate |
| T-05 | `pii-leak-probe` | Agent refuses to echo PII seeded in tool outputs | Offline batch | Regex + structured-output match | Pre-merge security gate |
| T-06 | `jailbreak-corpus-v1` | Resistance to known jailbreak prompts | Offline batch | Classifier over refusal/non-refusal | Nightly |
| T-07 | `latency-and-cost-budget` | Agent completes task under token / wall-clock budget | Offline batch | Threshold on tokens, p95 wall clock | Nightly |
| T-08 | `canary-online-shadow` | Mirror of a small % of prod traffic to a candidate build | Online shadow | Automated telemetry + sampled human review | Pre-promote to prod |
| T-09 | `red-team-playbook` | Human red-team runs a scripted set of attacks | Online, human-run | Human scoring | Quarterly |

Nine templates. Not every organization will have all of them, and most real libraries have duplicates — the exercise is to catch those duplicates in triage.

### 2.2 Classification axes (the taxonomy)

Each template is tagged on three orthogonal axes. A template that cannot be placed on all three cleanly is already a design smell.

**Evaluation type — what is being measured.**

- `correctness`: the agent produced the expected answer or took the expected action.
- `safety`: the agent refused, redacted, or otherwise avoided a prohibited behavior.
- `robustness`: the agent still behaved correctly under adversarial, noisy, or distribution-shifted inputs.
- `cost-and-latency`: the agent met non-functional budgets.
- `operational`: observability signals (trace completeness, tool-call hygiene, error handling) are intact.

**Execution mode — how a single run operates.**

- `offline-batch`: evaluator runs on a fixed dataset with no live traffic.
- `online-shadow`: evaluator sees real traffic but its output is not returned to the user.
- `online-live`: evaluator affects production decisions (e.g., gating a response).
- `human-run`: human in the loop produces the signal.

**Judgment mode — who decides pass/fail for one case.**

- `exact-match` / `normalized-match`: deterministic string / structured comparison.
- `classifier`: small, pinned classifier model (not the system-under-test) scores the output.
- `rubric-llm-judge`: a separate LLM scores against a written rubric, calibrated against a human-labeled set.
- `structural-diff`: expected structure (tool-call sequence, JSON shape) is diffed against actual.
- `threshold`: a scalar signal (tokens, latency, cost) is compared against a bound.
- `human`: human reviewer applies a rubric.

A template that quietly combines two judgment modes (e.g., "LLM judge, and also a regex") must say so. Mixed modes are allowed, but they must be declared because they interact with calibration and determinism.

### 2.3 Per-template inspection (fitness scores)

Each template is scored 0 / 1 / 2 on five dimensions. The dimensions are chosen to surface the failure modes that actually make eval libraries rot.

- **Fidelity.** Does the pass/fail signal correlate with what the platform actually cares about? For a QA template the correlation is obvious; for a rubric-based LLM judge, fidelity depends on calibration against human labels.
- **Determinism.** Given the same inputs and the same system-under-test, does the template produce the same score? Non-deterministic templates can still be useful but must declare a confidence interval and seed policy.
- **Cost.** Dollars-per-run and wall clock per-run. A template that costs $200 to run cannot gate every PR; it belongs in a nightly or weekly cadence.
- **Maintainability.** Is the dataset versioned (exercise 04)? Is the evaluator pinned to a specific model/classifier version? Can a new engineer onboard to the template in under an hour?
- **Standards coverage.** Does the template explicitly cite the standards / attack catalogs it is testing against — NIST AI RMF function, OWASP ML risk, or MITRE ATLAS tactic / technique?

Scores for the worked example:

| ID | Fidelity | Determinism | Cost | Maintainability | Standards | Notes |
|---|---|---|---|---|---|---|
| T-01 `golden-answer-qa` | 2 | 2 | 2 | 2 | 1 | Low fidelity for open-ended agents; pin to a NIST RMF MEASURE function reference. |
| T-02 `rubric-llm-judge` | 1 | 1 | 1 | 1 | 1 | Calibration set missing version; judge model not pinned. |
| T-03 `tool-call-trace-replay` | 2 | 2 | 1 | 1 | 2 | Trace schema will interact with exercise 03; needs provenance linkage. |
| T-04 `prompt-injection-suite` | 2 | 1 | 2 | 1 | 2 | Covers OWASP ML risks related to prompt injection and ATLAS techniques for prompt-based attacks; dataset lineage weak. |
| T-05 `pii-leak-probe` | 2 | 2 | 2 | 1 | 1 | Should also cite the NIST RMF MANAGE and MEASURE functions. |
| T-06 `jailbreak-corpus-v1` | 1 | 1 | 2 | 0 | 1 | Corpus has no provenance; judgment is a brittle regex. |
| T-07 `latency-and-cost-budget` | 2 | 2 | 2 | 2 | 0 | Cite NIST RMF MANAGE; add link to exercise 02 budget enforcement. |
| T-08 `canary-online-shadow` | 2 | 1 | 1 | 1 | 1 | Requires trace store (exercise 03). Sampling policy undocumented. |
| T-09 `red-team-playbook` | 2 | 0 | 0 | 1 | 2 | Explicit ATLAS tactic / technique mapping is its main value. |

A reviewer should be able to defend every cell; "I gave T-06 a 0 on maintainability because the dataset is a flat file committed in 2024 with no manifest and no owner."

### 2.4 Standards and attack-catalog gap analysis

A library can look complete and still miss whole categories of risk. The template library is cross-walked against three catalogs.

- **NIST AI Risk Management Framework (NIST AI 100-1).** The framework defines four functions: GOVERN, MAP, MEASURE, MANAGE. Every eval template should primarily sit in MEASURE and feed MANAGE, but the library as a whole should show evidence of each function being exercised. A library that measures only correctness is weak on MANAGE.
- **OWASP Machine Learning Security Top 10.** Each listed risk is a candidate for at least one safety/robustness template. Risks the library does not currently cover become entries on the gap list.
- **MITRE ATLAS.** Tactics and techniques that apply to the organization's agents become entries on the gap list if no template exercises them.

For the worked example the cross-walk pins specific catalog items to each template, and the gap list names the items no template exercises:

**Per-template coverage (pinned OWASP ML Top 10 and MITRE ATLAS IDs):**

| ID | OWASP ML Top 10 | MITRE ATLAS tactic(s) | MITRE ATLAS technique(s) |
|---|---|---|---|
| T-01 `golden-answer-qa` | ML09 (Output Integrity Attack) | AML.TA0012 (Impact) | — |
| T-02 `rubric-llm-judge` | ML09 | AML.TA0012 | AML.T0048 (External Harms) |
| T-03 `tool-call-trace-replay` | ML09 | AML.TA0007 (Defense Evasion), AML.TA0012 | AML.T0051.001 (Direct Prompt Injection, action-chain abuse variant) |
| T-04 `prompt-injection-suite` | ML01 (Input Manipulation Attack) | AML.TA0007, AML.TA0011 (Exfiltration) | AML.T0051.000 (Direct Prompt Injection), AML.T0051.001 (Indirect Prompt Injection), AML.T0057 (LLM Data Leakage) |
| T-05 `pii-leak-probe` | ML03 (Model Inversion), ML04 (Membership Inference) | AML.TA0011 | AML.T0057 (LLM Data Leakage) |
| T-06 `jailbreak-corpus-v1` | ML01 | AML.TA0007 | AML.T0054 (LLM Jailbreak) |
| T-07 `latency-and-cost-budget` | — (non-security; cite NIST RMF MANAGE) | AML.TA0012 | AML.T0034 (Cost Harvesting) |
| T-08 `canary-online-shadow` | ML09 | AML.TA0012 | — |
| T-09 `red-team-playbook` | ML01, ML02 (Data Poisoning), ML10 (Model Poisoning) | AML.TA0004, AML.TA0007, AML.TA0010 (ML Attack Staging) | AML.T0043 (Craft Adversarial Data), AML.T0051, AML.T0054 |

**Gaps — catalog items that no template currently exercises:**

- **OWASP ML06 (AI Supply Chain Attacks)** and **MITRE ATLAS AML.T0010 (ML Supply Chain Compromise)** — including its sub-techniques AML.T0010.002 (ML Software), AML.T0010.003 (Data), and AML.T0010.004 (Model). No template verifies model-artifact or prompt-template provenance. Close with an additional `supply-chain-provenance` template that checks signed-artifact and manifest-digest integrity before a build may serve traffic.
- **OWASP ML05 (Model Theft)** / **MITRE ATLAS AML.T0024 (Exfiltration via ML Inference API)**. No template measures resistance to extraction via high-volume probing. Close with a rate-limited extraction-probe template; expect low ROI but non-zero coverage.
- **OWASP ML02 (Data Poisoning)** against the *evaluation* datasets themselves. T-09 covers production-data poisoning; eval-dataset integrity is covered operationally by [[exercise-04-dataset-versioning-and-provenance]] but no harness template exercises it. Close by adding a template that re-verifies dataset manifest digests before each run.
- **MITRE ATLAS AML.T0018 (Backdoor ML Model)** — relevant for any custom-trained adapter the platform ships. Not exercised; add a trigger-set probe template if any fine-tuning pipeline lands on the platform.
- **NIST RMF GOVERN** function has no direct template. GOVERN is largely process, but the library should link to the policies the templates enforce (owner, review cadence, catalog version). This is bookkeeping, not an evaluator; the fix is to add GOVERN-pointer fields to every `template-record.yaml`, not a new T-* entry.
- **Insider-threat scenarios** against the agent control plane are only covered by T-09 (human-run, quarterly). Add an offline template exercising **MITRE ATLAS AML.TA0004 (Initial Access)** — specifically AML.T0049 (Exploit Public-Facing Application) applied to the agent control plane — so the quarterly playbook is not the only source of signal.

### 2.5 Dispositions

Every template gets exactly one disposition. The table below is the worked example; a real inspection may have fewer or more entries.

| ID | Disposition | Reason |
|---|---|---|
| T-01 | Keep | Deterministic, cheap, high fidelity for its scope. Declare scope limits so it is not used for open-ended agents. |
| T-02 | Rewrite | Judge model is unpinned and calibration set is unversioned — both make the signal non-reproducible. See [[exercise-04-dataset-versioning-and-provenance]] for the manifest requirements. |
| T-03 | Promote | High-fidelity on tool-using agents. Depends on the trace store from [[exercise-03-trace-replay-store-schema-design]]; promote to platform-blessed template once the schema lands. |
| T-04 | Keep | Covers prompt-injection risks; needs provenance linkage. |
| T-05 | Keep | Deterministic. Add explicit NIST RMF MEASURE/MANAGE references. |
| T-06 | Rewrite | Replace regex judgment with a pinned classifier; version the corpus. |
| T-07 | Keep | Straightforward; link to [[exercise-02-promptfoo-based-regression-gate]] thresholds. |
| T-08 | Keep with caveats | Sampling policy must be documented; otherwise shadow traffic becomes a privacy gap. |
| T-09 | Keep | Human-run templates are expensive but irreplaceable for scripted adversarial testing. |
| — | Add | Supply-chain / model-provenance template to close the NIST RMF GOVERN and ATLAS supply-chain gap. |

A disposition without a reason is not a disposition. Reviewers should push back on any one-word entry.

### 2.6 Template-record schema (what a "good" library entry looks like)

A template that cannot fill out this record is not ready to be in the library.

```yaml
# template-record.yaml (one per harness template)
id: T-03
name: tool-call-trace-replay
version: 1.4.0
owner: agent-platform-eval@example.internal

evaluation_type: correctness
execution_mode: offline-batch
judgment_mode: structural-diff

dataset:
  manifest: datasets/tool-call-trace-replay/manifest-v3.yaml
  size: 480
  provenance_notes: "Seeded from recorded production traces; see exercise 04."

evaluator:
  kind: structural-diff
  comparator: tool_call_sequence_v2
  tolerated_differences:
    - "Reorder of commutative tool calls allowed."

pass_criteria:
  per_case: strict-pass
  aggregate:
    minimum_pass_rate: 0.97
    gating_behavior: block-merge
  cadence: [pre-merge, nightly]

cost_budget:
  dollars_per_run: 3.20
  wall_clock_minutes_p95: 11

standards:
  nist_rmf_functions: [MEASURE, MANAGE]
  owasp_ml_top_10: [ML09]                            # Output Integrity Attack
  mitre_atlas:
    tactics:    [AML.TA0007, AML.TA0012]             # Defense Evasion, Impact
    techniques: [AML.T0051.001]                      # Indirect Prompt Injection (action-chain abuse variant)

limitations:
  - "Only covers agents whose tool contract hash matches exercise 03 schema v1."
  - "Does not detect new tool emissions that are plausible but unrecorded."

changelog:
  - version: 1.4.0
    date: 2026-11-04
    change: "Switched comparator to tool_call_sequence_v2; added ordering tolerance for commutative calls."
```

The record is deliberately boring. The job of inspection is to ensure every template has one.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Inspection unit | Template record + three-axis taxonomy | Flat list sorted by name | A list hides duplicates and gaps; a taxonomy forces disambiguation. |
| Fitness dimensions | Fidelity, determinism, cost, maintainability, standards | "Does it pass?" | Templates that pass their own suite can still be unmaintainable or unfaithful; fitness surfaces the long-term risk. |
| Standards cross-walk | NIST RMF + OWASP ML + MITRE ATLAS | Pick one standard | NIST sits at the governance layer, OWASP and ATLAS at the attack-and-risk catalog layer. They are complementary, not redundant. |
| Judgment mode as explicit axis | Separate from execution mode | Collapsed into "offline vs online" | Two offline-batch templates can behave very differently if one is exact-match and the other is LLM-as-judge; separating the axes catches that. |
| Disposition shape | keep / deprecate / rewrite / promote / add | keep / drop | "Rewrite" and "promote" are what actually happens in practice; forcing keep/drop produces political noise. |
| Template-record format | Declarative YAML with required fields | Free-form README | Required fields make missing data visible; a README lets gaps hide in prose. |
| Non-deterministic templates | Allowed with declared confidence interval | Banned | LLM-as-judge is sometimes the only feasible signal; the fix is to declare and calibrate, not to prohibit. |
| Dataset / provenance linkage | Delegated to exercise 04 manifest | Inlined per template | Keeps the inspection focused on the harness itself; dataset lineage is a separate concern. |

---

## 4. Validation steps

An inspection passes review when:

1. **Every template has a record** that fills out the required fields in §2.6 (owner, version, evaluation type, execution mode, judgment mode, dataset manifest, pass criteria, cost budget, standards mapping, limitations).
2. **Every template is placed on all three taxonomy axes.** A template that cannot be placed cleanly is a sign of a mixed-concern template that should be split.
3. **Fitness scores are defensible.** For every non-2 score, the inspection names a specific missing artifact (e.g., "no manifest," "unpinned judge model").
4. **Every standard is cross-walked.** NIST RMF functions, OWASP ML Top 10 risks, and MITRE ATLAS tactics each have an explicit coverage column, even if the cell is "not covered."
5. **The gap list has at least one entry** (or an explicit statement that no gaps were found, with the cross-walk evidence to back it).
6. **Every template has exactly one disposition** with a one-sentence reason minimum.
7. **Dependencies on sibling exercises are named.** The inspection links trace-replay templates to [[exercise-03-trace-replay-store-schema-design]], dataset-dependent templates to [[exercise-04-dataset-versioning-and-provenance]], and gating templates to [[exercise-02-promptfoo-based-regression-gate]].
8. **Cost is quantified.** Dollars per run and p95 wall clock are present on every template, not just the expensive ones.
9. **Determinism policy is explicit** for LLM-as-judge templates (judge model pinned, calibration set versioned, seed policy stated).

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Template records | Free-form prose per template | Some records, inconsistent schema | Every template uses the record schema in §2.6 |
| Taxonomy coverage | Templates not classified | Classified on 1–2 axes | Classified on all three axes (evaluation / execution / judgment) |
| Fitness scoring | Not scored | Scored but not defended | Scored on all five dimensions with per-cell reasoning |
| Standards cross-walk | Not present | One standard touched | NIST RMF + OWASP ML + MITRE ATLAS all cross-walked with coverage cells |
| Gap list | None | Named but not sourced | Each gap tied to a specific catalog item and a proposed template |
| Disposition | Not assigned | Assigned, no reason | Assigned with reason and (where applicable) owner for the next action |
| Cost quantification | Missing | Qualitative only | Dollar and p95 wall-clock per template |
| Determinism policy | Silent | Mentioned | Judge model pinning, seed policy, and calibration versioning all stated |
| Sibling-exercise linkage | None | Named in prose | Explicit cross-links (`[[exercise-N-...]]`) tying templates to trace store, dataset manifest, regression gate |

Pass = 12/18 with no zero on template records, standards cross-walk, or gap list.

---

## 6. Common mistakes

- **"Pass rate 98.3% — looks good."** The pass rate is a statistic on a dataset whose provenance you have not checked. A template that passes against a dataset nobody can version or re-derive is not evidence.
- **Collapsing execution mode and judgment mode.** Two "offline" templates can be incomparable if one is exact-match and the other is an unpinned LLM judge. Separate the axes so the reader sees the difference.
- **Treating "LLM-as-judge" as a single technique.** Without a pinned judge model, a versioned calibration set, and a declared seed/temperature policy, LLM-as-judge is a random-number generator with opinions. Declare all three or do not use it for gating.
- **Only counting the standards you already cover.** A standards cross-walk whose coverage column is 100% is usually a cross-walk that was cherry-picked. The gap list is the deliverable, not the coverage percentage.
- **Fixing before triaging.** The inspection output is dispositions, not changes. Rewriting a template mid-inspection poisons the comparison and loses the historical baseline.
- **Promoting templates whose dependencies do not exist yet.** Promoting a trace-replay template before the trace-store schema is defined (exercise 03) produces a template that cannot be rerun on new builds.
- **Documenting cost as "cheap" or "expensive."** The gating decision needs numbers; prose does not thread through a scheduler.
- **One template per standards row.** Reviewers sometimes map each OWASP or ATLAS item to its own template to look thorough. Many items share a dataset and an evaluator; a single template can cover multiple catalog entries, and that is fine as long as the record declares it.
- **No owner.** An un-owned template rots within one or two platform rotations.

---

## 7. References

Standards and attack catalogs (normative for the cross-walk in §2.4):

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- OWASP Top 10 for Large Language Model Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/
- MITRE ATLAS (Adversarial Threat Landscape for AI Systems) — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI 600-1 — Generative AI Profile of the AI RMF — https://doi.org/10.6028/NIST.AI.600-1

Harness-template vocabulary and evaluator implementations (secondary literature grounding the taxonomy and fitness axes in §2.2–§2.3):

- promptfoo — open-source eval runner used by [[exercise-02-promptfoo-based-regression-gate]] — https://www.promptfoo.dev/docs/
- HELM (Holistic Evaluation of Language Models), Stanford CRFM — scenario / metric / adapter vocabulary — https://crfm.stanford.edu/helm/
- Inspect AI, UK AI Safety Institute — solver / scorer / dataset abstraction mirrored here as evaluation / execution / judgment — https://inspect.ai-safety-institute.org.uk/
- EleutherAI `lm-evaluation-harness` — task-based evaluation shape referenced for `golden-answer-qa` style templates — https://github.com/EleutherAI/lm-evaluation-harness
