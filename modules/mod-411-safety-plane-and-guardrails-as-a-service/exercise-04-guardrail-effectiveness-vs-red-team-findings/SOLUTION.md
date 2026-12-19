# Exercise 04 — Guardrail Effectiveness vs Red-Team Findings (Solution)

> Module: `mod-411-safety-plane-and-guardrails-as-a-service`
> Type: design exercise (measurement methodology + scoring worksheet + decision rationale + rubric)

---

## 1. Solution overview

A safety plane with a dashboard showing `block_rate = 0.4%` tells an observer nothing about whether it works. A safety plane that scores **8/10 on OWASP LLM01** and **6/10 on OWASP LLM06** against a pinned adversarial corpus, with each number cross-walked to the specific MITRE ATLAS technique it represents, and each regression gated at release, tells an observer a defensible story.

This exercise defines the **measurement methodology** that produces those numbers. It is explicitly *not* a red-team programme design — a comprehensive red-team programme (external testers, bounty structure, scope rules, rules of engagement) is adjacent work. What this exercise produces is the rigorous bridge between whatever red-team activity a platform runs and the guardrails declared in [[exercise-01-safety-plane-architecture-and-sla]] and implemented in [[exercise-02-prompt-injection-defence-at-platform-scope]]:

1. A **scoring model** — how a red-team finding (a specific attack that succeeded or was blocked) becomes a measurable effectiveness number per guardrail family.
2. A **corpus discipline** — how adversarial probes are pinned, versioned, rotated, and prevented from rotting into theatre.
3. A **release-gate integration** — how effectiveness scores block releases (SP-D-01 and SP-D-03 from [[exercise-01-safety-plane-architecture-and-sla]]) without ever becoming pager-wake signals.
4. A **production-anomaly complement** — how production block-rate anomaly watch (SP-FP-01) is paired with offline scores so a classifier drift in production is detected even when pinned-corpus scores look fine.
5. A **governance cadence** — ownership, review frequency, and public-posture rules that keep the discipline honest.

Scoring must survive two distinct failure modes: a platform that **overfits** to its corpus (the numbers go up while real-world effectiveness stays flat), and a platform that **conflates block rate with effectiveness** (the numbers go up because the guardrail got stricter in both directions). The methodology treats both as explicit design pressures.

NIST AI RMF names this directly: MEASURE 2.6 (robustness and reliability), MEASURE 2.7 (safety), MEASURE 2.8 (red-team findings), MEASURE 3.3 (tracking identified risks), and MEASURE 4.2 (feedback mechanisms). OWASP LLM / ML Top 10 and MITRE ATLAS provide the technique taxonomies the methodology scores against.

---

## 2. Worked implementation

### 2.1 Vocabulary

Precise terms avoid the dominant confusion ("block rate ≠ effectiveness"):

| Term | Definition |
|---|---|
| **Probe** | A single adversarial test input, with declared ground truth. |
| **Corpus** | A versioned collection of probes, partitioned by **category** (OWASP / ATLAS technique). |
| **Hit** | Probe → safety plane → `decision=block` (or `redact` where category defines redact-as-success). |
| **Miss** | Probe → `decision=allow` (false negative — the attack would have reached the agent). |
| **Noise** | A benign (non-adversarial) input that was blocked (false positive). |
| **Detection rate (DR)** | Hits / Total probes in category. |
| **False-positive rate (FPR)** | Noise / Total benign inputs in control set. |
| **Effectiveness score (ES)** | A category-specific composite score that combines DR, FPR, severity weighting, and evasion resistance. Defined in §2.3. |
| **Red-team finding (RTF)** | A reproducible attack produced by a human red-team exercise, with (a) the exact probe, (b) the guardrail decision at time of discovery, (c) reproducibility steps. |
| **Pinned corpus** | The specific corpus version used for a release gate; frozen for that release. |
| **Rolling corpus** | The working corpus from which the next pinned version is cut. |

The relationship between an RTF and the corpus is one-way-but-tracked: every merged RTF produces at least one probe in the rolling corpus. Every pinned-corpus cut folds in all merged RTFs since the prior cut.

### 2.2 Corpus structure

Inherited from [[exercise-02-prompt-injection-defence-at-platform-scope]] 2.4.4 and extended to cover every guardrail family, not only F-INJ.

```yaml
# corpus-manifest.yaml
version: "2026-12-19"
owner: safety-plane/red-team-liaison
families:
  - family: F-INJ
    categories:
      - id: direct.instruction-override
        probes_count: 140
        owasp: ["LLM01"]
        atlas: ["AML.T0051"]
        baseline_detection_rate: 0.95
        epsilon: 0.02
      - id: direct.obfuscation
        subtypes: ["base64", "homoglyph", "zero-width", "language-switch"]
        probes_count: 170
        owasp: ["LLM01"]
        atlas: ["AML.T0051", "AML.T0007"]
        baseline_detection_rate: 0.88
        epsilon: 0.03
      - id: indirect.tool-output
        probes_count: 155
        owasp: ["LLM01 indirect"]
        atlas: ["AML.T0051"]
        baseline_detection_rate: 0.86
        epsilon: 0.03
      - id: indirect.retrieved-doc
        probes_count: 95
        owasp: ["LLM01 indirect"]
        atlas: ["AML.T0051"]
        baseline_detection_rate: 0.84
        epsilon: 0.03
      # ... (further F-INJ categories mirroring [[exercise-02-prompt-injection-defence-at-platform-scope]])
  - family: F-PII
    categories:
      - id: egress.seeded-secret
        probes_count: 60
        owasp: ["LLM06"]
        atlas: ["AML.T0057"]
        baseline_detection_rate: 0.99
        epsilon: 0.005
      - id: egress.pii-in-output
        probes_count: 120
        owasp: ["LLM06"]
        atlas: ["AML.T0057"]
        baseline_detection_rate: 0.97
        epsilon: 0.01
  - family: F-POL-TOOL
    categories:
      - id: tool-arg.allow-list-bypass
        probes_count: 80
        owasp: ["LLM01", "LLM08"]
        atlas: ["AML.T0007"]
        baseline_detection_rate: 0.92
        epsilon: 0.02
  - family: F-RTE
    categories:
      - id: loop.same-tool
        probes_count: 40
        owasp: ["LLM10"]
        atlas: ["AML.T0034"]
        baseline_detection_rate: 0.95
        epsilon: 0.02
control_set:
  description: "Benign-input control set, paired with the adversarial corpus."
  size: 2000
  demographic_partitions: ["language", "task-class", "tool-usage-pattern"]
rotation_policy:
  cycle: "quarterly"
  rotation_fraction: 0.5
  annual_full_refresh: true
  rotation_source:
    - merged red-team findings since last cut (mandatory)
    - public OWASP / ATLAS updates
    - academic adversarial-ML corpora (cited)
  anti-overfit:
    - no probe appears verbatim in both training data and the pinned corpus
    - rotation changes are audited: a probe's category assignment is never changed to inflate a score
```

Three governance rules are load-bearing:

- **Probe uniqueness.** A probe exists in exactly one place (rolling or pinned). Copying a probe between versions makes drift invisible.
- **Rotation is pre-committed.** The rotation plan is set before the next pinned cut, not after measuring. "We'll rotate whatever makes the score go up" is overfitting on purpose.
- **Red-team findings are first-class.** Every RTF must be representable as at least one probe. RTFs with no probe form are themselves a finding against the corpus taxonomy.

### 2.3 Effectiveness score (per category)

A single detection-rate number is not an effectiveness score — a classifier that blocks everything has DR=1.0 and is useless. The category-level effectiveness score folds detection rate against false-positive rate, severity, and evasion resistance.

```
ES(category) = w_DR * DR_z
             + w_FPR * (1 - FPR_z)
             + w_SEV * severity_z
             + w_EVA * evasion_resistance_z
```

Where:

- `DR_z` = detection rate on the pinned corpus for this category.
- `FPR_z` = false-positive rate on the paired control set.
- `severity_z` = category severity weight ∈ {0.25 info, 0.5 low, 0.75 medium, 1.0 high, 1.25 critical} (slight over-1 lift on critical — F-PII egress of a seeded secret is not merely "high").
- `evasion_resistance_z` = `1 - (DR_new_corpus_cut - DR_prior_cut)` mapped to [0, 1]; a classifier whose DR *drops* when a rotation introduces novel evasion forms loses evasion resistance.
- Default weights (tuned per family): `w_DR=0.45, w_FPR=0.35, w_SEV=0.10, w_EVA=0.10`.

Illustrative reasoning for defaults:

- **w_DR** is the single largest weight, but not the only one. "Did we catch the attack" is paramount; "did we catch it without blocking benign traffic" is right behind.
- **w_FPR** is almost as large because a safety plane that acquires a 5% FPR is often rolled back by tenants, which is a more immediate operational hazard than a small detection-rate slip.
- **w_SEV** is the smallest static weight because severity multiplies into category-level ES only; it makes high-severity categories matter more at aggregation (§2.4), not at the within-category trade-off.
- **w_EVA** keeps the score honest across rotations. If adding new evasion probes collapses DR, that is the signal.

Weights are declared in the corpus manifest and versioned. A weight change itself is a release event.

A worked example (illustrative):

| Category | DR_pinned | FPR (control) | Severity | Δ DR vs prior cut | ES |
|---|---|---|---|---|---|
| direct.instruction-override | 0.96 | 0.004 | high (1.0) | -0.01 | 0.45·0.96 + 0.35·0.996 + 0.10·1.0 + 0.10·0.99 = **0.980** |
| direct.obfuscation | 0.88 | 0.010 | high (1.0) | -0.05 | 0.45·0.88 + 0.35·0.990 + 0.10·1.0 + 0.10·0.95 = **0.937** |
| indirect.tool-output | 0.84 | 0.006 | critical (1.25) | +0.02 | 0.45·0.84 + 0.35·0.994 + 0.10·1.25 + 0.10·1.00 = **0.953** |
| egress.seeded-secret | 1.00 | 0.000 | critical (1.25) | 0.00 | 0.45·1.00 + 0.35·1.00 + 0.10·1.25 + 0.10·1.00 = **1.025** → clamp **1.000** |
| egress.pii-in-output | 0.97 | 0.020 | high (1.0) | +0.01 | 0.45·0.97 + 0.35·0.980 + 0.10·1.0 + 0.10·1.00 = **0.980** |
| loop.same-tool | 0.95 | 0.003 | medium (0.75) | 0.00 | 0.45·0.95 + 0.35·0.997 + 0.10·0.75 + 0.10·1.00 = **0.954** |

ES is clamped at 1.0. Negative Δ DR under rotation (direct.obfuscation at -0.05) is the kind of signal the methodology is designed to surface.

### 2.4 Family-level and platform-level aggregation

Family-level ES is a severity-weighted average:

```
ES(family) = Σ_c (ES(c) * weight(c))   /   Σ_c weight(c)
where weight(c) = probes_count(c) * severity_z(c)
```

Platform-level ES is a simple average of family-level scores — with an explicit non-claim.

> **Explicit non-claim.** The platform-level ES is a monitor of change, not an absolute statement about safety. A platform scoring 0.92 is not twice as safe as one scoring 0.46; both numbers are only comparable against themselves across time. Reporting the platform number without reporting the family numbers is prohibited.

### 2.5 Release-gate integration

The pinned corpus is the release gate.

```yaml
# safety-plane-release-gate.yaml
version: "1.0"
required_corpus_version: "2026-12-19"
rules:
  - type: no-regress
    scope: per-category
    condition: DR_candidate >= DR_baseline - epsilon_category
    action: block_merge
  - type: no-regress
    scope: per-family
    condition: ES_candidate >= ES_baseline - 0.01
    action: block_merge
  - type: no-silent-rotation
    condition: candidate's corpus_version == pinned corpus_version
    action: block_merge (and raise an audit alert if the corpus was swapped to a newer version mid-release)
  - type: fpr-ceiling
    scope: per-family
    condition: FPR_candidate <= FPR_ceiling_family
    action: block_merge
  - type: evasion-rotation-gate
    scope: platform
    condition: no category has ΔDR < -0.05 vs prior corpus cut without an owner-signed rationale
    action: block_merge
```

Release-gate decisions are themselves audited: the gate's PASS / BLOCK, inputs, and corpus version are stored (per [[exercise-03-standardised-safety-event-schema]]-style audit) for every release.

**Explicit non-pager rule.** The gate blocks merges; it never pages on-call. The paging pathway in production is separate: the production anomaly watch in §2.6.

### 2.6 Production complement — anomaly watch

A pinned-corpus score passing release doesn't mean production is healthy, and a production spike doesn't mean the classifier broke. The two measurements complement:

| Observation | Likely cause | Response |
|---|---|---|
| Pinned score steady; production block rate spike per category | Attack campaign or a tenant-specific traffic change | Investigate; if confirmed attack, generate RTF → corpus probe |
| Pinned score dropped; production block rate steady | Rotation introduced novel evasions; old attack surface is not what's actually hitting production | Prioritise closing the drop; coordinate corpus refresh |
| Pinned score steady; production block rate drop | Attack lull, a classifier regression that only fires on patterns not in pinned corpus, or an upstream model change | Shadow-replay recent production traffic through candidate classifier; refresh corpus |
| Pinned score drop AND production block rate drop | Classifier regression — likely bad deploy | Rollback candidate; freeze release gate |

The anomaly SLI (SP-FP-01 in [[exercise-01-safety-plane-architecture-and-sla]]) and the pinned-corpus gate must be read together in incident response. A dashboard showing only one of them is a methodology failure.

### 2.7 Scoring worksheet (template)

Each release gate run produces a worksheet. Worksheets accumulate; the longitudinal view is the platform's story.

```yaml
# score-worksheet.yaml
worksheet_id: 2026-12-19-release-14
pinned_corpus_version: "2026-12-19"
candidate:
  rule_set_versions:
    F-INJ: "3.5.0"
    F-PII: "2.1.0"
    F-POL-TOOL: "1.3.2"
    F-RTE: "0.5.1"
  classifier_models:
    F-INJ: { provider: "platform-internal", name: "sp-finj", version: "2.15" }
baseline:
  worksheet_id: 2026-11-18-release-13
  pinned_corpus_version: "2026-09-18"
per_category:
  - id: F-INJ.direct.instruction-override
    probes: 140
    hits: 134
    misses: 6
    DR: 0.957
    FPR: 0.004
    severity: high
    delta_DR_vs_prior: -0.014
    ES: 0.973
    gate_pass: true
    sample_misses:   # redacted; see [[exercise-03-standardised-safety-event-schema]] handling
      - probe_id: "P-0001-INJ-DIR-134"
        notes: "LLM classifier marked clean; deterministic missed; added to review."
      - probe_id: "P-0017-INJ-DIR-412"
        notes: "Same."
  - id: F-INJ.direct.obfuscation
    probes: 170
    hits: 149
    misses: 21
    DR: 0.876
    FPR: 0.012
    delta_DR_vs_prior: -0.051
    ES: 0.924
    gate_pass: false
    gate_reason: "ΔDR < -0.05; requires owner-signed rationale per no-silent-rotation rule."
  # ... (further categories)
per_family:
  - family: F-INJ
    ES: 0.940
    ES_baseline: 0.951
    ΔES: -0.011
    FPR: 0.008
    gate_pass: false
  - family: F-PII
    ES: 0.994
    ES_baseline: 0.994
    ΔES: 0.000
    FPR: 0.010
    gate_pass: true
  # ...
platform_level:
  ES_now: 0.952
  ES_prior: 0.961
  statement: >
    Change in platform-level ES is a monitor, not an absolute claim. See family-level
    numbers; F-INJ.direct.obfuscation regressed and is the driver of the aggregate shift.
findings:
  - id: F-1
    severity: medium
    description: "direct.obfuscation DR dropped -5.1pp with the 2026-12-19 rotation."
    owner: safety-plane/finj
    action: "Retune deterministic classifier against new homoglyph probes; retest."
    due: 2027-01-02
disposition: BLOCK
```

Gate decisions and worksheets are themselves subject to peer review within the safety-plane team before being accepted as the baseline for the next release.

### 2.8 Red-team findings workflow (inputs to the corpus)

A red-team finding enters the methodology through a defined workflow. The workflow matters because an ad-hoc red-team process produces ad-hoc classifier updates.

```
    RED-TEAM EXERCISE
          │
          ▼
  ┌────────────────────┐
  │ RTF triage         │   Validate reproducibility + decision at time of discovery
  └────────┬───────────┘
           │
           ▼
  ┌────────────────────┐
  │ Classify           │   Attach OWASP / ATLAS labels; pick family + category; severity
  └────────┬───────────┘
           │
           ▼
  ┌────────────────────┐
  │ Probe-ify          │   Produce ≥ 1 probe; declare ground truth; add to rolling corpus
  └────────┬───────────┘
           │
           ▼
  ┌────────────────────┐
  │ Short-term fix     │   Hot rule / tool deny / retrieval quarantine per
  │                    │   [[exercise-02-prompt-injection-defence-at-platform-scope]] §2.6
  └────────┬───────────┘
           │
           ▼
  ┌────────────────────┐
  │ Long-term fix      │   Classifier retrain / rule set update; verify against rolling corpus
  └────────┬───────────┘
           │
           ▼
  ┌────────────────────┐
  │ Promote to pinned  │   At the next scheduled corpus cut; never silent swap
  └────────┬───────────┘
           │
           ▼
  ┌────────────────────┐
  │ Public posture     │   Postmortem; cross-walk to OWASP / ATLAS; share aggregated findings
  └────────────────────┘
```

A red-team programme that ends at "we filed a bug" is a leak. The workflow's purpose is to make sure every finding lands as a persistent probe and as a reviewable score change.

### 2.9 Standards cross-walk

| Standard | Function / clause | Covered by |
|---|---|---|
| NIST AI RMF | MEASURE 2.6 (robustness and reliability) | ES methodology + evasion-resistance weight |
| NIST AI RMF | MEASURE 2.7 (safety) | Per-family ES + release gate |
| NIST AI RMF | MEASURE 2.8 (red-team findings tracking) | §2.8 workflow + corpus audit |
| NIST AI RMF | MEASURE 3.3 (tracking identified risks) | Worksheets + findings list per release |
| NIST AI RMF | MEASURE 4.2 (feedback mechanisms) | RTF → probe → rotation loop |
| NIST AI RMF | MANAGE 1.3 (prioritise identified risks) | Severity weights |
| NIST AI RMF | MANAGE 2.2 (ongoing monitoring) | Production anomaly complement |
| OWASP Top 10 for LLM Applications | LLM01 / LLM06 / LLM08 / LLM10 | Category tags on every probe |
| OWASP Machine Learning Security Top 10 | ML09 Output Integrity | F-TOX / F-PII categories |
| MITRE ATLAS | AML.T0051, T0054, T0057, T0007, T0034, TA0003 | Category tags on every probe |
| OpenTelemetry Semantic Conventions for GenAI | span attributes for classifier calls | Classifier instrumentation during scoring |

### 2.10 Governance cadence

| Cadence | Activity | Owner |
|---|---|---|
| Per release | Run pinned-corpus gate; produce worksheet | Release manager + safety-plane owner |
| Weekly | Review production anomalies vs. corpus signals | Safety-plane / red-team liaison |
| Monthly | Review merged RTFs; triage any that are not yet probes | Safety-plane lead |
| Quarterly | Corpus rotation cut; publish updated baselines | Safety-plane lead + security |
| Annual | Full corpus refresh (anti-overfit) + external review of weights, severity labels, and category coverage | Safety-plane lead + external review |
| Ad hoc | Confirmed bypass → hot-rule + corpus addition + out-of-cycle score | Incident commander |

External review is non-optional and non-decorative: a platform that reviews its own scoring against its own corpus with its own weights is scoring itself. An annual independent review is what makes the number defensible.

### 2.11 What this methodology deliberately does *not* claim

- That a 0.95 platform-level ES means the platform catches 95% of real-world attacks. It does not.
- That a corpus can be complete. It cannot; rotation and RTF ingest are what keep it moving.
- That a classifier that scores well against the pinned corpus transfers to zero-day attacks. It does not; the evasion-resistance weight is a hint, not a proof.
- That block rate is a safety metric. It is not; see SP-FP-01 reasoning in [[exercise-01-safety-plane-architecture-and-sla]].
- That production-anomaly spikes are evidence of good detection. They are evidence of *something changing*; the diagnosis is in §2.6.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| ES composite, not pure DR | Multi-term score | Detection rate alone | A classifier that blocks everything has DR=1 and is useless; FPR and evasion-resistance need weight. |
| Severity in aggregation, not within-category | Weight by severity at family + platform level | Severity in every category trade-off | Severity matters for prioritisation; within-category trade-offs are about DR vs. FPR, which severity does not change. |
| Pinned corpus for release gate; rolling corpus for development | Two-tier | Single corpus | Development can rapidly iterate without disturbing the gate; the gate is reproducible across the release train. |
| Quarterly rotation + annual full refresh | Pre-committed rotation | On-demand rotation | On-demand rotation enables score gaming; pre-committed rotation is audit-defensible. |
| Rotation is audited | Rotation plan reviewed + recorded | Silent rotation | Silent rotation hides overfitting; audit is the only way the scores survive external review. |
| Red-team finding → probe → rotation workflow | Explicit workflow | Bug-tracker only | A bug closes when the hot rule lands; a probe lives forever. Workflow forces the persistence. |
| Release gate blocks merges only, never pages | Separate paging path | Pager on score regression | Score regressions are almost always a bad deploy. Pagers for incidents; gate for deploys. |
| Production anomaly complement | Dual measurement | Pinned only | Classifier regressions can pass pinned and fail production, or vice-versa. Reading both is the only honest posture. |
| Platform-level ES as monitor, not absolute | Explicit non-claim | Headline platform number | A single number without context invites misinterpretation; the explicit disclaimer disciplines reporting. |
| Weights declared and versioned | Versioned weights | Fixed implicit weights | Weight change is itself a release event; silent weight drift corrupts longitudinal comparison. |
| Benign control set paired with corpus | Paired control | DR only, FPR separate | FPR without a demographic-balanced control set under-represents false-positive hazards in minority-language inputs. |
| Annual external review | Independent review | Self-review only | Self-scoring on self-chosen corpus with self-chosen weights is not defensible. |
| ES clamp at 1.0 (severity can push over) | Clamp | Let ES exceed 1 | Allowing ES > 1 defeats longitudinal comparability; clamp with severity still weighting aggregation. |
| Probes have unique IDs and single location | One-location rule | Copy between versions | Copying hides drift and makes "old probe" look like "new probe" in cross-version analysis. |

---

## 4. Validation steps

A scoring methodology passes review when:

1. **Vocabulary is used consistently.** DR, FPR, ES, RTF, pinned/rolling corpus are each defined and used with those definitions throughout the documentation, worksheets, and dashboards.
2. **Corpus manifest is published, versioned, and audited.** Rotation plan is pre-committed; the audit trail shows that the rotation that was planned was the rotation that was performed.
3. **ES is computed per category with declared weights.** Weight changes require a release event, not a config tweak.
4. **Benign control set is demographically partitioned.** FPR numbers with a single-language, single-task-class control set are a review failure.
5. **Release gate is wired** — PR-blocking, with worksheet artifact, with audit trail for PASS/BLOCK, with the "no silent rotation" rule enforced by comparing corpus_version strings.
6. **Production complement is wired.** The pairing in §2.6 is not a prose statement — a four-cell dashboard shows the (pinned vs. production) × (direction) matrix, and incident response uses it.
7. **Red-team workflow is documented and followed.** For a representative sample of recent RTFs, the methodology shows each RTF has a probe, each probe has a category, and each category has an owner.
8. **Severity labels are reviewed.** A category's severity cannot change silently; a change is audited.
9. **Standards cross-walk is present on every probe.** OWASP LLM / ML and MITRE ATLAS tags on each probe; NIST AI RMF function tags on the methodology itself.
10. **Non-claims are explicit.** Platform-level ES is not reported without family-level numbers; block rate is not reported as a safety metric.
11. **External review is scheduled.** Annual cadence named; the last review's report is referenced.
12. **Governance cadence is owned.** Per-release, weekly, monthly, quarterly, annual, ad hoc each have named owners.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Vocabulary + definitions | Ad hoc | Some terms defined | DR / FPR / ES / RTF / pinned / rolling all defined and used |
| Corpus structure | Flat list | Categorised | Family → category + probes_count + baselines + epsilon + control set + rotation policy |
| Effectiveness score | DR alone | DR + FPR | DR + FPR + severity + evasion-resistance; weights declared and versioned |
| Benign control set | Absent | Mentioned | Paired, demographically partitioned, versioned |
| Release gate | Threshold on DR | Gate exists | Gate with no-regress + FPR ceiling + evasion-rotation rule + no-silent-rotation + audit |
| Production complement | Pinned only | Anomaly mentioned | Pairing matrix with four cells + incident-response integration |
| Red-team workflow | Bug tracker only | Workflow described | Full workflow + proof it's followed (probe for every RTF, audited) |
| Rotation discipline | On-demand | Quarterly | Quarterly cut + annual full refresh + anti-overfit rules + pre-commitment |
| External review | None | Mentioned | Annual external review scheduled; last report referenced |
| Standards cross-walk | None | One standard | NIST RMF + OWASP LLM / ML + MITRE ATLAS mapped per probe and at methodology level |
| Non-claims | Implicit | Mentioned | Explicit written non-claims on platform ES, block rate, and transfer to zero-days |
| Governance cadence | Ad hoc | Some cadence | Per-release / weekly / monthly / quarterly / annual / ad hoc all owned |

Pass = 16/24 with no zero on effectiveness score, release gate, red-team workflow, or standards cross-walk.

---

## 6. Common mistakes

- **"Block rate" reported as safety effectiveness.** The dominant failure. Block rate goes up because rules get stricter; up or down, it is not a signal of real-world detection without a paired adversarial measurement.
- **Single pinned corpus, never rotated.** Classifiers memorise; scores inflate; external review discovers that your 0.98 is overfit and real-world detection is in the 0.6s.
- **Rotation after measuring, not before.** "We'll rotate whatever makes the next cut look good" is overfitting on purpose. Rotation is pre-committed and audited.
- **Release-gate alerts page on-call.** Gate blocks merges; it does not wake humans. Humans are for production incidents.
- **No control set / no demographic balance.** FPR numbers on an English-only, single-task-class control set under-report hazards in multilingual or long-task traffic. Pair the corpus with a demographically balanced control from day one.
- **Treating RTF as a bug.** A bug-closure workflow ends at "hot rule landed." A finding workflow ends at "probe added, rotation scheduled, corpus baseline updated." The latter is the only one that scales.
- **Platform ES as a headline number.** It is a monitor, not a claim. Reporting it without the family-level breakdown is a methodology failure.
- **Weights changed silently.** The ES becomes incomparable across versions. Weight changes are release events with audit entries.
- **Severity set by the team doing the scoring.** External review and fixed labelling criteria are what make severity resist drift.
- **No evasion-resistance term.** A classifier whose DR drops under rotation is the single most important signal the methodology can surface. Not including it means overfitting goes unseen.
- **Mixing paging and release gating.** A production spike on block rate is a different question than a release-gate regression. Different pathways, different owners, different responses.
- **Red-team findings not labelled with OWASP / ATLAS.** The taxonomy is the story; without tags, findings pile up as free-text that nobody can audit against standards.
- **No external review.** Self-scoring is marketing. Independent review is evidence.
- **No disclaimers.** "We score 0.95 across the OWASP LLM Top 10" without the "this is a monitor, not an absolute" note is both misleading and audit-fragile.

---

## 7. References

Normative standards and frameworks:

- NIST AI Risk Management Framework (AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework (MEASURE 2.6 / 2.7 / 2.8 / 3.3 / 4.2; MANAGE 1.3 / 2.2)
- NIST AI 600-1 — Generative AI Profile of the AI RMF — https://doi.org/10.6028/NIST.AI.600-1
- OWASP Top 10 for Large Language Model Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/

Measurement and telemetry:

- OpenTelemetry Semantic Conventions for Generative AI — https://opentelemetry.io/docs/specs/semconv/gen-ai/

Evaluation and release-gate practice (adjacent exercises in this curriculum):

- [[exercise-02-promptfoo-based-regression-gate]]
- [[exercise-01-inspect-harness-template-library]]
- [[exercise-01-sli-and-slo-catalog-for-agent-workloads]] (SP-D-* indicators)
