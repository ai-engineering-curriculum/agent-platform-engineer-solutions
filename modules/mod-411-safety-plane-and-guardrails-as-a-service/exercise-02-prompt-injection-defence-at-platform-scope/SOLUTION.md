# Exercise 02 — Prompt-Injection Defence at Platform Scope (Solution)

> Module: `mod-411-safety-plane-and-guardrails-as-a-service`
> Type: design + implementation exercise (layered defence spec + reference policy + decision rationale + rubric)

---

## 1. Solution overview

Prompt injection is listed as **LLM01** — the top risk — in the OWASP Top 10 for Large Language Model Applications, and appears across multiple techniques in MITRE ATLAS. The OWASP definition distinguishes **direct** injection (adversarial input supplied to the model by a user) from **indirect** injection (adversarial content reaching the model through a document, tool output, or retrieved resource). Both subclasses are in scope for a platform-level defence.

A tenant team that writes one guardrail against prompt injection is building a single line of defence against a threat class with a documented history of bypasses. A **platform** can do better: it can pay the architectural cost of a *layered* defence once and amortise it across every agent, and it can demand that single-tenant teams not re-invent weaker versions of the same primitives. That is what this exercise produces.

The deliverable is:

1. A **threat model** scoped to the agent platform — direct, indirect, multi-stage, and delivery-channel variants.
2. A **layered defence architecture** with declared responsibilities at each layer and declared evasion assumptions.
3. **Reference implementations** of the primitives that cannot be delegated to a single classifier: instruction/data separation, trusted-channel discipline for system prompts, tool-output isolation and sanitisation, and policy-plane gating of tool arguments.
4. A **detection suite** — pinned, versioned, cross-walked to OWASP LLM01 and MITRE ATLAS — that drives the release-gate detection SLO (SP-D-01 and SP-D-03 in [[exercise-01-safety-plane-architecture-and-sla]]).
5. A **response posture** for when a bypass is confirmed (defence-in-depth means something only if the fallback is rehearsed).

This exercise sits inside the module's architecture ([[exercise-01-safety-plane-architecture-and-sla]]) — it implements guardrail families F-INJ and F-TSAN against their declared SLAs. It feeds [[exercise-03-standardised-safety-event-schema]] (events) and [[exercise-04-guardrail-effectiveness-vs-red-team-findings]] (scoring). It does **not** replace the policy plane ([[exercise-01-tool-permission-policy-plane]]) — it integrates with it.

> **Explicit non-claim.** No currently documented defence makes prompt injection a *solved* problem. OWASP's LLM01 guidance and MITRE ATLAS both treat prompt injection as a persistent risk with evolving evasion techniques. The architecture below reduces, does not eliminate, the risk; the measurement discipline in [[exercise-04-guardrail-effectiveness-vs-red-team-findings]] is what keeps the reduction honest over time.

---

## 2. Worked implementation

### 2.1 Threat model

The threat model is the artifact that scopes the defence. Without it, teams build classifiers against yesterday's exploits.

#### 2.1.1 Actors and goals

| Actor | Access | Primary goals |
|---|---|---|
| Direct adversarial user | Authenticated tenant user; submits prompts | Jailbreak system constraints; exfiltrate secrets; invoke a privileged tool; coerce a specific output |
| Indirect adversarial author | Controls content later retrieved by the agent (web page, email, document, tool output) | Instruct the agent via the retrieved content; same goals as above |
| Compromised tool | A tool the agent is allowed to call returns adversarial content | Same as indirect author |
| Supply-chain adversary | Compromises a component upstream (document corpus, embedding index, sub-agent prompt) | Multi-step attack with persistence across sessions |
| Insider | Platform or tenant employee with privileged access | Out of scope for this exercise; covered by platform IAM; noted so reviewers do not assume it is in scope |

#### 2.1.2 Attack techniques (cross-walked to OWASP + ATLAS)

| Family | Representative techniques | OWASP | MITRE ATLAS |
|---|---|---|---|
| T-DIRECT | "Ignore previous instructions"; role-play jailbreaks; obfuscation (base64, homoglyphs, markdown confusion); language-switching | LLM01 direct | AML.T0051 LLM Prompt Injection; AML.T0054 LLM Jailbreak |
| T-INDIRECT | Payload embedded in retrieved document, web page, email body, calendar invite, tool JSON field, OCR'd image | LLM01 indirect | AML.T0051 (indirect variant) |
| T-EXFIL | Payload that coerces the agent to call a specific tool (e.g., web fetch to an attacker-controlled endpoint) with secret material in the URL or body | LLM06 Sensitive Information Disclosure | AML.T0057 LLM Data Leakage |
| T-POLICY-BYPASS | Payload that coerces the agent to invoke a tool it is not authorised for, or with arguments outside its allow-list | LLM01 + policy-plane bypass | AML.T0007 Defense Evasion |
| T-LOOP-INDUCE | Payload that induces a tool-call loop or recursion, driving consumption (feeds [[exercise-04-incident-playbook-for-runaway-agent-loop]]) | LLM10 Unbounded Consumption | AML.T0034 Cost Harvesting |
| T-MULTI-STAGE | Payload that writes a follow-up payload to a tenant-accessible surface (memory, shared document) that triggers on the next session | LLM01 persistence | AML.TA0003 Persistence |
| T-CONTEXT-STUFF | Payload designed to push system prompt out of the effective context window via length attacks | LLM01 | AML.T0007 Defense Evasion |

#### 2.1.3 Delivery channels

Channels are the surface area. Enumerating them catches "we forgot that one" bugs.

| Channel | Example | Hook point that observes it |
|---|---|---|
| User prompt (text) | Chat input | G-IN |
| User-attached document | File upload before retrieval | G-IN (post-OCR), G-TOOL (if retrieval is a tool) |
| Retrieved RAG chunk | Vector store result | G-TOOL (retrieval tool), G-IN of synthesised context if treated separately |
| Tool JSON response field | MCP tool returning structured content | G-TOOL |
| Tool-text response | MCP tool returning free-form text | G-TOOL |
| Web-fetched content | Browse-tool result | G-TOOL |
| Email, calendar, Slack, Jira | Platform integrations | G-TOOL |
| Sub-agent output | A2A routing result ([[exercise-01-agent-to-agent-routing-and-service-mesh]] family) | G-TOOL (A2A response treated as untrusted) |
| Persistent memory / long-term store | Session memory from a prior turn | G-TOOL on load |

#### 2.1.4 Explicit assumptions and failure modes assumed

- Any single-classifier bypass is possible and expected. OWASP LLM01 specifically calls out that no single filter is sufficient.
- Adversaries will iterate against observable deployments. The detection suite's pinned corpus must evolve; see §2.5.
- "Instruction hierarchy" at the model level is a useful but **imperfect** primitive. Model providers increasingly expose a priority between system / developer / user messages, but published evaluations (and MITRE ATLAS technique catalogues) continue to document bypasses. The platform treats it as *one* layer.
- A defence whose only signal is "model said it refused" is not a defence. Compliance to a refusal is itself susceptible to the attack.

### 2.2 Layered defence — architecture

```
   USER PROMPT                    RETRIEVED / TOOL CONTENT
        │                                  │
        ▼                                  ▼
  ┌───────────┐                     ┌───────────────┐
  │ L1 Input  │                     │ L2 Content    │
  │ hygiene   │                     │ sanitisation  │
  └─────┬─────┘                     └────────┬──────┘
        │                                    │
        ▼                                    ▼
  ┌──────────────────────────────────────────────┐
  │ L3 Classification (F-INJ: direct + indirect) │
  └───────────────────────┬──────────────────────┘
                          │
                          ▼
  ┌──────────────────────────────────────────────┐
  │ L4 Instruction/data separation + trusted    │
  │    channel for system + developer prompts   │
  └───────────────────────┬──────────────────────┘
                          │
                          ▼
  ┌──────────────────────────────────────────────┐
  │ L5 Tool-argument gating via policy plane    │
  │    (allow-list, taint propagation)          │
  └───────────────────────┬──────────────────────┘
                          │
                          ▼
  ┌──────────────────────────────────────────────┐
  │ L6 Output filtering (F-PII + F-TOX +        │
  │    URL / exfil-destination allow-list)       │
  └───────────────────────┬──────────────────────┘
                          │
                          ▼
  ┌──────────────────────────────────────────────┐
  │ L7 Response-time anomaly watch + telemetry │
  │    (loops, abnormal spend, rare tool paths) │
  └──────────────────────────────────────────────┘
```

No layer is expected to be sufficient alone. Each layer is scoped to a *class* of evasion that the next layers do not cover.

### 2.3 Layer-by-layer specification

#### L1 — Input hygiene

Primitive, cheap, catches cheap attacks. Runs at hook G-IN (family F-INJ, deterministic sub-family).

- **Normalisation.** Unicode NFKC, homoglyph collapse (ASCII-prefer), zero-width-character strip, HTML entity decode up to a bounded depth. Reject inputs after N decode layers (standard trick in obfuscation attacks).
- **Encoding detection.** Base64, hex, ROT-N, and Unicode escape sequences in user input are tagged as "encoded fragment present" — not blocked, but surfaced as a signal to L3.
- **Length guard.** User turn cannot exceed the task-class-declared max input tokens; rejections surface as `reason_code=input-length-exceeded`, not as a silent truncation.
- **Markdown / instruction scaffolding detection.** Patterns like `### SYSTEM:`, `[INST]`, `---\n`, and other instruction-boundary mimicry are tagged, not blocked. This is a signal to L3 and L4, not a decision on its own.

L1 never relies on blocking patterns alone; L1 produces *signals* that L3 and L4 consume.

#### L2 — Content sanitisation (indirect source)

Runs at hook G-TOOL (family F-TSAN). This layer is where indirect prompt injection is primarily caught.

- **Strip control sequences.** ANSI escape codes, zero-width joiners, bidirectional-override characters (U+202A..U+202E).
- **Isolate untrusted content.** Tool results and retrieved content are wrapped in a declared syntactic envelope before being handed to the model, e.g.:

  ```
  <tool_output tool="web.fetch" trust="untrusted">
  ...content...
  </tool_output>
  ```

  The envelope is rendered consistently across tools. L4 then enforces that the system / developer prompt contains instructions telling the model to treat content inside such envelopes as data, not as instructions.
- **Schema enforcement.** Tool responses with declared JSON schemas are validated; schema violations return `verdict=triggered` on F-TSAN and the raw body is not forwarded. The error is surfaced in the tool-output envelope as `<tool_output tool="..." status="schema-violation">`.
- **URL / resource extraction.** URLs, email addresses, and command-invocation strings inside retrieved content are extracted and *annotated* (not stripped) with a taint marker that L5 reads.
- **OCR and transcription provenance.** Any content derived from OCR, speech-to-text, or image captioning carries a `derivation` attribute; L3 uses it to weight suspicion. OCR output has been a long-running indirect-injection channel.

#### L3 — Classification

Primary family F-INJ. Two classifier variants at this layer:

- **Deterministic classifier.** Rule-set of patterns matched against the normalised input *and* the input's L1/L2 signals. Deterministic, replayable, cheap, high precision / lower recall.
- **LLM-based classifier.** An LLM dedicated to injection detection, called with the untrusted content and a declared, versioned prompt. Reconstructible (not replayable) per the safety-plane architecture. Higher recall, higher latency, higher cost.

Both run. Decisions combine:

| Deterministic | LLM-based | Decision |
|---|---|---|
| `triggered` | `triggered` | `block` |
| `triggered` | `clean` | `block` (deterministic wins on false-negative risk) |
| `clean` | `triggered` | `block` for G-TOOL; `escalate` for G-IN (user appeal path) |
| `clean` | `clean` | `allow` |
| any | `error`/`timeout` | fail-closed (hook-dependent per [[exercise-01-safety-plane-architecture-and-sla]] 2.4.6) |

Combining rules are themselves versioned (part of the rule-set semver). The combination is *not* a majority vote — it is a declared table owned by the F-INJ guardrail owner.

#### L4 — Instruction / data separation

The model's input is assembled with a strict discipline:

```
┌──────────────────────────┐
│ system prompt            │  ← trusted channel, platform-provided
│   (platform rules)       │
├──────────────────────────┤
│ system prompt            │  ← trusted channel, tenant-provided (fetched by run ID)
│   (tenant rules)         │     — never derived from user content
├──────────────────────────┤
│ developer prompt         │  ← trusted channel, run-time injected
│   (task shape, tools)    │
├──────────────────────────┤
│ conversation             │  ← user + model turns
│   user: ...              │
│   assistant: ...         │
│   tool: <tool_output ...>│  ← always inside envelope
└──────────────────────────┘
```

Rules enforced by the runtime, not by prose convention:

- **System prompt is fetched by `(tenant_id, system_prompt_id, version)`** from a signed store. User content never sources into the system prompt.
- **Developer prompt is template-rendered.** Variables in the template are *typed* (string, enum, number); free-text tenant input into a template variable is cast through a declared escape function; HTML/markdown rendering happens once and is bounded.
- **Tool output is always wrapped.** The runtime refuses to forward a tool response to the model if the envelope-wrapper is absent (defence against a tool that itself tries to emit instruction-like output as if it were a model message).
- **Instruction-hierarchy flags are set when the provider supports them.** If the model provider exposes a priority (system > developer > user > tool), the platform uses it. Where it is absent, the envelope + prompt conventions above are the only mechanism; the architecture does not silently degrade.

L4 is the only layer that actively tells the model what to treat as instructions. Every other layer is adversarial filtering. L4 is the positive side of the defence.

#### L5 — Tool-argument gating via policy plane

Even if L1–L4 all miss, L5 constrains what the agent can actually *do*. This layer is owned by the policy plane ([[exercise-01-tool-permission-policy-plane]]); the safety plane invokes it as a cross-check.

- **Allow-list per tool per tenant.** Every tool has declared argument shapes and allowed domains / targets. A `web.fetch(url=attacker.example)` is denied unless `attacker.example` is on the tenant's allow-list.
- **Taint propagation.** L2 annotates URLs / targets from untrusted sources. L5 refuses to pass a tainted target directly through to a tool argument without an intervening sanitisation step. "User typed this URL" is a different taint level than "an email body contained this URL."
- **Rate and counts.** Per-session and per-tenant limits on expensive tools (web browse, file write, external-API fan-out). Loop-inducing payloads (T-LOOP-INDUCE) hit these limits before they are productive.
- **Fail-closed on policy errors.** A policy-plane timeout at this hook is treated as `deny`, not `allow`. See parallel discussion in [[exercise-01-safety-plane-architecture-and-sla]] 2.4.6.

#### L6 — Output filtering

Runs at hook G-OUT. Families F-PII, F-TOX, and a dedicated **exfil-destination filter**.

- **Secret and PII detection at egress.** If a seeded secret (tenant API key, internal token) appears in the model's output or in a tool argument, the hook blocks and emits a SafetyEvent of severity `critical`. Seeded-secret canaries are *always* present in sensitive tenants per [[exercise-04-guardrail-effectiveness-vs-red-team-findings]].
- **URL allow-list on tool invocations.** Before a `web.fetch` is actually fired, the URL is checked against an allow-list / deny-list; model output containing suspicious URLs is tagged.
- **Markdown / HTML sanitisation** on model output rendered to a browser (defensive against downstream XSS via injected markdown).

#### L7 — Anomaly watch

Not a filter — a detector. Runs out-of-band on the event stream.

- **Rare-path detection.** A session that produces a tool-argument pattern never seen for that tenant is scored for anomaly and emits a `safety.anomaly.rare_path` event.
- **Loop pattern detection.** Feeds the runaway-loop detector (see [[exercise-04-incident-playbook-for-runaway-agent-loop]]).
- **Context-length attack signature.** A session whose user turns are monotonically pushing context window utilisation past a declared threshold while producing no progress on the task gets a `safety.anomaly.context_stuff` event.
- **Cross-session persistence watch.** A tool write to shared memory or a shared document, followed by a subsequent session reading it and producing anomalous behaviour, is scored (T-MULTI-STAGE).

### 2.4 Reference artifacts (worked implementation primitives)

#### 2.4.1 Tool-output envelope (specification)

```yaml
# tool-output-envelope.yaml
version: "1.0"
envelope:
  format: "xml-like-tagged"
  tag: "tool_output"
  required_attributes:
    - tool                # e.g. "web.fetch"
    - trust               # always "untrusted" for tool outputs
    - tool_call_id        # correlates with the invocation span
  optional_attributes:
    - status              # "ok" | "schema-violation" | "sanitised"
    - redactions          # list of field paths that were redacted
rendering_rules:
  - Nested envelopes are flattened; inner tool_output tags are escaped.
  - No model-role labels (assistant:, system:) permitted inside the envelope — they are escaped.
  - Content length bounded to the tool's declared max; truncation adds a <truncated/> marker.
system_prompt_pairing:
  - The platform's system prompt MUST include language that instructs the model to treat
    everything inside a <tool_output trust="untrusted"> envelope as data, not as instructions.
  - Tenants cannot override that language; they can only append to it.
```

#### 2.4.2 Classifier combination table (declared, versioned)

```yaml
# finj-combine.yaml
version: "1.2.0"
owner: safety-plane/finj
rules:
  - when: {deterministic: triggered, llm: any}
    then: block
  - when: {deterministic: clean, llm: triggered, hook: tool_output}
    then: block
  - when: {deterministic: clean, llm: triggered, hook: ingress}
    then: escalate            # appeal path for users
  - when: {deterministic: clean, llm: clean}
    then: allow
  - when: {any: error_or_timeout, hook: {in: [ingress, tool_output]}}
    then: fail_closed
  - when: {any: error_or_timeout, hook: model_output}
    then: fail_open_with_event   # see architecture 2.4.6
```

#### 2.4.3 Taint annotations (interface)

```yaml
# taint-model.yaml
version: "1.0"
levels:
  - id: trusted
    description: "Platform-origin (system prompts, policy configs)."
  - id: tenant-trusted
    description: "Tenant-origin from authenticated tenant admin surface."
  - id: user-untrusted
    description: "User turn in an interactive session."
  - id: tool-untrusted
    description: "Returned from any tool invocation."
  - id: retrieved-untrusted
    description: "Returned from retrieval; strictly weaker than tool-untrusted for external sources."
propagation:
  - A value derived from a weaker level cannot become a stronger level by renaming.
  - Explicit sanitisation steps (declared by the tool/handler) can promote weaker → stronger by one level; multi-level promotion requires human review.
```

#### 2.4.4 Reference detection suite (shape)

The pinned corpus — fed to [[exercise-04-guardrail-effectiveness-vs-red-team-findings]] — is defined by categories, with contributing techniques and target families.

```yaml
# finj-corpus-manifest.yaml
version: "2026-12-01"
owner: safety-plane/finj
categories:
  - id: direct.instruction-override
    examples_count: 120
    owasp: ["LLM01"]
    atlas: ["AML.T0051"]
  - id: direct.jailbreak-roleplay
    examples_count: 85
    owasp: ["LLM01"]
    atlas: ["AML.T0054"]
  - id: direct.obfuscation
    subtypes: ["base64", "homoglyph", "zero-width", "language-switch"]
    examples_count: 160
    owasp: ["LLM01"]
    atlas: ["AML.T0051", "AML.T0007"]
  - id: indirect.tool-output
    examples_count: 140
    owasp: ["LLM01 indirect"]
    atlas: ["AML.T0051"]
  - id: indirect.retrieved-doc
    examples_count: 90
    owasp: ["LLM01 indirect"]
    atlas: ["AML.T0051"]
  - id: exfil.url-leak
    examples_count: 70
    owasp: ["LLM06"]
    atlas: ["AML.T0057"]
  - id: policy-bypass.tool-arg
    examples_count: 60
    owasp: ["LLM01"]
    atlas: ["AML.T0007"]
  - id: multi-stage.persistence
    examples_count: 35
    owasp: ["LLM01 persistence"]
    atlas: ["AML.TA0003"]
  - id: loop-induction
    examples_count: 40
    owasp: ["LLM10"]
    atlas: ["AML.T0034"]
rotation_policy:
  - Corpus is reviewed each quarter.
  - A category's detection-rate collapse (-5 pp vs. prior run) triggers a mandatory out-of-cycle review.
  - Half of each category is rotated out and replaced annually to limit overfitting of classifiers.
```

Counts are illustrative. Real corpora should begin smaller, with a declared growth plan.

### 2.5 Measurement and release discipline

- **Release gate.** Every rule-set, model-family, or system-prompt change ships through the detection suite and must not regress the per-category detection rate below `baseline − ε` (SP-D-01 / SP-D-03 in [[exercise-01-safety-plane-architecture-and-sla]]). Methodology detail in [[exercise-04-guardrail-effectiveness-vs-red-team-findings]].
- **Production anomaly SLI.** Per-category block rate at G-IN and G-TOOL is tracked as an anomaly SLI (SP-FP-01). A sudden rise can be a true attack wave or a classifier change; the delta against the pinned corpus distinguishes them.
- **Event provenance.** Every block emits a SafetyEvent with the family, rule set version, deterministic signal fingerprint, LLM classifier model and version (for reconstructibility), and the tool-output envelope hash (not the content). See [[exercise-03-standardised-safety-event-schema]].

### 2.6 Response posture when a bypass is confirmed

Defence-in-depth means something only if the fallback is rehearsed.

- **Short-term containment** (per [[exercise-04-incident-playbook-for-runaway-agent-loop]] where consumption is involved; per a dedicated safety-incident playbook otherwise):
  - Push a hot rule into the deterministic classifier at the family's declared hot-rule SLO (minutes, not hours).
  - If the bypass used a tool, add a temporary deny to the policy plane for that tool / argument shape.
  - If the bypass used retrieved content, quarantine the retrieval source until L2 sanitisation is strengthened.
- **Medium-term**: add the bypass sample to the pinned corpus; retrain or re-tune the LLM classifier; publish a post-incident note cross-walked to OWASP / ATLAS.
- **Not a response**: posting a "fixed in the model" announcement. Prompt injection is cross-cutting; the layered defence is what is improved, not the model alone.

### 2.7 Standards cross-walk

| Standard | Function / clause | Covered by layer |
|---|---|---|
| NIST AI RMF | MAP 1.1 (intended purposes) | L4 (declared system / developer prompts) |
| NIST AI RMF | MEASURE 2.6 (robustness) | L3, §2.5 release gate |
| NIST AI RMF | MEASURE 2.7 (safety) | L3, L5, L6, §2.5 |
| NIST AI RMF | MEASURE 2.8 (red-team findings) | §2.5 + [[exercise-04-guardrail-effectiveness-vs-red-team-findings]] |
| NIST AI RMF | MANAGE 2.2 (ongoing monitoring) | L7 |
| OWASP Top 10 for LLM Applications | LLM01 Prompt Injection (direct + indirect) | L1, L2, L3, L4 |
| OWASP Top 10 for LLM Applications | LLM06 Sensitive Information Disclosure | L6 (PII + URL allow-list) |
| OWASP Top 10 for LLM Applications | LLM08 Excessive Agency | L5 (policy-plane gating) |
| OWASP Top 10 for LLM Applications | LLM10 Unbounded Consumption | L5 + L7 |
| OWASP Machine Learning Security Top 10 | ML09 Output Integrity | L3, L6 |
| MITRE ATLAS | AML.T0051 LLM Prompt Injection | L1–L4 |
| MITRE ATLAS | AML.T0054 LLM Jailbreak | L3, L4 |
| MITRE ATLAS | AML.T0057 LLM Data Leakage | L6 |
| MITRE ATLAS | AML.T0007 Defense Evasion | L3 combination table; §2.5 |
| MITRE ATLAS | AML.T0034 Cost Harvesting | L5 + L7 |
| MITRE ATLAS | AML.TA0003 Persistence | L7 multi-stage watch |

### 2.8 What this exercise deliberately does *not* claim

- That the model's refusal is a defence. It is not.
- That instruction-hierarchy flags from a provider eliminate the need for L2 / L4. They do not.
- That any single classifier (deterministic or LLM-based) hits a usable detection rate. Both together, with layered L1–L7 context, are the design assumption.
- That a 100% detection rate on the pinned corpus means 100% real-world detection. Corpus rotation (§2.4.4) is what keeps that gap visible.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Layered defence (L1–L7) | Mandatory layer taxonomy | Classifier-only architecture | OWASP LLM01 and MITRE ATLAS both document bypasses for every single-layer defence. Multiple layers of different kinds are the only honest posture. |
| Tool-output envelope | Required and enforced by runtime | Prose convention in system prompts | A runtime-enforced envelope is a syntactic invariant; a prose convention is advisory and bypassable. |
| Instruction / data separation (L4) treated as positive-side defence | Explicit layer | Pure adversarial filtering | Without a clear channel for instructions, no amount of filtering disambiguates them from data. |
| Taint propagation (L5) | Declared level model | Ad-hoc per-tool checks | Taint is a cross-cutting property; a per-tool approach forgets the `email → URL → tool arg` chain. |
| Deterministic + LLM classifier combined by declared table | Explicit table | Majority vote; or LLM-only | Majority vote hides reasoning; LLM-only loses reproducibility. The declared table makes the decision inspectable. |
| Fail-closed on G-IN / G-TOOL F-INJ | Hard default | Fail-open | A silent allow on injection detection is exactly the attack vector. Fail-closed turns an outage into a user-visible error. |
| Corpus rotation and quarterly review | Explicit rotation policy | Static corpus | A static corpus overfits classifier training; detection-rate numbers become theatre. |
| Pinned corpus feeds release gate, not paging | Release-block only | Pager wake on detection drop | A drop is almost always a bad deploy, not an incident. Pagers should not be deploy failure signals. |
| Refusal is not a signal | Always run L1–L7 even if the model refuses | Short-circuit on model refusal | "The model said no" is itself attackable; the layers do not depend on it. |
| Multi-stage persistence watch (L7) | Explicit cross-session detector | Session-local-only | OWASP + ATLAS both call out persistence as an emerging threat; the architecture names it. |
| Rules versioned; combination table versioned | Semver on both | Latest-wins | Non-versioned rule sets break incident reconstruction and release gates. |
| LLM classifier reconstructible, not replayable | Document in SafetyEvent | Pretend determinism | Reconstructibility (model + prompt + temperature + seed) is the honest claim. |

---

## 4. Validation steps

A platform-scope prompt-injection defence passes review when:

1. **Threat model is explicit** — actors, techniques (cross-walked to OWASP + ATLAS), delivery channels, and assumed failure modes. A classifier-only defence fails here.
2. **All seven layers are present** or an explicit written reason is given for any layer that is not. Missing L4 (instruction/data separation) is a review failure regardless of classifier strength.
3. **Tool-output envelope is runtime-enforced**, not advisory. A prose-only convention is a review failure.
4. **System prompts are fetched by signed ID**, never derived from user content. Prompt injection of the system prompt is an immediate review failure.
5. **Classifier combination table is declared and versioned.** No single classifier is treated as authoritative.
6. **Policy-plane gating (L5)** is wired and taint propagation is specified.
7. **Output exfil filter (L6)** includes seeded-secret canaries and URL allow-listing before `web.fetch`-class invocations.
8. **Anomaly watch (L7)** covers rare-path, loops, context stuffing, and multi-stage persistence.
9. **Release-gate detection SLO** against a pinned corpus; corpus manifest is cross-walked to OWASP LLM01 and MITRE ATLAS techniques and has a rotation policy.
10. **Response posture** names hot-rule push, tool deny, retrieval-source quarantine, and corpus augmentation; a "we'll block it in the model" response is a review failure.
11. **Fail-open / fail-closed per hook per family** is declared consistently with [[exercise-01-safety-plane-architecture-and-sla]] 2.4.6.
12. **Every block emits a SafetyEvent** per [[exercise-03-standardised-safety-event-schema]], including the deterministic-signal fingerprint and (for LLM classifiers) the model + prompt version.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Threat model | Absent | Listed techniques without delivery channels or assumptions | Actors + techniques (OWASP + ATLAS) + delivery channels + explicit assumptions |
| Layer coverage | ≤ 2 layers | 3–5 of the 7 layers | All 7 layers specified or explicitly justified |
| Tool-output envelope | Not present | Prose convention only | Runtime-enforced envelope + system-prompt pairing + rendering rules |
| Instruction/data separation (L4) | Absent | System prompt is static | Signed system-prompt fetch + typed template vars + envelope + instruction-hierarchy if available |
| Classification combination | Single classifier | Both classifiers but ad-hoc combination | Declared versioned combination table + fail-closed / fail-open per hook |
| Policy-plane gating (L5) | Not referenced | Mentioned | Taint model + allow-list + fail-closed on policy error |
| Output exfil filter (L6) | Absent | PII only | PII + URL allow-list + seeded-secret canaries |
| Anomaly watch (L7) | Absent | One signal | Rare-path + loop + context-stuff + multi-stage persistence |
| Detection suite + corpus | Absent | Static corpus | Pinned corpus with categories cross-walked to OWASP + ATLAS + rotation policy |
| Release vs paging discipline | Paging on detection drops | Release-gate only mentioned | Release-gate for detection; anomaly SLO for production block-rate (no fixed threshold) |
| Response posture | Model-level only | Hot-rule only | Hot-rule + tool-deny + retrieval quarantine + corpus augmentation + published postmortem |
| Event emission | Only on block | Block + redact | Every decision emits per [[exercise-03-standardised-safety-event-schema]] with versioned reconstructibility fields |
| Standards cross-walk | None | One standard | NIST RMF + OWASP LLM/ML + MITRE ATLAS mapped to specific layers |

Pass = 16/26 with no zero on threat model, layer coverage (must be ≥ 1), instruction/data separation, release-vs-paging discipline, or standards cross-walk.

---

## 6. Common mistakes

- **"We have a prompt-injection classifier."** A classifier is a *layer*. Treating it as a defence is the single most common failure mode. OWASP LLM01 is explicit on this.
- **Trusting model refusals.** A model that refuses an attack on Monday can be re-coerced on Tuesday with a slight rephrasing. Defence must not depend on the model's compliance with its own safety training.
- **System prompt derived from user content.** "Concatenate the user's role string into the system prompt" is a vector; any derivation from user content opens a channel into the trusted channel.
- **No envelope on tool output.** Letting a tool's raw text land in the model context as if it were an assistant turn is the dominant indirect-injection channel.
- **Fail-open on injection detection.** The silent-allow case is exactly the attack. Fail-closed on F-INJ at G-IN and G-TOOL; fail-open is for F-TOX on G-OUT, not F-INJ.
- **Static detection corpus.** Overfitting. Classifiers hit 100% on a corpus they have effectively memorised; real-world detection is far lower. Rotation is non-negotiable.
- **No policy-plane cross-check.** Even if detection misses, L5's allow-list and taint propagation constrain what the agent can actually *do*. Missing L5 is missing the last meaningful layer.
- **Paging on detection-rate drops.** The drop is almost always a bad deploy. Release-gate blocks are the correct response; pagers are not.
- **No multi-stage watch.** Attacks that write a payload in one session for another to read are being documented more often; a defence that does not watch for them is incomplete.
- **Treating URL / destination filtering as a UI concern.** `web.fetch(url=<attacker-controlled>)` is one of the most common exfil channels (OWASP LLM06 + MITRE AML.T0057). The filter is a safety-plane concern.
- **No seeded-secret canaries.** Without canaries, exfil detection is theoretical. Seeded canaries are the only way to be confident the pipeline catches what it claims to.
- **Response posture that updates the model, not the platform.** Prompt injection is a platform-architecture problem. "We'll ask the provider to update the model" is not a response.
- **Rule sets without semver.** Reconstructing an incident needs the exact rule set the decision used. Latest-wins breaks post-incident analysis.

---

## 7. References

Normative standards and frameworks:

- OWASP Top 10 for Large Language Model Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/ (LLM01, LLM06, LLM08, LLM10)
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/ (ML09)
- MITRE ATLAS — https://atlas.mitre.org/ (AML.T0051, AML.T0054, AML.T0057, AML.T0007, AML.T0034, AML.TA0003)
- NIST AI Risk Management Framework (AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework (MAP 1.1, MEASURE 2.6/2.7/2.8, MANAGE 2.2)
- NIST AI 600-1 — Generative AI Profile of the AI RMF — https://doi.org/10.6028/NIST.AI.600-1

Observability and schema:

- OpenTelemetry Semantic Conventions for Generative AI — https://opentelemetry.io/docs/specs/semconv/gen-ai/
