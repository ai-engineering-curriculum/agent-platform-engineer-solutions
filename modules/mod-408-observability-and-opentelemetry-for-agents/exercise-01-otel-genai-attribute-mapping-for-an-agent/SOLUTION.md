# Exercise 01 — OTel GenAI Attribute Mapping for an Agent (Solution)

> Module: `mod-408-observability-and-opentelemetry-for-agents`
> Type: design exercise (worked example + decision rationale + rubric)

---

## 1. Solution overview

An agent run is not one LLM call. It is a tree of spans: a planner call, a tool-registry lookup, a sandboxed tool execution, a model-gateway call to an LLM, a policy decision, a memory read, another LLM call, and finally a user-facing response. If each span is annotated with its own ad-hoc attribute names — `prompt_tokens` here, `input_tokens` there, `llm.model` on one side and `model_name` on the other — the platform cannot answer any cross-fleet question. Cost, p95 latency by model, tool-error rates, and prompt-cache hit rates all become one-team-at-a-time investigations.

The deliverable for this exercise is a **normative attribute mapping** that aligns every span the agent platform emits with the OpenTelemetry Semantic Conventions for Generative AI (the "GenAI" conventions) plus the GenAI-agent extensions. A reviewer should be able to pick any span in any trace and say "this attribute matches the OTel GenAI convention, this one is a platform-scoped extension, this one is forbidden."

The mapping has to carry three constraints at once:

- **Standards-aligned.** Where OpenTelemetry defines an attribute name, the platform uses that name. Platform-scoped additions live under a reserved namespace so an upstream rename never shadows the standard.
- **Privacy-safe by default.** Prompts, tool outputs, and completions are *content* — never carried as span attributes except under an explicit content-capture flag, and even then only as references to a redacted blob store.
- **Cost-attributable.** Every LLM call records the token counts and the pinned model/provider identifiers needed to attribute spend to a tenant and a build (ties into [[exercise-04-fleet-cost-and-latency-dashboard]] and `mod-406` cost attribution).

The worked example below pins the mapping to a representative agent run so that each attribute has a concrete home.

---

## 2. Worked implementation

### 2.1 Reference agent run

```
AgentRun                                       (span: "invoke_agent run-support-triage")
├── Plan                                       (span: "chat run-support-triage")
│   └── llm.gateway.call -> provider.xyz       (span: "chat gpt-pinned-v1")
├── Tool: knowledge_lookup                     (span: "execute_tool knowledge_lookup")
│   ├── registry.lookup                        (span: "mcp.list_tools")
│   └── sandbox.exec                           (span: "execute_tool knowledge_lookup.exec")
├── Tool: open_ticket                          (span: "execute_tool open_ticket")
│   └── policy.decision                        (span: "policy.evaluate open_ticket")
└── Finalize                                   (span: "chat run-support-triage")
    └── llm.gateway.call -> provider.xyz       (span: "chat gpt-pinned-v1")
```

Seven spans, five distinct span categories. The mapping treats each category as a row in the table in §2.3.

### 2.2 Namespaces and precedence

Three attribute namespaces are allowed on platform spans. Anything else is rejected by the conformance contract in [[exercise-03-telemetry-conformance-test-contract]].

| Prefix | Owner | When to use |
|---|---|---|
| `gen_ai.*` | OpenTelemetry Semantic Conventions for GenAI | Always, if the convention defines the attribute. |
| `otel.*`, `service.*`, `host.*`, `deployment.*`, `k8s.*`, `net.*`, `user_agent.*`, `exception.*`, `error.*` | Core OpenTelemetry Resource and general conventions | Resource identity, deployment, host, exceptions, and errors. |
| `agentplatform.*` | This platform | Internal extensions with no upstream equivalent. **Never** shadow a `gen_ai.*` attribute. |

Precedence: if a `gen_ai.*` attribute later becomes standardized to cover what `agentplatform.*` already encoded, the platform MUST emit both for one deprecation window, then drop the `agentplatform.*` form. The conformance test in exercise-03 enforces the dual-emission window.

### 2.3 Attribute mapping by span category

The table below is the normative mapping. Attributes that are part of the OpenTelemetry GenAI Semantic Conventions keep their upstream names verbatim; platform-scoped additions use `agentplatform.*`. The mapping is scoped to the agent run; general OTel Resource attributes (`service.name`, `service.version`, `deployment.environment.name`, `telemetry.sdk.*`) are assumed on every span and not re-listed.

#### Span category A — `AgentRun` (root span for one agent invocation)

OpenTelemetry's GenAI conventions define an `invoke_agent` operation whose span name follows the pattern `"invoke_agent <agent name>"`. The root span uses that pattern and carries agent-level identity.

| Attribute | Namespace | Required? | Meaning | Example |
|---|---|---|---|---|
| `gen_ai.operation.name` | OTel GenAI | required | Operation kind for this span. | `invoke_agent` |
| `gen_ai.agent.id` | OTel GenAI | required | Platform-wide agent identifier. | `agent_01HC...` |
| `gen_ai.agent.name` | OTel GenAI | required | Human-readable agent name. | `support-triage` |
| `gen_ai.agent.description` | OTel GenAI | recommended | Short description of the agent's purpose. | `"Classifies inbound support tickets and opens follow-ups."` |
| `gen_ai.conversation.id` | OTel GenAI | recommended | Stable ID for the conversation / session the run belongs to. | `conv_01HC...` |
| `agentplatform.tenant.id` | Platform | required | Tenant / workspace that owns the run; drives cost attribution and data residency. | `tenant_acme` |
| `agentplatform.agent.build_ref` | Platform | required | Commit SHA or build digest of the agent definition. Needed to replay the exact prompts, tools, and policies. | `sha256:a3c4...` |
| `agentplatform.policy_class` | Platform | required | Data-residency / PII tier this run operates under (see `mod-405`). | `pii-tier-2` |
| `agentplatform.run.outcome` | Platform | recommended | Terminal status of the run. | `success` \| `tool_error` \| `policy_denied` \| `timeout` |
| `error.type` | OTel core | required on failure | Error class when `otel.status_code = ERROR`. | `TimeoutError` |

The root span's `otel.status_code` is `ERROR` iff `agentplatform.run.outcome != success`. These two attributes are redundant only on the happy path; on failure the status conveys success/failure and `agentplatform.run.outcome` conveys the shape of the failure.

#### Span category B — `Plan` / `Finalize` (LLM call issued by the agent itself)

These are `chat`-category GenAI spans. Span name follows the GenAI convention of `"<operation.name> <model>"`.

| Attribute | Namespace | Required? | Meaning | Example |
|---|---|---|---|---|
| `gen_ai.operation.name` | OTel GenAI | required | Operation kind. | `chat` |
| `gen_ai.system` | OTel GenAI | required | The GenAI system producing the response; values come from the OTel registry (`openai`, `anthropic`, `vertex_ai`, etc.) or a documented custom value. | `openai` |
| `gen_ai.request.model` | OTel GenAI | required | Model name the client requested. Not the alias; the pinned string the gateway resolves to. | `gpt-pinned-v1` |
| `gen_ai.response.model` | OTel GenAI | required on response | Model identifier the provider reports actually served the request. | `gpt-pinned-v1-2026-10-01` |
| `gen_ai.response.id` | OTel GenAI | recommended | Provider-side response identifier (useful for cross-referencing with provider logs). | `resp_01HC...` |
| `gen_ai.response.finish_reasons` | OTel GenAI | recommended | Array of finish reasons for the chosen completion(s). | `["stop"]` |
| `gen_ai.request.temperature` | OTel GenAI | recommended | Requested temperature. | `0.0` |
| `gen_ai.request.top_p` | OTel GenAI | optional | Requested nucleus-sampling value. | `1.0` |
| `gen_ai.request.max_tokens` | OTel GenAI | recommended | Requested maximum output tokens. | `1024` |
| `gen_ai.request.seed` | OTel GenAI | recommended | Seed used for deterministic sampling; present iff the request pinned one. | `42` |
| `gen_ai.usage.input_tokens` | OTel GenAI | required | Prompt token count. | `842` |
| `gen_ai.usage.output_tokens` | OTel GenAI | required | Completion token count. | `173` |
| `agentplatform.gateway.route` | Platform | required | Route id from the model-gateway policy that selected this provider. Ties into `mod-406` routing. | `route://primary/openai/gpt-pinned-v1` |
| `agentplatform.gateway.cache.status` | Platform | recommended | Prompt-cache outcome from `mod-406` exercise 03. | `hit` \| `partial` \| `miss` |
| `agentplatform.cost.input_usd` | Platform | required | Priced input cost at the time of the call. | `0.00421` |
| `agentplatform.cost.output_usd` | Platform | required | Priced output cost at the time of the call. | `0.00346` |

Content attributes (`gen_ai.input.messages`, `gen_ai.output.messages`, `gen_ai.system_instructions`) are **off by default**. They are captured only when the current run's `policy_class` and the agent's content-capture flag both allow it, and even then only as a digest reference. See §2.5.

#### Span category C — `Tool: <name>` (tool invocation span)

OpenTelemetry's GenAI conventions define an `execute_tool` operation. Span name pattern: `"execute_tool <tool name>"`.

| Attribute | Namespace | Required? | Meaning | Example |
|---|---|---|---|---|
| `gen_ai.operation.name` | OTel GenAI | required | Operation kind. | `execute_tool` |
| `gen_ai.tool.name` | OTel GenAI | required | Tool identifier the agent invoked. | `knowledge_lookup` |
| `gen_ai.tool.call.id` | OTel GenAI | required | Correlates this tool call with the model's tool-call reference in the preceding `chat` span. | `call_01HC...` |
| `gen_ai.tool.type` | OTel GenAI | recommended | Tool type category. Allowed values from the OTel registry. | `function` |
| `gen_ai.tool.description` | OTel GenAI | optional | Short description of the tool. Omitted if redundant with a registry lookup. | `"Look up a KB article by ID"` |
| `agentplatform.tool.registry_version` | Platform | required | Version of the MCP tool registry entry resolved for this call. Ties into `mod-403`. | `mcp://kb/1.4.2` |
| `agentplatform.tool.sandbox.profile` | Platform | required | Sandbox profile used for execution. Ties into `mod-404`. | `sandbox:no-net-fs-ro` |
| `agentplatform.tool.outcome` | Platform | required | Terminal tool status. | `ok` \| `caller_error` \| `tool_error` \| `policy_denied` |
| `agentplatform.tool.latency_ms` | Platform | recommended | Tool-side latency (excluding gateway/model). | `742` |

#### Span category D — `policy.evaluate` (permission-plane decision)

Not a GenAI operation; use OTel core semantics plus platform scope. The span documents one policy evaluation performed by the permission plane (`mod-405`).

| Attribute | Namespace | Required? | Meaning | Example |
|---|---|---|---|---|
| `agentplatform.policy.engine` | Platform | required | Engine that produced the decision. | `opa` |
| `agentplatform.policy.bundle_digest` | Platform | required | Digest of the policy bundle evaluated. Essential for replay. | `sha256:9df...` |
| `agentplatform.policy.decision` | Platform | required | Decision outcome. | `allow` \| `deny` \| `require_review` |
| `agentplatform.policy.reasons` | Platform | recommended | Array of short reason codes. Free-form strings are rejected by the conformance contract. | `["pii-tier-above-tool"]` |
| `error.type` | OTel core | required on deny | Error class when `otel.status_code = ERROR`. | `PolicyDenied` |

Policy spans do not emit cost or token attributes. If they do, the conformance contract fails the trace.

#### Span category E — `mcp.list_tools` / `mcp.get_tool` (registry lookup)

Treat as plain RPC spans with platform scope. The GenAI `tool.*` attributes do not apply because no tool is executed — only looked up.

| Attribute | Namespace | Required? | Meaning | Example |
|---|---|---|---|---|
| `agentplatform.mcp.operation` | Platform | required | Registry operation. | `list_tools` |
| `agentplatform.mcp.registry` | Platform | required | Registry identifier. | `mcp://internal-primary` |
| `agentplatform.mcp.cache.status` | Platform | recommended | Registry-cache outcome. | `hit` \| `miss` |

### 2.4 Metrics derived from these attributes

The platform emits metrics derived from the same vocabulary so dashboards and spans share a schema. Metric names below use the OpenTelemetry GenAI metric conventions where defined; the `agentplatform.*` metrics are platform-scoped. Dashboards built on these metrics live in [[exercise-04-fleet-cost-and-latency-dashboard]].

| Metric name | Instrument | Unit | Core attributes |
|---|---|---|---|
| `gen_ai.client.token.usage` | histogram | `{token}` | `gen_ai.system`, `gen_ai.request.model`, `gen_ai.operation.name`, `gen_ai.token.type` (`input`\|`output`) |
| `gen_ai.client.operation.duration` | histogram | `s` | `gen_ai.system`, `gen_ai.request.model`, `gen_ai.operation.name`, `error.type` (on failure) |
| `agentplatform.agent.run.duration` | histogram | `s` | `gen_ai.agent.name`, `agentplatform.tenant.id`, `agentplatform.agent.build_ref`, `agentplatform.run.outcome` |
| `agentplatform.agent.cost.usd` | counter | `USD` | `gen_ai.agent.name`, `agentplatform.tenant.id`, `agentplatform.gateway.route`, `gen_ai.request.model` |
| `agentplatform.tool.calls` | counter | `{call}` | `gen_ai.tool.name`, `agentplatform.tool.outcome`, `agentplatform.tool.sandbox.profile` |

High-cardinality attributes (`gen_ai.conversation.id`, `gen_ai.response.id`, `gen_ai.tool.call.id`, `agentplatform.agent.build_ref`) are span-only. They do **not** appear on metrics — attaching them explodes the metric cardinality and breaks any aggregation in Prometheus/OTel SDK memory. The conformance test rejects metrics that carry any attribute from the span-only list.

### 2.5 Content capture (prompts, outputs, tool payloads)

Content capture is governed, not encouraged. The rules:

1. **Default-off.** The OpenTelemetry GenAI conventions make content-capture opt-in. The platform sets the capture environment to off by default (`OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=false`) and overrides to `true` only for pre-authorized environments and `policy_class` values that allow it.
2. **Reference, do not embed.** When capture is enabled, span attributes carry **digests** (`sha256:...`), not text. Full payloads live in the trace/replay store from `mod-407` exercise 03, redacted to the tier set by `agentplatform.policy_class`.
3. **No plaintext in metrics.** Metrics never carry content attributes regardless of the capture flag.
4. **Schema parity.** The trace blob referenced by a digest must conform to the `mod-407` trace schema so replay is possible. The conformance contract in exercise-03 checks that every captured digest is resolvable.

The capture attributes themselves follow the OTel GenAI convention names: `gen_ai.input.messages`, `gen_ai.output.messages`, `gen_ai.system_instructions`. When used, each value is a short JSON pointer: `{"digest": "sha256:...", "store": "trace-blob://..."}`. The free-form string form defined by the convention is rejected by the conformance contract — the platform requires the reference form so a reader without blob-store access sees only a digest.

### 2.6 Worked attribute set on the reference run

For the reference run of `support-triage` in §2.1, the attribute values on the root `invoke_agent` span look like this (illustrative values; a reviewer should be able to reconstruct an equivalent set from the mapping table above):

```json
{
  "span.name": "invoke_agent support-triage",
  "span.kind": "INTERNAL",
  "attributes": {
    "gen_ai.operation.name": "invoke_agent",
    "gen_ai.agent.id":        "agent_01HC2Q9R8K4W7E",
    "gen_ai.agent.name":      "support-triage",
    "gen_ai.agent.description": "Classifies inbound support tickets and opens follow-ups.",
    "gen_ai.conversation.id": "conv_01HC2Q9R8K5XJK",

    "agentplatform.tenant.id":          "tenant_acme",
    "agentplatform.agent.build_ref":    "sha256:a3c4b1f2ee...",
    "agentplatform.policy_class":       "pii-tier-2",
    "agentplatform.run.outcome":        "success",

    "service.name":            "agent-runtime",
    "service.version":         "7.11.0",
    "deployment.environment.name": "prod-eu-west-1"
  }
}
```

A corresponding `chat` span for the `Plan` step:

```json
{
  "span.name": "chat gpt-pinned-v1",
  "span.kind": "CLIENT",
  "attributes": {
    "gen_ai.operation.name":  "chat",
    "gen_ai.system":          "openai",
    "gen_ai.request.model":   "gpt-pinned-v1",
    "gen_ai.response.model":  "gpt-pinned-v1-2026-10-01",
    "gen_ai.response.id":     "resp_01HC2Q9R8KBVNZ",
    "gen_ai.response.finish_reasons": ["tool_calls"],
    "gen_ai.request.temperature": 0.0,
    "gen_ai.request.max_tokens":  1024,
    "gen_ai.request.seed":        42,
    "gen_ai.usage.input_tokens":  842,
    "gen_ai.usage.output_tokens": 173,

    "agentplatform.gateway.route":         "route://primary/openai/gpt-pinned-v1",
    "agentplatform.gateway.cache.status":  "miss",
    "agentplatform.cost.input_usd":        0.00421,
    "agentplatform.cost.output_usd":       0.00346
  }
}
```

And an `execute_tool` span for `knowledge_lookup`:

```json
{
  "span.name": "execute_tool knowledge_lookup",
  "span.kind": "INTERNAL",
  "attributes": {
    "gen_ai.operation.name":   "execute_tool",
    "gen_ai.tool.name":        "knowledge_lookup",
    "gen_ai.tool.call.id":     "call_01HC2Q9R8KCMEA",
    "gen_ai.tool.type":        "function",

    "agentplatform.tool.registry_version": "mcp://kb/1.4.2",
    "agentplatform.tool.sandbox.profile":  "sandbox:no-net-fs-ro",
    "agentplatform.tool.outcome":          "ok",
    "agentplatform.tool.latency_ms":       742
  }
}
```

A reviewer should be able to classify every attribute above to one of three categories: OTel GenAI (name defined upstream), OTel core (resource/error/exception), or `agentplatform.*` (platform extension with no upstream equivalent at this time).

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Attribute namespaces | `gen_ai.*` + OTel core + `agentplatform.*` | Free-form per-team names | Prevents duplicate dialects (`prompt_tokens` vs `input_tokens`) and keeps portability with any OTel-compatible backend. |
| Span-name pattern for LLM calls | `"<operation.name> <model>"` | Service- or endpoint-based names (`openai.chat.completions`) | Matches the OTel GenAI span-name convention, keeps grouping stable across providers, and preserves cardinality. |
| Content capture | Off by default; reference-only when on | On-by-default with inline content | Prompts and outputs are the single biggest source of accidental PII exfiltration into observability backends; aligns with OTel GenAI's opt-in capture semantics. |
| Token counts on spans | `gen_ai.usage.input_tokens` / `output_tokens` | Custom `prompt_tokens` / `completion_tokens` | OTel GenAI standardizes the former; keeping the standard names makes cost attribution portable to any tool that reads GenAI spans. |
| Model identity | Both `gen_ai.request.model` and `gen_ai.response.model` | Only the requested model | Providers may silently re-route to a dated variant; recording both allows regression investigation when an external upgrade changes behavior. |
| Agent identity on root span | `gen_ai.agent.{id,name,description}` + `gen_ai.conversation.id` | Platform-scoped `agentplatform.agent_name` | OTel GenAI already defines agent attributes; using them keeps single-fleet dashboards working across SDKs. |
| Policy spans | Platform namespace only | Force-fit into `gen_ai.*` | No OTel GenAI attribute covers policy engines; inventing a `gen_ai.policy.*` would collide with upstream evolution. |
| High-cardinality fields | Span-only, never on metrics | Allowed on both | Attaching `conversation.id` or `tool.call.id` to metrics explodes cardinality and breaks the SDK's aggregation. |
| Reserved extension prefix | `agentplatform.*` | Reuse `com.example.*` or `app.*` | A single owned prefix makes conformance and migration mechanical: anything starting with `agentplatform.` is ours; anything starting with `gen_ai.` is upstream. |
| Cost attributes | Platform-scoped on `chat` and `execute_tool` spans | Resource-scoped or derived from tokens post-hoc | OTel GenAI does not standardize cost; carrying `agentplatform.cost.*` at emit time lets the gateway's price-at-call-time flow into dashboards without a post-hoc join. |
| Dual-emission window | Emit both standard and platform name for one deprecation window | Rename at a cut-over | Lets `mod-408` migrate dashboards and `mod-407` replay consumers without a lockstep release. |

---

## 4. Validation steps

A mapping passes review when:

1. **Every span the agent emits has a declared category** in §2.3. Spans that fall outside the five categories are either (a) misclassified or (b) a signal that a new category needs to be added to this document before the SDK emits it.
2. **Every attribute on every span is either `gen_ai.*`, an approved OTel core prefix, or `agentplatform.*`.** Anything else fails the conformance contract in [[exercise-03-telemetry-conformance-test-contract]].
3. **Required attributes for the category are present on every span of that category.** Missing a required attribute is a hard fail; missing a recommended attribute surfaces as a warning.
4. **No span-only attributes appear on metrics.** The forbidden list is: `gen_ai.conversation.id`, `gen_ai.response.id`, `gen_ai.tool.call.id`, `agentplatform.agent.build_ref`, `agentplatform.policy.bundle_digest`.
5. **Content attributes are either absent or digest-only.** Any `gen_ai.input.messages`, `gen_ai.output.messages`, or `gen_ai.system_instructions` value that is not a `{"digest": "...", "store": "..."}` reference fails.
6. **Status, outcome, and error type are consistent.** `otel.status_code = ERROR` iff `agentplatform.run.outcome != success` on the root span; `error.type` is set whenever status is ERROR.
7. **Model identity is complete on every LLM call.** Both `gen_ai.request.model` and `gen_ai.response.model` are present; the latter may equal the former but must be emitted explicitly.
8. **Resource attributes are present at the SDK level,** not re-emitted per span: `service.name`, `service.version`, `deployment.environment.name`, `telemetry.sdk.name`, `telemetry.sdk.version`.
9. **Tool-call correlation holds.** Every `execute_tool` span's `gen_ai.tool.call.id` matches a tool-call reference in the parent `chat` span's output messages (when content capture is enabled; otherwise this check is skipped by the conformance contract).

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Namespace discipline | Mixed ad-hoc names | `gen_ai.*` used where known, rest ad-hoc | `gen_ai.*` / OTel core / `agentplatform.*` with no leakage |
| Span-category coverage | Spans unclassified | Some categories declared | Every span maps to a category with required attributes |
| GenAI operation names | Not used | Partially used | `invoke_agent`, `chat`, `execute_tool` used verbatim with the OTel span-name pattern |
| Token and model attributes | Missing or custom names | Tokens present, model partial | `gen_ai.usage.{input,output}_tokens` + both `request.model` and `response.model` on every LLM call |
| Content-capture policy | Inline plaintext in spans | Opt-in flag honored but inline | Opt-in and digest-only; metrics carry no content attributes |
| Cardinality discipline | High-cardinality IDs on metrics | Some leakage | Span-only attributes stay on spans; metrics use low-cardinality keys only |
| Error/outcome consistency | Outcome and status disagree | Partially consistent | `otel.status_code`, `error.type`, `agentplatform.run.outcome` are coherent |
| Policy and tool span mapping | Missing or `gen_ai.*`-forced | Present but incomplete | Policy spans in `agentplatform.*`; tool spans in `gen_ai.*` with sandbox/registry extensions |
| Dual-emission + deprecation plan | Absent | Mentioned | Explicit rule: emit both forms for one deprecation window, then drop the platform form |
| Cross-references to sibling modules | None | Named in prose | Explicit links to `mod-403` registry, `mod-404` sandbox, `mod-405` policy, `mod-406` gateway, `mod-407` trace store |

Pass = 12/20 with no zero on namespace discipline, content-capture policy, or cardinality discipline.

---

## 6. Common mistakes

- **Treating `openai.chat.completions` as a span name.** The OTel GenAI convention pins the span name to `"<operation.name> <model>"` so a dashboard that groups by span name sees `chat gpt-pinned-v1` across providers. Service-prefixed names break that grouping on day one.
- **Using `prompt_tokens` / `completion_tokens`.** These names come from a few provider SDKs; OTel GenAI uses `gen_ai.usage.input_tokens` and `output_tokens`. Mixing the two means every token dashboard query doubles in length and still undercounts.
- **Putting prompt or completion text on span attributes by default.** Observability backends are not a redacted data lake. The OTel GenAI conventions make content capture opt-in for exactly this reason. Default to off; carry digests when on.
- **Attaching `conversation.id` or `tool.call.id` to metrics.** Metrics with per-call identifiers blow past any reasonable cardinality budget. Keep them on spans.
- **Recording `gen_ai.request.model` but not `gen_ai.response.model`.** When a provider silently re-routes to a dated variant you have no way to attribute a behavior change. Emit both, even when they are equal.
- **Inventing `gen_ai.*` extensions.** The `gen_ai.*` namespace belongs to OpenTelemetry. Platform-specific additions go under `agentplatform.*` so an upstream rename cannot shadow them.
- **Forgetting that tools are GenAI spans.** The `execute_tool` operation, `gen_ai.tool.name`, and `gen_ai.tool.call.id` are part of the convention. A platform that emits tool spans with its own schema loses portability for no gain.
- **Treating `error.type` as optional.** On any `otel.status_code = ERROR` span the status alone does not tell the oncall what broke. The OTel core semantic conventions require `error.type` on errored spans.
- **Shadowing `gen_ai.*` with `agentplatform.*`.** If the upstream convention later adds `gen_ai.X`, two teams end up reading two different values. The dual-emission rule exists so the migration is mechanical.

---

## 7. References

Primary standards (normative for the mapping above):

- OpenTelemetry Semantic Conventions for Generative AI — https://opentelemetry.io/docs/specs/semconv/gen-ai/
- OpenTelemetry Semantic Conventions for GenAI spans — https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-spans/
- OpenTelemetry Semantic Conventions for GenAI metrics — https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-metrics/
- OpenTelemetry Resource Semantic Conventions — https://opentelemetry.io/docs/specs/semconv/resource/
- OpenTelemetry General attribute conventions (`error.*`, `exception.*`) — https://opentelemetry.io/docs/specs/semconv/general/

Risk-governance and attack-catalog cross-walks (used only to justify why content capture is default-off and why policy decisions get their own span category):

- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/

Sibling exercises and modules referenced by the mapping:

- [[exercise-02-cross-plane-distributed-trace-propagation]] — how the trace context that carries these attributes crosses the runtime / gateway / sandbox / policy boundaries.
- [[exercise-03-telemetry-conformance-test-contract]] — the machine-checked contract that enforces this mapping on every build.
- [[exercise-04-fleet-cost-and-latency-dashboard]] — the dashboards built on the metrics in §2.4.
- `mod-403` MCP tool registry (origin of `agentplatform.tool.registry_version`).
- `mod-404` sandboxed execution plane (origin of `agentplatform.tool.sandbox.profile`).
- `mod-405` tool and permission policy plane (origin of `agentplatform.policy.*`).
- `mod-406` model gateway and routing (origin of `agentplatform.gateway.*` and `agentplatform.cost.*`).
- `mod-407` evaluation platform and regression gating, exercise 03 (trace/replay store that stores the content payloads referenced by digest).
