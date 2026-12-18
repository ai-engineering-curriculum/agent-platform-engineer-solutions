# Exercise 02 — Cross-Plane Distributed Trace Propagation (Solution)

> Module: `mod-408-observability-and-opentelemetry-for-agents`
> Type: design + implementation exercise (worked propagation contract + reference wiring + decision rationale + rubric)

---

## 1. Solution overview

An agent run is already distributed across at least five processes before anyone writes the first dashboard:

1. **Agent runtime** — orchestrates the run, schedules tool calls, handles retries (`mod-402`).
2. **MCP tool registry and gateway** — resolves tool identifiers to concrete adapters (`mod-403`).
3. **Sandboxed execution plane** — isolates tool execution, usually in a container or micro-VM with locked-down egress (`mod-404`).
4. **Policy plane** — evaluates permission / safety policies (`mod-405`).
5. **Model gateway** — picks a provider, caches prompts, bills the tenant (`mod-406`).

If each plane starts its own trace, every dashboard query turns into a reconstruction project. The platform's observability promise — "one trace ID for one agent run" — only holds if **trace context propagates across every one of those boundaries** correctly. This exercise defines that propagation contract: the wire format, the propagators, the baggage policy, and the wiring for each boundary type.

The deliverable is:

- A **propagation contract** (which headers, which fields, who is allowed to add them, who is allowed to read them).
- A **baggage policy** (what business context travels with the span, what doesn't, and why cross-tenant leakage is a hard failure).
- Reference **wiring** for each cross-plane boundary type in pseudocode (HTTP, gRPC, OTLP, queue/stream, and sandbox entrypoint).
- A **conformance view** so [[exercise-03-telemetry-conformance-test-contract]] can verify propagation end-to-end.

The contract follows the OpenTelemetry specification's **W3C-first** default: `tracecontext` is the primary propagator, `baggage` is secondary, and legacy propagators (B3, Jaeger) are only enabled for specific inbound edges where an external caller cannot send W3C.

---

## 2. Worked implementation

### 2.1 The planes and their boundary types

```
                    ┌──────────────────────────┐
                    │  external caller         │  HTTP (W3C traceparent)
                    └────────────┬─────────────┘
                                 │
                        ┌────────▼─────────┐
                        │  agent runtime   │   in-process spans, HTTP + gRPC egress
                        └──┬───────┬─────┬─┘
             HTTP          │       │     │        OTLP export to collector
         ┌──────────────┐  │       │     │      ┌────────────────────┐
         │ policy plane │◄─┘       │     ├──────► otel collector     │
         └──────────────┘          │     │      └────────────────────┘
                                   │     │
                      queue/stream │     │ gRPC
                                   │     ▼
                         ┌─────────▼────────┐
                         │  model gateway    │ HTTP egress to provider
                         └───────────────────┘
                                   │
                          sandbox exec (no network egress for most profiles)
                         ┌───────────────────┐
                         │ sandboxed tool    │
                         └───────────────────┘
```

Six boundary types appear in that diagram. Each needs an explicit propagation strategy; they are not interchangeable.

| Boundary | Transport | Propagator | Notes |
|---|---|---|---|
| External HTTP in | HTTP/1.1 or HTTP/2 | `tracecontext` + `baggage` | Accept but do not trust inbound baggage; see §2.4. |
| Runtime → policy / registry / gateway | HTTP/gRPC | `tracecontext` + `baggage` | Internal; baggage policy is enforced but preserved. |
| Runtime → async queue (e.g., long-running tool) | Kafka / SQS / NATS | `tracecontext` + `baggage` as message headers | Use message headers, not payload fields. |
| Runtime → sandbox exec | Local socket / stdio | Environment-variable channel for `traceparent` and allowlisted baggage keys | The sandbox usually has no outbound network; the parent ID still needs to cross. |
| Sandbox → runtime (callback) | Response channel only | Child spans are serialized back as span events | The sandbox cannot export spans directly; the runtime stitches them in. |
| OTLP export → collector | gRPC/HTTP | OTLP framing (not a propagator) | Propagation ends at the collector; the collector does not forward context. |

### 2.2 Wire format — W3C Trace Context

The platform uses the W3C Trace Context HTTP headers verbatim:

- `traceparent` — single line, four hex-encoded fields separated by hyphens:

  ```
  traceparent: 00-<trace-id (32 hex)>-<parent-id (16 hex)>-<flags (2 hex)>
  ```

  `version = 00`, `flags = 01` for sampled, `flags = 00` for not sampled. The platform treats any unknown version prefix as if it were `00` and still extracts the trace-id and parent-id (per spec); it never reflects an unknown version.

- `tracestate` — comma-separated list of vendor-scoped key-value pairs. The platform's internal entries use a reserved vendor key `agentplatform` whose value is a compact JSON object encoded per the spec's vendor-key rules (ASCII only, no equals/comma in values, max 256 chars per entry, max 32 entries overall). Vendor keys the platform does not own are preserved but never read.

Example header pair on an internal HTTP call from the runtime to the model gateway:

```
traceparent: 00-9f1a0c7a2b4e6d8f10112233445566aa-c0ffee1234567890-01
tracestate: agentplatform=t:tenant_acme;r:route-primary-01HC
```

The `tracestate` payload above carries only platform-internal routing hints — never customer or user content. Baggage, not tracestate, carries business context.

### 2.3 Baggage policy

Baggage (`baggage: key1=value1,key2=value2`) is the mechanism for business context that span attributes alone cannot carry — e.g., tenant, policy class, agent build ref. Baggage is powerful and dangerous in equal measure: it travels transparently across every HTTP boundary, so a careless implementation leaks private IDs into third-party telemetry.

**Allowlist.** Only these baggage keys are allowed on the wire inside the platform. Everything else is stripped at the egress boundary.

| Key | Added by | Consumed by | Purpose |
|---|---|---|---|
| `agentplatform.tenant.id` | Runtime at run start | Every downstream plane | Cost attribution, data residency, policy scoping |
| `agentplatform.agent.name` | Runtime at run start | Collector attribute enrichment | Low-cardinality grouping |
| `agentplatform.agent.build_ref` | Runtime at run start | Replay / incident forensics | Trace replay in `mod-407` |
| `agentplatform.policy_class` | Runtime at run start | Policy plane, sandbox entrypoint | Enforces tier-appropriate tool behavior |
| `agentplatform.run.id` | Runtime at run start | Trace store, replay | Primary replay key |

**Forbidden baggage.** The following must never be put in baggage, and the egress filter drops them regardless of what intermediate code adds:

- End-user identifiers (customer IDs, email, phone).
- Session or auth tokens (bearer, JWT, cookie).
- Prompt / tool payload content or digests of it (digests live on span attributes, not baggage).
- Model provider API keys, routing credentials, or policy-bundle contents.

**Direction rules.**

- **External inbound.** The platform accepts `traceparent` and `tracestate` from external callers to preserve end-to-end traces, but it **strips all inbound `baggage`** and reconstructs the allowlisted baggage from authenticated context (tenant from the auth principal, agent from the route). This prevents an upstream caller from forging `agentplatform.tenant.id`.
- **External outbound** (model provider, external tools reached via the gateway). The egress filter strips **all** `baggage` and emits only `traceparent` and `tracestate`. The provider has no business consuming `agentplatform.tenant.id`.
- **Internal.** Allowlisted baggage flows unmodified; unknown keys are dropped at every receive boundary.

### 2.4 Propagators configured in the SDK

Every service in the fleet configures its OpenTelemetry SDK with the following propagator chain. The W3C propagators are the OpenTelemetry default; the platform disables all others by default and enables them only on specific inbound edges by overriding the environment variable per-service.

```
# Default for every platform service
OTEL_PROPAGATORS=tracecontext,baggage

# Only the external-ingress edge (may receive legacy headers from partner callers)
OTEL_PROPAGATORS=tracecontext,baggage,b3,b3multi
```

When legacy propagators are enabled, their output is normalized: the inbound B3 context is extracted and then re-injected downstream as W3C `tracecontext`. The platform never emits B3 on outbound hops.

### 2.5 Reference wiring

The snippets below are illustrative pseudocode. They are deliberately close to the OpenTelemetry SDK shapes so a reader can map them to their language's SDK (Python, TS/JS, Go, Java).

#### 2.5.1 Runtime entrypoint (external HTTP in)

```python
# agent-runtime: FastAPI / Flask / Express equivalent
from opentelemetry import context, trace, baggage
from opentelemetry.propagate import extract, inject

tracer = trace.get_tracer("agent-runtime")

@app.post("/v1/agents/{agent_name}/invoke")
def invoke(agent_name: str, request):
    # 1. Extract upstream trace context from headers. BAGGAGE FROM
    #    EXTERNAL CALLERS IS NOT TRUSTED; we strip it and rebuild
    #    from the authenticated principal below.
    upstream_ctx = extract(request.headers)
    upstream_ctx = _strip_all_baggage(upstream_ctx)

    # 2. Reconstruct allowlisted baggage from authenticated context.
    principal = auth.resolve(request)
    ctx = baggage.set_baggage("agentplatform.tenant.id",      principal.tenant_id,   context=upstream_ctx)
    ctx = baggage.set_baggage("agentplatform.agent.name",     agent_name,            context=ctx)
    ctx = baggage.set_baggage("agentplatform.agent.build_ref", agents.build_ref(agent_name), context=ctx)
    ctx = baggage.set_baggage("agentplatform.policy_class",   principal.policy_class, context=ctx)
    ctx = baggage.set_baggage("agentplatform.run.id",         generate_run_id(),      context=ctx)

    # 3. Start the root agent span per exercise-01 mapping.
    with tracer.start_as_current_span(
        f"invoke_agent {agent_name}",
        context=ctx,
        kind=trace.SpanKind.INTERNAL,
        attributes={
            "gen_ai.operation.name": "invoke_agent",
            "gen_ai.agent.name":     agent_name,
            # ...remaining required attributes from exercise-01 §2.3
        },
    ) as span:
        return run_agent(request)
```

Two invariants here:

- The baggage the rest of the fleet sees is constructed from the server's authenticated context, not from what the client sent.
- The root span's `traceparent` reuses the upstream trace-id if present (enabling end-to-end tracing), but the parent-id becomes this span's id for downstream hops.

#### 2.5.2 Internal HTTP call (runtime → policy plane)

```python
# Standard OTel HTTP-client instrumentation handles injection,
# but the egress filter below enforces the baggage allowlist.
def call_policy_plane(request_body):
    carrier = {}
    inject(carrier)                     # writes traceparent + tracestate + baggage
    carrier = _enforce_baggage_allowlist(carrier)

    with tracer.start_as_current_span(
        "policy.evaluate open_ticket",
        kind=trace.SpanKind.CLIENT,
        attributes={"agentplatform.policy.engine": "opa"},
    ):
        return http_client.post("https://policy.internal/evaluate",
                                headers=carrier, json=request_body)
```

The allowlist filter is a pure function; a unit test covers it in [[exercise-03-telemetry-conformance-test-contract]].

#### 2.5.3 Async queue (runtime → long-running tool worker)

OpenTelemetry's messaging conventions put trace context in message *headers*, not in the payload. The platform follows that convention with Kafka headers / SQS message attributes / NATS headers depending on the broker.

```python
def enqueue_long_running_tool(tool_call):
    headers = {}
    inject(headers)
    headers = _enforce_baggage_allowlist(headers)

    with tracer.start_as_current_span(
        f"execute_tool {tool_call.name}",
        kind=trace.SpanKind.PRODUCER,
        attributes={
            "gen_ai.operation.name": "execute_tool",
            "gen_ai.tool.name":      tool_call.name,
            "gen_ai.tool.call.id":   tool_call.id,
            "messaging.system":      "kafka",
            "messaging.destination.name": "tool-work",
        },
    ):
        kafka.produce(
            topic="tool-work",
            key=tool_call.id,
            value=tool_call.serialize(),
            headers=[(k, v.encode("ascii")) for k, v in headers.items()],
        )
```

The consumer (the tool worker) extracts the headers and starts a `CONSUMER`-kind span as the child of the producer's span.

#### 2.5.4 Sandbox entrypoint (runtime → sandboxed tool)

The sandbox usually has no outbound network: it cannot post spans to a collector and it cannot reach the policy plane. The sandbox's execution still needs the parent trace context so when the runtime stitches the result back it can emit a child span with the correct parent.

Two mechanisms:

1. **Context in.** `traceparent` and the allowlisted baggage keys are injected as environment variables on the sandbox process (never in the tool's argv, which may be logged).

   ```
   OTEL_TRACE_CONTEXT_TRACEPARENT=00-9f1a0c7a2b4e...-c0ffee...-01
   OTEL_TRACE_CONTEXT_TRACESTATE=agentplatform=t:tenant_acme;...
   AGENTPLATFORM_BAGGAGE_B64=<base64 of allowlisted baggage>
   ```

2. **Spans out.** The sandbox process builds its own in-process spans but exports them to **stdout as a line-delimited OTLP-compatible record**. The runtime parses those records on sandbox exit, re-parents them under the `execute_tool` span, and ships them through its own exporter.

   This is how the platform preserves the single-trace invariant across a boundary where the child cannot speak to the collector.

#### 2.5.5 Model-gateway → external provider

The gateway makes an outbound HTTPS call to a model provider. The egress filter removes all `baggage`; `traceparent` and `tracestate` are preserved so providers that participate in trace context (and there are a few that do) can correlate on their side.

```python
def call_provider(req):
    carrier = {}
    inject(carrier)
    carrier = _strip_all_baggage(carrier)   # external egress

    with tracer.start_as_current_span(
        f"chat {req.model}",
        kind=trace.SpanKind.CLIENT,
        attributes={
            "gen_ai.operation.name": "chat",
            "gen_ai.system":         req.provider,
            "gen_ai.request.model":  req.model,
        },
    ) as span:
        resp = http_client.post(req.url, headers=carrier, json=req.payload)
        span.set_attribute("gen_ai.response.model", resp.model_version)
        span.set_attribute("gen_ai.usage.input_tokens",  resp.usage.input_tokens)
        span.set_attribute("gen_ai.usage.output_tokens", resp.usage.output_tokens)
        return resp
```

### 2.6 Sampling

The platform uses **parent-based sampling** so that every downstream plane honors the sampling decision made at the root. The collector-side applies **tail-based sampling** so that error-bearing or expensive runs are always kept regardless of the head decision.

- Head sampler at the root: `ParentBased(root=TraceIdRatioBased(0.1))` for background traffic; `AlwaysOn` for runs flagged by eval, incidents, or `agentplatform.policy_class in {pii-tier-2+}`.
- Tail sampler at the collector: keep when any span has `otel.status_code = ERROR`, `agentplatform.run.outcome != success`, `agentplatform.cost.*_usd` above a threshold, or `agentplatform.policy.decision in {deny, require_review}`.

The parent-based sampler is critical for the sandbox path: the sandbox cannot make an independent sampling decision because it has no collector. It inherits the sampled flag from `traceparent`.

### 2.7 Egress filter — reference implementation

```python
_INTERNAL_BAGGAGE_ALLOWLIST = {
    "agentplatform.tenant.id",
    "agentplatform.agent.name",
    "agentplatform.agent.build_ref",
    "agentplatform.policy_class",
    "agentplatform.run.id",
}

def _enforce_baggage_allowlist(carrier: dict[str, str]) -> dict[str, str]:
    """Filter the `baggage` header to allowlisted keys only."""
    out = dict(carrier)
    raw = out.get("baggage")
    if not raw:
        return out
    kept = []
    for entry in raw.split(","):
        k, _, _v = entry.strip().partition("=")
        if k in _INTERNAL_BAGGAGE_ALLOWLIST:
            kept.append(entry.strip())
    if kept:
        out["baggage"] = ",".join(kept)
    else:
        out.pop("baggage", None)
    return out

def _strip_all_baggage(carrier: dict[str, str]) -> dict[str, str]:
    out = dict(carrier)
    out.pop("baggage", None)
    return out
```

The filter is deliberately dumb: it is a pure function on the header dict so the conformance contract in exercise-03 can fuzz it.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Primary propagator | W3C `tracecontext` + `baggage` | B3 as default | W3C is the OpenTelemetry default and the only propagation spec published as a W3C Recommendation; keeps the platform interoperable with every modern tracing backend. |
| Legacy propagator strategy | Accept inbound on a specific edge, never emit outbound | Accept and re-emit B3 everywhere | Accepting B3 at the edge preserves partner traces; re-emitting it internally would double every header and keep two parallel contexts alive. |
| Baggage allowlist | Hard allowlist, drop everything else | Deny-list of known-bad keys | A deny-list is exhaustive-by-prayer. An allowlist means new keys require a deliberate code change and a conformance-test update. |
| External inbound baggage | Stripped and reconstructed from auth | Trusted when signed | No cross-tenant trust boundary is safe when the tenant ID can be set by the client. Rebuilding from the server's authenticated principal is the only configuration that cannot be bypassed. |
| External outbound baggage | Stripped entirely | Preserved | Providers and third-party tools have no business receiving `agentplatform.tenant.id`; stripping removes a whole category of data-handling-review work. |
| Sandbox propagation channel | Environment variables | Command-line arguments | Argv is often logged; env vars are process-local. |
| Sandbox export | Stdout OTLP records parsed by parent | Direct collector export from sandbox | Sandbox network policy (mod-404) prohibits outbound traffic; stitching on exit keeps the trace model honest. |
| Sampling | Parent-based head + tail-based collector | Independent head sampler per plane | Independent sampling produces incomplete traces that look worse than no traces at all. |
| Tracestate contents | Low-cardinality routing hints only | Prompt/tool/user context | Tracestate crosses external boundaries and is strictly ASCII-capped; business context belongs in baggage (internal) and span attributes (durable). |
| Messaging context | Message headers, not payload | Embed in payload JSON | OpenTelemetry's messaging convention is explicit about headers; payload embedding couples telemetry to schema evolution and breaks binary formats. |

---

## 4. Validation steps

A propagation design passes review when:

1. **W3C-first SDK configuration.** Every service sets `OTEL_PROPAGATORS=tracecontext,baggage` as its default. Services that enable legacy propagators do so explicitly and are listed in the runbook.
2. **Root-span invariant.** For every agent run, exactly one span has `gen_ai.operation.name=invoke_agent` and no in-tenant parent. Orphan `execute_tool`, `chat`, or `policy.evaluate` spans without a reachable root are a hard fail in the conformance contract.
3. **End-to-end trace ID.** For a traced run that crosses runtime → policy → gateway → provider → sandbox, every span has the same `trace-id` extracted from `traceparent`.
4. **Allowlist discipline.** Every egress boundary (HTTP client, queue producer, sandbox exec) applies the allowlist/strip filter. An inbound call with a forbidden baggage key is dropped silently; a telemetry event `agentplatform.propagation.baggage_dropped_count` records the drop.
5. **No external baggage emission.** External HTTP calls to model providers contain `traceparent` and (optionally) `tracestate`; they contain no `baggage` header.
6. **Sandbox stitching.** Spans produced inside a sandbox arrive at the collector with the sandbox's `execute_tool` as the parent; they do not arrive as independent traces with their own trace-id.
7. **Parent-based sampling honored.** When `traceparent` has `flags=01`, every span created downstream is recorded and exported; `flags=00` suppresses recording end-to-end.
8. **Tail-based keep conditions documented.** The collector config captures the keep set (error status, non-success outcome, cost-above-threshold, policy deny / require_review) and the sampling policy is versioned alongside the propagation contract.
9. **Legacy edge is isolated.** B3 inbound acceptance is restricted to the external-ingress edge service; no internal service accepts B3. A test fires a B3-only request at an internal service and expects the ingress service, not the internal service, to normalize it.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Propagator discipline | Ad-hoc headers / vendor-specific | W3C configured on most services | W3C default everywhere; legacy enabled only at documented edges |
| Baggage allowlist | None | Allowlist defined but not enforced | Allowlist enforced at every egress with a counter telemetry |
| Trust boundary at external ingress | Baggage trusted as-is | Partially filtered | All inbound baggage stripped; rebuilt from authenticated context |
| External egress safety | `baggage` reaches providers | Reduced but present | Every external egress strips `baggage` entirely |
| Sandbox propagation | No context carried | Context via argv or payload | Context via env vars; spans stitched on exit |
| Messaging context | In payload fields | Partially headers | Standard OpenTelemetry message-header convention |
| Sampling | Independent per plane | Parent-based head only | Parent-based head + tail-based collector with documented keep set |
| Root-span invariant | Orphan spans common | Occasional orphans | One root per run; conformance test asserts it |
| Legacy propagator strategy | B3 everywhere | B3 accepted broadly | B3 only on documented edges, never re-emitted |
| Observability of the plane itself | None | Ad-hoc logs | `agentplatform.propagation.baggage_dropped_count`, orphan-span counter, legacy-context counter |

Pass = 12/20 with no zero on propagator discipline, baggage allowlist, trust boundary at external ingress, or external egress safety.

---

## 6. Common mistakes

- **Trusting inbound baggage.** The upstream `baggage` header is "attacker-controlled" by definition. Any decision — rate limits, pricing, policy class — that keys off an unfiltered inbound baggage key is cross-tenant-leakable. Strip and rebuild.
- **Leaking baggage to model providers.** The baggage header travels silently through most HTTP clients. Without an explicit strip step on external egress, `agentplatform.tenant.id` ends up in third-party logs.
- **Starting a new trace in every service.** A "new trace per service" architecture looks tidy but makes cross-plane investigation impossible. The root span starts at the runtime and nowhere else.
- **Sampling independently per service.** If the runtime samples a trace out but the gateway samples it in, the gateway's spans arrive orphaned and the collector drops them anyway. Use parent-based sampling.
- **Putting PII in tracestate.** Tracestate is ASCII-only, size-capped, and crosses every boundary tracecontext does. It is a vendor-routing channel, not a payload. Keep it to low-cardinality identifiers and never to end-user content.
- **Omitting the sandbox path.** Teams propagate context fine across HTTP and then forget that the sandbox has no network. The result is tool-execution spans that are stranded in a separate trace.
- **Argv-based context.** Passing `traceparent` on the command line looks fine in dev and shows up in audit logs in prod. Use environment variables with a documented name.
- **Legacy propagators left on in all services.** Enabling B3 "just in case" doubles the parse cost and leads to two propagators disagreeing when both headers are present. Enable only where needed.
- **Trusting the collector to fix bad spans.** Tail sampling can keep interesting traces; it cannot reconstruct a missing parent-id. Do the propagation work at the SDK edges.
- **No observability of propagation itself.** When traces break, the first question is "where did the context die?" Counters for `baggage_dropped`, `orphan_span`, and `legacy_context_normalized` make that question answerable.

---

## 7. References

Primary standards (normative for the wire format and propagator behavior):

- W3C Trace Context — https://www.w3.org/TR/trace-context/
- W3C Baggage — https://www.w3.org/TR/baggage/
- OpenTelemetry Specification — Propagators API — https://opentelemetry.io/docs/specs/otel/context/api-propagators/
- OpenTelemetry Specification — SDK Environment Variables (propagator config) — https://opentelemetry.io/docs/specs/otel/configuration/sdk-environment-variables/
- OpenTelemetry Semantic Conventions for Messaging (trace context in message headers) — https://opentelemetry.io/docs/specs/semconv/messaging/
- OpenTelemetry Semantic Conventions for Generative AI — https://opentelemetry.io/docs/specs/semconv/gen-ai/

Secondary (sampling + collector):

- OpenTelemetry Sampling — https://opentelemetry.io/docs/concepts/sampling/
- OpenTelemetry Collector — tail-sampling processor — https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/tailsamplingprocessor

Risk-governance cross-walks (justify why inbound baggage is not trusted and outbound baggage is stripped):

- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/

Sibling exercises and modules referenced by this propagation contract:

- [[exercise-01-otel-genai-attribute-mapping-for-an-agent]] — the attribute schema carried on the spans whose context this exercise propagates.
- [[exercise-03-telemetry-conformance-test-contract]] — the test harness that asserts end-to-end propagation on every build.
- [[exercise-04-fleet-cost-and-latency-dashboard]] — the dashboards that only work if the trace ID is the same across the fleet.
- `mod-402` agent runtime (origin of the root `invoke_agent` span).
- `mod-403` MCP registry (one of the internal HTTP hops).
- `mod-404` sandboxed execution plane (why env-variable context and stdout OTLP stitching are needed).
- `mod-405` policy plane (consumes `agentplatform.policy_class` baggage).
- `mod-406` model gateway (strips baggage before external provider egress).
