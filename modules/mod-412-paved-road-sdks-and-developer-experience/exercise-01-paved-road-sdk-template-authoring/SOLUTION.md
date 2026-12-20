# Exercise 01 — Paved-Road SDK and Template Authoring (Solution)

> Module: `mod-412-paved-road-sdks-and-developer-experience`
> Type: implementation exercise (runnable SDK + framework adapter + manifest + Copier template + rubric)

---

## 1. Solution overview

A paved-road SDK is a shape, not a sample. A sample repo is forked and drifts the day the first upstream framework rev lands; a shape is imported, and the drift lives in a thin, well-versioned adapter the platform owns. The deliverable in this exercise is the piece that makes the distinction concrete: a Python package exposing one platform-owned interface, at least one framework adapter against it, a compile-time manifest that keys every build to a git revision, and a Copier template that scaffolds a working agent from the SDK.

Three design pressures shape the output:

- **Framework-neutral surface.** The interface types are platform types. A `from anthropic import ...` in a product-team repo is a paved-road regression — not because Anthropic is bad, but because the moment one tenant imports a framework-native type outside an adapter, the paved road cannot absorb an upstream rename without breaking every tenant. The adapter boundary is where framework change lands.
- **Compose-not-replace.** The SDK does not implement sessions ([[mod-402]]), tool resolution ([[mod-403]]), sandboxing ([[mod-404]]), policy ([[mod-405]]), model routing ([[mod-406]]), eval fixtures ([[mod-407]]), semantic conventions ([[mod-408]]), A2A ([[mod-409]]), SLIs ([[mod-410]]), or guardrails ([[mod-411]]). It composes them behind a single call so a product engineer gets all eleven planes with `class WriterAgent(AnthropicAgentAdapter, PavedRoadAgent)`.
- **Measurable adoption.** Every scaffolded repo emits an `AgentRevision` manifest on every build. The manifest is the keyed record that [[exercise-03-adoption-metric-dashboard]] counts over and [[exercise-04-deprecation-ladder-and-migration-playbook]] compares against. No manifest, no adoption number.

The deliverable has five parts in the exercise brief; this solution organises them as: the package (§2.1–§2.5), the adapter (§2.6), the manifest (§2.7), the Copier template (§2.8), and the README notes (§2.9). The worked code is illustrative — a reference against which a submission can be checked — and version pins against specific framework releases are tagged for verification on package.

---

## 2. Worked implementation

### 2.1 Package layout

```
paved_road_agent/
├── __init__.py
├── interface.py          # PavedRoadAgent Protocol, platform types
├── types.py              # Message, TurnEvent, ToolInvocation, AgentInput, AgentOutput, SessionState
├── decorator.py          # @agent(...) — compile-time metadata capture
├── manifest.py           # build_manifest(), validate(), write_manifest()
├── schemas/
│   └── agent-revision-v1.json
├── instrumentation/
│   ├── __init__.py       # gen_ai_span, _platform_attributes, record_tool_call, emit_reliability_record
│   └── semconv.py        # attribute-name constants pinned to OTel GenAI semconv rev
├── hooks/
│   ├── safety.py         # safety_input_filter, safety_output_validator, safety_tool_invocation_hook
│   ├── policy.py         # policy_check
│   └── tooling.py        # resolve_tool
├── adapters/
│   ├── __init__.py
│   └── anthropic.py      # AnthropicAgentAdapter (reference adapter)
└── tests/
    ├── test_conformance.py
    ├── test_adapter_anthropic.py
    └── test_scaffold_no_leaks.py

templates/
└── agent-chat-anthropic/
    ├── copier.yml
    └── template/         # the Copier template body (see §2.8)
```

### 2.2 The platform interface

```python
# paved_road_agent/interface.py
from __future__ import annotations
from typing import AsyncIterator, Protocol, runtime_checkable
from .types import (
    AgentManifest,
    AgentInput,
    AgentOutput,
    TurnEvent,
    ToolInvocation,
    SessionState,
)


@runtime_checkable
class PavedRoadAgent(Protocol):
    """Platform-owned paved-road agent interface. Framework adapters implement this."""

    manifest: AgentManifest

    async def run(self, input: AgentInput, session: SessionState) -> AgentOutput: ...

    async def stream(
        self, input: AgentInput, session: SessionState
    ) -> AsyncIterator[TurnEvent]: ...

    # Lifecycle hooks. Adapter calls these at turn/tool boundaries.
    async def before_turn(self, session: SessionState, input: AgentInput) -> None: ...
    async def after_turn(self, session: SessionState, output: AgentOutput) -> None: ...
    async def before_tool_call(
        self, session: SessionState, invocation: ToolInvocation
    ) -> None: ...
    async def after_tool_call(
        self, session: SessionState, invocation: ToolInvocation
    ) -> None: ...
    async def on_error(self, session: SessionState, exc: BaseException) -> None: ...
```

Three load-bearing properties:

1. **No framework-native types.** `AgentInput`, `AgentOutput`, `TurnEvent`, `ToolInvocation`, `SessionState`, `AgentManifest` are all defined in `paved_road_agent.types`. The Protocol is testable with `isinstance(instance, PavedRoadAgent)` because of `@runtime_checkable`.
2. **`stream` is primary; `run` is derived.** Adapters implement `stream`; a mixin in the package implements `run` on top (collect events, return the last `final_response`). This matches every supported framework's native shape — Anthropic's `streaming()`, OpenAI Agents SDK's `Runner.run_streamed`, Google ADK's `Runner.run_async`, Microsoft Agent Framework's `run_stream`, LangGraph's `astream`.
3. **Session is passed in.** The runtime ([[mod-402]]) owns session lifecycle; the agent manipulates state through `SessionState`. This is what lets the runtime do checkpoint, resume, and cancellation without the agent code noticing.

### 2.3 Platform types

```python
# paved_road_agent/types.py
from __future__ import annotations
from dataclasses import dataclass, field
from enum import Enum
from typing import Any


@dataclass(frozen=True)
class Message:
    role: str                # "user" | "assistant" | "system" | "tool"
    content: str
    name: str | None = None  # tool name when role == "tool"


@dataclass(frozen=True)
class AgentInput:
    user_message: str
    attachments: tuple[dict[str, Any], ...] = ()
    metadata: dict[str, Any] = field(default_factory=dict)


@dataclass(frozen=True)
class AgentOutput:
    text: str
    structured: dict[str, Any] | None = None
    tool_calls: tuple["ToolInvocation", ...] = ()
    usage: dict[str, int] = field(default_factory=dict)  # input_tokens, output_tokens


class TurnEventKind(str, Enum):
    MESSAGE_DELTA = "message_delta"
    TOOL_CALL = "tool_call"
    TOOL_RESULT = "tool_result"
    FINAL_RESPONSE = "final_response"
    ERROR = "error"


@dataclass(frozen=True)
class TurnEvent:
    kind: TurnEventKind
    text: str | None = None
    tool: "ToolInvocation | None" = None
    error: str | None = None


@dataclass(frozen=True)
class ToolInvocation:
    name: str
    arguments: dict[str, Any]
    result: Any | None = None
    duration_ms: int | None = None


@dataclass
class SessionState:
    """Mod-402 SessionState stub. The real implementation is in the runtime."""

    session_id: str
    tenant: str
    agent_id: str
    trace_id: str
    history: list[Message] = field(default_factory=list)


@dataclass
class AgentManifest:
    """Compile-time portion of the AgentRevision. Written by @agent(...)."""

    agent_id: str
    tenant_id: str
    workload_class: str
    tier: str
    model_profile: str
    system_prompt_path: str
    tools: tuple[str, ...]
    sdk_version: str
    adapter: str
```

### 2.4 The `@agent(...)` decorator

```python
# paved_road_agent/decorator.py
from __future__ import annotations
from typing import Callable, Sequence
from importlib.metadata import version as pkg_version

from .types import AgentManifest


def agent(
    *,
    workload_class: str,
    tier: str,
    model_profile: str,
    system_prompt: str,
    tools: Sequence[str],
    agent_id: str | None = None,
    tenant_id: str | None = None,
) -> Callable[[type], type]:
    """Attach a compile-time AgentManifest to the decorated class."""

    def wrap(cls: type) -> type:
        cls.manifest = AgentManifest(
            agent_id=agent_id or cls.__name__.lower().removesuffix("agent"),
            tenant_id=tenant_id or "unset",
            workload_class=workload_class,
            tier=tier,
            model_profile=model_profile,
            system_prompt_path=system_prompt,
            tools=tuple(tools),
            sdk_version=pkg_version("paved_road_agent"),
            adapter=_infer_adapter_name(cls),
        )
        return cls

    return wrap


def _infer_adapter_name(cls: type) -> str:
    """Read the adapter base class name from the MRO. Fails loudly if ambiguous."""
    from .adapters import KNOWN_ADAPTERS  # mapping of class -> short name

    adapters = [name for base, name in KNOWN_ADAPTERS.items() if issubclass(cls, base)]
    if not adapters:
        raise RuntimeError(
            f"{cls.__name__} does not inherit from a paved-road adapter; "
            "an @agent class must mix in exactly one adapter."
        )
    if len(adapters) > 1:
        raise RuntimeError(
            f"{cls.__name__} inherits from multiple adapters: {adapters}. "
            "Pick exactly one."
        )
    return adapters[0]
```

The decorator captures what is available at class-definition time. The build-time manifest (§2.7) joins this with git revision + CI gate results.

### 2.5 Instrumentation helpers (minimal)

```python
# paved_road_agent/instrumentation/__init__.py
from __future__ import annotations
from contextlib import contextmanager
from opentelemetry import trace
from .semconv import GEN_AI, PLATFORM

_tracer = trace.get_tracer("paved_road_agent")


@contextmanager
def gen_ai_span(name: str, *, session, model: str | None = None, **extra):
    with _tracer.start_as_current_span(name) as span:
        _apply_platform_attributes(span, session)
        if model:
            span.set_attribute(GEN_AI.REQUEST_MODEL, model)
        for k, v in extra.items():
            span.set_attribute(k, v)
        yield span


def _apply_platform_attributes(span, session) -> None:
    span.set_attribute(PLATFORM.SESSION_UUID, session.session_id)
    span.set_attribute(PLATFORM.TENANT, session.tenant)
    span.set_attribute(PLATFORM.AGENT_ID, session.agent_id)


def record_tool_call(session, invocation) -> None:
    span = trace.get_current_span()
    span.set_attribute(GEN_AI.TOOL_NAME, invocation.name)
    if invocation.duration_ms is not None:
        span.set_attribute(PLATFORM.TOOL_DURATION_MS, invocation.duration_ms)


def emit_reliability_record(session, *, outcome: str, usage: dict) -> None:
    # In production this writes to the mod-410 ReliabilityRecord stream.
    # Minimal: attach to the span.
    span = trace.get_current_span()
    span.add_event(
        "paved_road.reliability_record",
        attributes={
            PLATFORM.TURN_OUTCOME: outcome,
            GEN_AI.USAGE_INPUT_TOKENS: usage.get("input_tokens", 0),
            GEN_AI.USAGE_OUTPUT_TOKENS: usage.get("output_tokens", 0),
        },
    )
```

```python
# paved_road_agent/instrumentation/semconv.py
"""Attribute-name constants.

Pinned against OpenTelemetry Semantic Conventions for Gen AI. See
https://opentelemetry.io/docs/specs/semconv/gen-ai/ . Platform-scoped
attributes live under `platform.*` per [[exercise-01-otel-genai-attribute-mapping-for-an-agent]].

<!-- needs-research: confirm exact attribute keys against the pinned semconv rev
     (e.g., gen_ai.request.model vs gen_ai.model.request.name) at package time. -->
"""


class GEN_AI:
    REQUEST_MODEL = "gen_ai.request.model"
    USAGE_INPUT_TOKENS = "gen_ai.usage.input_tokens"
    USAGE_OUTPUT_TOKENS = "gen_ai.usage.output_tokens"
    TOOL_NAME = "gen_ai.tool.name"


class PLATFORM:
    SESSION_UUID = "platform.session.uuid"   # aligns with W3C Trace Context nomenclature
    TENANT = "platform.tenant"
    AGENT_ID = "platform.agent_id"
    TOOL_DURATION_MS = "platform.tool.duration_ms"
    TURN_OUTCOME = "platform.turn.outcome"
```

### 2.6 The Anthropic adapter (reference)

The reference adapter is deliberately slim — it composes the planes, it does not re-implement them.

```python
# paved_road_agent/adapters/anthropic.py
from __future__ import annotations
from typing import AsyncIterator

from paved_road_agent.interface import PavedRoadAgent
from paved_road_agent.types import (
    AgentInput,
    AgentOutput,
    SessionState,
    ToolInvocation,
    TurnEvent,
    TurnEventKind,
)
from paved_road_agent.instrumentation import (
    gen_ai_span,
    record_tool_call,
    emit_reliability_record,
)
from paved_road_agent.hooks.safety import (
    safety_input_filter,
    safety_output_validator,
    safety_tool_invocation_hook,
)
from paved_road_agent.hooks.policy import policy_check
from paved_road_agent.hooks.tooling import resolve_tool


class AnthropicAgentAdapter(PavedRoadAgent):
    """Adapts the Anthropic Agent SDK's query/stream surface into PavedRoadAgent.

    Framework version coupling is patch-level only; see adapter's SemVer policy.
    <!-- needs-research: pin to the specific anthropic-agent-sdk release at package time. -->
    """

    model: str = "claude-sonnet-4-6"  # resolved via mod-406 model-gateway profile

    async def run(self, input: AgentInput, session: SessionState) -> AgentOutput:
        last_text = ""
        tool_calls: list[ToolInvocation] = []
        async for ev in self.stream(input, session):
            if ev.kind == TurnEventKind.FINAL_RESPONSE and ev.text is not None:
                last_text = ev.text
            elif ev.kind == TurnEventKind.TOOL_CALL and ev.tool is not None:
                tool_calls.append(ev.tool)
        return AgentOutput(text=last_text, tool_calls=tuple(tool_calls))

    async def stream(
        self, input: AgentInput, session: SessionState
    ) -> AsyncIterator[TurnEvent]:
        await self.before_turn(session, input)

        filtered = await safety_input_filter(session, input)
        resolved_tools = [await resolve_tool(t) for t in self.manifest.tools]

        with gen_ai_span(
            "chat " + self.model, session=session, model=self.model
        ) as _span:
            async for event in _streaming(  # stub framework entrypoint; real impl imports anthropic
                user_prompt=filtered.user_message,
                system_prompt=_load_system_prompt(self.manifest.system_prompt_path),
                tools=resolved_tools,
                on_tool_call=_wrap_tool_call(session, self),
            ):
                for pr_event in _translate(event):
                    if pr_event.kind == TurnEventKind.FINAL_RESPONSE and pr_event.text:
                        safe_text = await safety_output_validator(session, pr_event.text)
                        pr_event = TurnEvent(
                            kind=TurnEventKind.FINAL_RESPONSE, text=safe_text
                        )
                    yield pr_event

        emit_reliability_record(session, outcome="success", usage={})
        await self.after_turn(session, AgentOutput(text=""))


def _wrap_tool_call(session: SessionState, agent: AnthropicAgentAdapter):
    async def _inner(native_call):
        invocation = _translate_tool_call(native_call)
        await agent.before_tool_call(session, invocation)
        await policy_check(session, invocation)                       # mod-405
        await safety_tool_invocation_hook(session, invocation)         # mod-411
        result = await _dispatch(invocation)                           # mod-403 / mod-404
        record_tool_call(session, invocation)
        await agent.after_tool_call(session, invocation)
        return result
    return _inner


# ---- stubs that hide framework surface; real impls import from `anthropic` ---
async def _streaming(**kwargs):  # pragma: no cover - adapter stub
    raise NotImplementedError("Wire to the Anthropic Agent SDK streaming entrypoint.")


def _translate(event):  # pragma: no cover
    """Translate a framework-native event into a TurnEvent. No anthropic.* leaves this fn."""
    return []


def _translate_tool_call(native_call) -> ToolInvocation:  # pragma: no cover
    return ToolInvocation(name="", arguments={})


def _load_system_prompt(path: str) -> str:
    with open(path, "r", encoding="utf-8") as f:
        return f.read()


async def _dispatch(invocation: ToolInvocation):  # pragma: no cover
    """Invoke the resolved tool through the MCP gateway (mod-403)."""
    return None
```

The *composition order* is the acceptance criterion from the brief: `safety_input_filter` before model call, `policy_check` before `safety_tool_invocation_hook` before dispatch, `safety_output_validator` before `FINAL_RESPONSE` is yielded, `emit_reliability_record` at turn completion.

### 2.7 The `AgentRevision` manifest

JSON Schema (Draft 2020-12). Fields mirror the chapter-01 manifest in the learning content, with the attribute-name alignment from [[exercise-01-otel-genai-attribute-mapping-for-an-agent]].

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://platform.example/schemas/agent-revision-v1.json",
  "title": "AgentRevision",
  "description": "Record emitted by `platform build` for every paved-road agent build.",
  "type": "object",
  "required": [
    "schema_version", "generated_at", "agent", "sdk", "workload",
    "scaffolding", "instrumentation", "gates"
  ],
  "properties": {
    "schema_version": {"const": "agent-revision/v1"},
    "generated_at": {"type": "string", "format": "date-time"},
    "agent": {
      "type": "object",
      "required": ["agent_id", "tenant_id", "git_revision", "repo"],
      "properties": {
        "agent_id":    {"type": "string"},
        "tenant_id":   {"type": "string"},
        "git_revision":{"type": "string", "pattern": "^[0-9a-f]{7,40}$"},
        "repo":        {"type": "string"}
      }
    },
    "sdk": {
      "type": "object",
      "required": ["paved_road_sdk_version", "adapter", "adapter_version"],
      "properties": {
        "paved_road_sdk_version": {"type": "string"},
        "adapter": {"enum": [
          "anthropic-agent-sdk", "openai-agents-sdk", "google-adk",
          "microsoft-agent-framework", "langgraph-temporal"
        ]},
        "adapter_version":   {"type": "string"},
        "framework_version": {"type": "string"}
      }
    },
    "workload": {
      "type": "object",
      "required": ["workload_class", "tier", "policy_pack", "model_gateway_profile"],
      "properties": {
        "workload_class": {"type": "string"},
        "tier":           {"enum": ["T1", "T2", "T3"]},
        "policy_pack":    {"type": "string"},
        "model_gateway_profile": {"type": "string"}
      }
    },
    "scaffolding": {
      "type": "object",
      "required": ["template", "template_version", "generation_receipt"],
      "properties": {
        "template":            {"type": "string"},
        "template_version":    {"type": "string"},
        "generation_receipt":  {"type": "string"},
        "copier_answers_file": {"type": "string"}
      }
    },
    "instrumentation": {
      "type": "object",
      "required": ["gen_ai_semconv_rev", "required_attributes_test"],
      "properties": {
        "gen_ai_semconv_rev":      {"type": "string"},
        "platform_semconv_rev":    {"type": "string"},
        "required_attributes_test":{"enum": ["passed", "failed", "skipped"]}
      }
    },
    "gates": {
      "type": "object",
      "required": ["lint", "unit", "eval_regression", "safety_regression", "cost_budget"],
      "additionalProperties": {"enum": ["passed", "failed", "skipped"]}
    },
    "overrides": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["exception_id", "rule"],
        "properties": {
          "exception_id": {"type": "string", "pattern": "^ER-\\d{4}-\\d{4}$"},
          "rule":         {"type": "string"}
        }
      }
    }
  }
}
```

Emitter and validator:

```python
# paved_road_agent/manifest.py
from __future__ import annotations
import json
from importlib.resources import files
from pathlib import Path
from typing import Any

import yaml
from jsonschema import Draft202012Validator

_SCHEMA = json.loads(files("paved_road_agent.schemas").joinpath("agent-revision-v1.json").read_text())
_VALIDATOR = Draft202012Validator(_SCHEMA)


def build_manifest(
    agent_cls: type,
    *,
    git_revision: str,
    repo: str,
    generated_at: str,
    ci_data: dict[str, Any],
) -> dict[str, Any]:
    m = agent_cls.manifest
    return {
        "schema_version": "agent-revision/v1",
        "generated_at": generated_at,
        "agent": {
            "agent_id": m.agent_id,
            "tenant_id": m.tenant_id,
            "git_revision": git_revision,
            "repo": repo,
        },
        "sdk": {
            "paved_road_sdk_version": m.sdk_version,
            "adapter": m.adapter,
            "adapter_version": ci_data.get("adapter_version", m.sdk_version),
            "framework_version": ci_data.get("framework_version", "unknown"),
        },
        "workload": {
            "workload_class": m.workload_class,
            "tier": m.tier,
            "policy_pack": ci_data.get("policy_pack", "paved-road@unknown"),
            "model_gateway_profile": m.model_profile,
        },
        "scaffolding": {
            "template": ci_data["template"],
            "template_version": ci_data["template_version"],
            "generation_receipt": ci_data["generation_receipt"],
            "copier_answers_file": ".copier-answers.yml",
        },
        "instrumentation": {
            "gen_ai_semconv_rev": ci_data.get("gen_ai_semconv_rev", "1.37.0"),
            "platform_semconv_rev": ci_data.get("platform_semconv_rev", "unknown"),
            "required_attributes_test": ci_data.get("attribute_contract", "skipped"),
        },
        "gates": ci_data.get("gates", {
            "lint": "skipped", "unit": "skipped", "eval_regression": "skipped",
            "safety_regression": "skipped", "cost_budget": "skipped",
        }),
        "overrides": ci_data.get("overrides", []),
    }


def validate(manifest: dict[str, Any]) -> list[str]:
    return [e.message for e in _VALIDATOR.iter_errors(manifest)]


def write_manifest(manifest: dict[str, Any], path: Path | str = ".platform/agent-revision.yaml") -> None:
    errors = validate(manifest)
    if errors:
        raise ValueError(f"manifest invalid: {errors}")
    p = Path(path)
    p.parent.mkdir(parents=True, exist_ok=True)
    p.write_text(yaml.safe_dump(manifest, sort_keys=False))
```

### 2.8 The Copier template

```
templates/agent-chat-anthropic/
├── copier.yml
└── template/
    ├── README.md.jinja
    ├── pyproject.toml.jinja
    ├── Makefile
    ├── .copier-answers.yml.jinja
    ├── .platform/
    │   └── manifest-template.yaml.jinja
    ├── prompts/
    │   └── system.md.jinja
    ├── fixtures/
    │   └── regression/
    │       └── golden-path.jsonl.jinja
    ├── src/
    │   └── agent.py.jinja
    └── tests/
        └── test_agent.py.jinja
```

`copier.yml`:

```yaml
_min_copier_version: "9.0"
_subdirectory: template
_envops:
  autoescape: false

agent_slug:
  type: str
  help: "Short slug for the agent (lowercase, hyphenated)."
agent_class:
  type: str
  help: "Python class name for the agent."
  default: "{{ agent_slug.replace('-', '_').title().replace('_', '') }}Agent"
tenant_id:
  type: str
  help: "Tenant that owns the agent."
workload_class:
  type: str
  choices: [interactive-chat, batch-document, long-running-research]
  default: interactive-chat
tier:
  type: str
  choices: [T1, T2, T3]
  default: T2
model_profile:
  type: str
  help: "mod-406 model-gateway profile."
  default: paved-road-claude-balanced
```

`template/src/agent.py.jinja` — the fifteen-line form from chapter 02:

```python
from paved_road_agent import PavedRoadAgent, agent
from paved_road_agent.adapters.anthropic import AnthropicAgentAdapter


@agent(
    workload_class="{{ workload_class }}",
    tier="{{ tier }}",
    model_profile="{{ model_profile }}",
    system_prompt="prompts/system.md",
    tools=[],
    agent_id="{{ agent_slug }}",
    tenant_id="{{ tenant_id }}",
)
class {{ agent_class }}(AnthropicAgentAdapter, PavedRoadAgent):
    pass
```

`template/Makefile`:

```make
.PHONY: dev test build eval

dev:
	@echo "Local dev loop is defined in exercise-02 of mod-412."
	@echo "Run: platform dev"

test:
	pytest

build:
	paved-road build

eval:
	paved-road eval --mode offline
```

### 2.9 Conformance test

```python
# paved_road_agent/tests/test_conformance.py
from paved_road_agent import PavedRoadAgent, agent
from paved_road_agent.adapters.anthropic import AnthropicAgentAdapter
from paved_road_agent.manifest import build_manifest, validate


@agent(
    workload_class="interactive-chat",
    tier="T1",
    model_profile="paved-road-claude-balanced",
    system_prompt="prompts/system.md",
    tools=[],
)
class WriterAgent(AnthropicAgentAdapter, PavedRoadAgent):
    pass


def test_satisfies_protocol():
    instance = WriterAgent()
    assert isinstance(instance, PavedRoadAgent)


def test_manifest_validates():
    manifest = build_manifest(
        WriterAgent,
        git_revision="abcd1234ef567890",
        repo="github.com/acme-financial/writer-agent",
        generated_at="2026-11-06T14:22:03Z",
        ci_data={
            "template": "templates/agent-chat-anthropic",
            "template_version": "3.2.0",
            "generation_receipt": "receipts/writer-v1-2026-09-14.json",
            "attribute_contract": "passed",
            "gates": {
                "lint": "passed", "unit": "passed", "eval_regression": "passed",
                "safety_regression": "passed", "cost_budget": "passed",
            },
        },
    )
    errors = validate(manifest)
    assert errors == []


# ---- no-leaks test over the scaffolded output -----------------------------
FORBIDDEN_IDENTIFIERS = (
    "import anthropic", "from anthropic",
    "import openai", "from openai",
    "import google.adk", "from google.adk",
    "import agent_framework", "from agent_framework",
    "import langgraph", "from langgraph",
)


def test_scaffolded_src_has_no_framework_leaks(tmp_path):
    from copier import run_copy
    run_copy(
        src_path="templates/agent-chat-anthropic",
        dst_path=str(tmp_path / "writer-v1"),
        data={
            "agent_slug": "writer-v1",
            "agent_class": "WriterV1Agent",
            "tenant_id": "acme-financial",
            "workload_class": "interactive-chat",
            "tier": "T1",
            "model_profile": "paved-road-claude-balanced",
        },
        defaults=True,
        overwrite=True,
    )
    src = (tmp_path / "writer-v1" / "src" / "agent.py").read_text()
    for forbidden in FORBIDDEN_IDENTIFIERS:
        assert forbidden not in src, f"framework leak: {forbidden}"
```

### 2.10 Adapter span-order test

```python
# paved_road_agent/tests/test_adapter_anthropic.py
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter
from opentelemetry import trace


def setup_module():
    provider = TracerProvider()
    globals()["_exporter"] = InMemorySpanExporter()
    provider.add_span_processor(SimpleSpanProcessor(_exporter))
    trace.set_tracer_provider(provider)


def test_turn_emits_spans_in_chapter_02_order(monkeypatch):
    # Patch `_streaming` and `_dispatch` with deterministic fakes. The adapter
    # should emit at least: safety.input, gen_ai.chat, policy.evaluate, safety.tool,
    # tool.execute, safety.output, platform.reliability_record (as span event).
    ...  # see exercise-01 README for the full fake
    spans = [s.name for s in _exporter.get_finished_spans()]
    assert spans.index("safety.input_filter") < spans.index("chat claude-sonnet-4-6")
    assert spans.index("policy.evaluate") < spans.index("safety.tool_invocation_hook")
    assert spans.index("safety.tool_invocation_hook") < spans.index("tool.dispatch")
    assert spans.index("safety.output_validator") < spans.index("platform.turn_complete")
```

### 2.11 Standards cross-walk

| Standard / Project | Function / clause | Where exercised |
|---|---|---|
| NIST AI RMF (AI 100-1) | GOVERN 1.1 (policies, processes, procedures) | §2.7 manifest; §2.8 template versioning |
| NIST AI RMF | MAP 1.1 (intended purposes) | §2.3 `workload_class`, `tier` |
| NIST AI RMF | MEASURE 2.3 (traceability) | §2.5 trace propagation + `platform.*` attributes |
| NIST AI RMF | MANAGE 4.1 (post-deployment measurement) | §2.7 `gates`, `instrumentation.required_attributes_test` |
| OWASP Top 10 for LLM Applications | LLM01 Prompt Injection | §2.6 `safety_input_filter`, `safety_tool_invocation_hook`, `safety_output_validator` |
| OWASP Top 10 for LLM Applications | LLM06 Sensitive Information Disclosure | §2.6 `safety_output_validator` |
| OWASP Top 10 for LLM Applications | LLM10 Unbounded Consumption | §2.5 `emit_reliability_record` feeds mod-410 |
| OWASP Machine Learning Security Top 10 | ML02 Data Poisoning (via retrieval) | §2.6 `safety_tool_invocation_hook` on tool output |
| MITRE ATLAS | AML.T0051 LLM Prompt Injection | §2.6 safety-plane composition |
| MITRE ATLAS | AML.T0034 Cost Harvesting | §2.5 ReliabilityRecord emission |
| OpenTelemetry Semantic Conventions for Gen AI | `gen_ai.*` attribute names | §2.5 `semconv.py` |
| W3C Trace Context | trace-id / span-id propagation | §2.3 `SessionState.trace_id` |
| CNCF Platforms whitepaper | "Products a platform exposes" | §2.7 manifest is the paved-road product output |

### 2.12 What the SDK deliberately does not do

- **Business logic.** The agent's prompt engineering, model choice heuristics, and tool-routing rules are the product team's; the SDK provides the shape, not the substance.
- **Policy decisions.** `safety_*` and `policy_check` hooks delegate to [[mod-411]] and [[mod-405]]; the SDK never classifies content itself.
- **Model selection.** The `model_profile` is a label the model gateway ([[mod-406]]) resolves; the SDK does not own routing.
- **Session storage.** `SessionState` is a value object; the runtime ([[mod-402]]) owns persistence, checkpoint, and resume.
- **CI execution.** The reusable workflow in [[exercise-02-scaffolding-cli-and-local-dev-loop]] runs the gates; the SDK supplies the artefacts, not the runner.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| `PavedRoadAgent` as a `Protocol` | Structural typing with `@runtime_checkable` | ABC with inheritance | Protocol lets adapters inherit from framework base classes while still satisfying `isinstance(x, PavedRoadAgent)`. An ABC forces a single inheritance chain. |
| `stream` primary, `run` derived | Adapters implement `stream` | Both as primary | Every supported framework's native shape is streaming; `run` is a collect-and-return convenience. Implementing both doubles the adapter surface. |
| No framework types in the interface | Platform types only | Pass `anthropic.Message` through | A framework-native type in the interface means every rename in the upstream framework is a tenant-facing breaking change. The adapter boundary is where change lands. |
| `@agent(...)` decorator at class level | Metadata captured once, read by `build_manifest` | Function-call-time manifest | Class-level makes `WriterAgent.manifest` available statically; CI can import and inspect without running the agent. |
| `_infer_adapter_name` raises on ambiguity | Explicit error | Pick the first adapter in MRO | A silent pick lets a code refactor change which adapter is recorded in the manifest; the adoption dashboard's adapter split would drift. |
| JSON Schema (Draft 2020-12) for the manifest | Versioned, portable schema | Pydantic model only | Pydantic is fine for runtime validation; a JSON Schema is also consumable by non-Python tools (dashboards, CI linters, docs generators). Ship both. |
| `gen_ai_semconv_rev` in the manifest | Pin the semconv version per build | Latest-only | The semconv spec moves; without a pinned rev, a deploy whose dashboards reference the old shape breaks silently. The rev is the audit trail. |
| `required_attributes_test` as enum | `passed` / `failed` / `skipped` | Boolean | `skipped` is a real state (e.g., first scaffold before fixtures land); flattening it to `false` loses diagnostic signal. |
| Copier (not Cookiecutter) | Three-way merges on `copier update` | One-shot generation | The ladder exercises (chapter 07, [[exercise-04-deprecation-ladder-and-migration-playbook]]) require update-in-place; Cookiecutter cannot do it. |
| Keep `_streaming`, `_dispatch` as internal stubs | Framework entrypoints hidden behind one-line wrappers | Inline imports | Isolating the framework import means tests can monkeypatch one symbol; re-pinning the framework version is a one-file change. |
| In-memory OTel exporter for adapter tests | Deterministic, no backend | Mocked tracer | `InMemorySpanExporter` is the upstream-sanctioned test surface; mocks drift from reality. |
| Manifest written on `paved-road build`, not at import | Build-time emission | Import-time | Import-time emission can't see CI gate results; build-time joins compile-time (`@agent`) with run-time (gates). |
| Pin attribute names in `semconv.py` constants | Single file of constants | Inline strings in every span | A rename is a one-file change; a grep shows every emission site. |

---

## 4. Validation steps

A submission passes review when:

1. **`pytest` passes** against `tests/test_conformance.py`, `tests/test_adapter_anthropic.py` (or whichever adapter), and `tests/test_scaffold_no_leaks.py`.
2. **`isinstance(WriterAgent(), PavedRoadAgent)` is `True`.**
3. **`validate(build_manifest(WriterAgent, ...))` returns `[]`.**
4. **The adapter composes the planes in order** — the span tree (captured by `InMemorySpanExporter`) shows `safety_input_filter` → `gen_ai_span` → (per tool: `policy_check` → `safety_tool_invocation_hook` → dispatch) → `safety_output_validator` → reliability record.
5. **No framework-native identifier appears in `template/src/agent.py.jinja`.** The `test_scaffold_no_leaks` test is the gate.
6. **Copier template scaffolds a runnable repo.** `copier copy templates/agent-chat-anthropic /tmp/writer-v1 --defaults --trust -d agent_slug=writer-v1 -d tenant_id=acme-financial -d tier=T1` succeeds; `cd /tmp/writer-v1 && pip install -e . && pytest` passes.
7. **`paved-road build` writes `.platform/agent-revision.yaml`** with all required fields.
8. **`gen_ai.*` constants point to the OTel GenAI semconv** — the `semconv.py` file imports or mirrors the upstream names; `<!-- needs-research -->` is acceptable when the exact attribute key is in flux.
9. **One `@agent(...)` class must inherit exactly one adapter.** The `_infer_adapter_name` check raises otherwise.
10. **README names the framework, the enforced boundary rule, two "I was surprised by" observations, and one open question.** See §6 for examples the reviewer should accept.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Interface framework-neutrality | Framework types in interface | Framework types in internal helpers | No framework-native identifier outside the adapter module |
| Protocol satisfaction | `isinstance` fails | Passes without `@runtime_checkable` | `@runtime_checkable` + passing conformance test |
| Decorator metadata capture | No decorator | Captures subset | Captures `workload_class`, `tier`, `model_profile`, `system_prompt`, `tools`, infers adapter |
| Adapter composition | Model call only | Partial plane composition | Safety-in → model → (policy → safety-tool → dispatch) → safety-out → reliability record |
| Adapter span order test | No test | Mocked tracer | `InMemorySpanExporter`-driven assertion of ordering |
| Manifest schema | Absent | Prose spec | JSON Schema Draft 2020-12 with `$id` and required-field coverage |
| Manifest emitter | Writes a dict | Writes YAML | Writes YAML, validates against schema, raises on invalid |
| Instrumentation helpers | None | Minimal `gen_ai_span` | `gen_ai_span` + `record_tool_call` + `emit_reliability_record` + pinned semconv constants |
| Copier template | Produces a single file | Scaffolds source + Makefile | Produces a complete repo; `pyproject.toml` depends on SDK; `.platform/manifest-template.yaml`; `.copier-answers.yml` |
| No-leaks test | None | Grep in docs | `test_scaffold_no_leaks` passes against the scaffolded output |
| Standards cross-walk | None | One standard | NIST RMF + OWASP LLM + OWASP ML + MITRE ATLAS + OTel GenAI + W3C Trace Context |
| README observations | Marketing prose | One observation | Framework pick + boundary rule + two "surprised by" items + one open question |

Pass = 16/24 with no zero on interface framework-neutrality, adapter composition, manifest schema, no-leaks test, or standards cross-walk.

---

## 6. Common mistakes

- **Leaking `anthropic.*` types in `src/agent.py` for "just this one call".** The one call is how the paved road becomes a branded fork. If an escape is genuinely needed, scope it to a tagged block inside the adapter and file an entry in the exception register (see [[exercise-04-deprecation-ladder-and-migration-playbook]]).
- **Making `run(...)` the adapter's primary method.** Every supported framework streams natively; implementing `run` first forces the adapter to accumulate events and makes `stream` a tacked-on alias. Streams in, derived collection out.
- **Capturing manifest metadata at import time.** The agent class is imported in tests, in docs, in dependency resolution — each capture pollutes a different context and corrupts the audit trail. `@agent` sets a class attribute; `build_manifest` reads it at build time.
- **Not pinning the semconv rev in the manifest.** When OTel semconv renames `gen_ai.request.model` → `gen_ai.model.request.name`, a deploy whose dashboards reference the old shape breaks silently. The rev field is the only way the adoption dashboard distinguishes "paved-road agent emitting the new shape" from "paved-road agent emitting the old shape". See [[mod-408]] chapter 05.
- **Cookiecutter instead of Copier.** `copier update` is how [[exercise-04-deprecation-ladder-and-migration-playbook]]'s rung-1 announce → rung-3 default-off → rung-5 deleted path is operable. Cookiecutter's one-shot model forces hand-merges every time.
- **Conformance test checks structure but not composition.** An `isinstance` test that passes does not prove the adapter actually invokes the planes in order. The span-order test is the companion gate; without it the "composes the eleven planes" claim is unverified.
- **No `--duration` or expiry semantics on manifest overrides.** An `overrides` entry without an `ER-YYYY-NNNN` reference is a silent paved-road departure. The schema requires the exception id; see [[exercise-04-deprecation-ladder-and-migration-playbook]] for the register shape.
- **`platform build` emits the manifest without running the gates.** The manifest's claim is "this build passed the gates"; writing it before the gates run turns the manifest into a lie. Order: gates → `build_manifest(ci_data=...)` → `write_manifest`.
- **Treating the five frameworks as five SDKs.** Five adapters, one SDK, one interface. If each framework ends up with its own manifest, its own decorator, and its own type system, the paved road has become five paved roads.
- **Ignoring `<!-- needs-research -->` for unverifiable framework identifiers.** The Anthropic Agent SDK, OpenAI Agents SDK, Google ADK, and Microsoft Agent Framework rev on their own cadences. Guessing an attribute name instead of flagging it is how adapters ship bugs the CI cannot catch.

Example "I was surprised by" observations a reviewer should accept:

- "The Anthropic Agent SDK's `on_tool_call` hook fires before the tool is resolved, but the composition requires `policy_check` to run *after* the tool is resolved (so arguments are available). The adapter's wrapping closure bridges this; the chapter-02 order needed one more fixup than I expected."
- "`@runtime_checkable` on the Protocol means a totally unrelated class that happens to have the right method names passes `isinstance`. We added `manifest` as a required attribute specifically because it is a load-bearing distinguishing field the Protocol could otherwise miss."
- "The attribute-contract test (span-order) caught a reorder regression I introduced during cleanup, before unit tests did. The in-memory exporter is worth more than I thought."

---

## 7. References

Normative standards and frameworks:

- NIST AI Risk Management Framework (AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- OWASP Top 10 for Large Language Model Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS (Adversarial Threat Landscape for AI Systems) — https://atlas.mitre.org/

Observability and semantics:

- OpenTelemetry Semantic Conventions for Generative AI — https://opentelemetry.io/docs/specs/semconv/gen-ai/
- W3C Trace Context — https://www.w3.org/TR/trace-context/

Platform-engineering context:

- CNCF Platforms whitepaper — https://tag-app-delivery.cncf.io/whitepapers/platforms/
- CNCF Platform Engineering Maturity Model — https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/

Tools referenced in the worked implementation:

- Copier (template engine with three-way updates) — https://copier.readthedocs.io/
- Anthropic Agent SDK — https://docs.anthropic.com/en/api/agent-sdk/overview
- OpenAI Agents SDK — https://openai.github.io/openai-agents-python/
- Google Agent Development Kit — https://google.github.io/adk-docs/
- Microsoft Agent Framework — https://learn.microsoft.com/en-us/agent-framework/overview
- LangGraph — https://langchain-ai.github.io/langgraph/
- Temporal — https://docs.temporal.io/
- JSON Schema Draft 2020-12 — https://json-schema.org/draft/2020-12/schema
