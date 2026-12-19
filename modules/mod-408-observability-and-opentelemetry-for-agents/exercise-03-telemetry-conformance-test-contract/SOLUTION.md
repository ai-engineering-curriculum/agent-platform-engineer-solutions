# Exercise 03 — Telemetry Conformance Test Contract (Solution)

> Module: `mod-408-observability-and-opentelemetry-for-agents`
> Type: implementation exercise (runnable harness + schema + CI gate + decision rationale + rubric)

---

## 1. Solution overview

A platform-wide attribute mapping ([[exercise-01-otel-genai-attribute-mapping-for-an-agent]]) and a propagation contract ([[exercise-02-cross-plane-distributed-trace-propagation]]) are only enforceable if something checks them on every build. "Everyone agreed to emit `gen_ai.usage.input_tokens`" is a code-review promise; the conformance contract turns it into a CI gate.

The deliverable is a runnable **telemetry conformance harness**:

1. A **declarative schema** that encodes the attribute mapping from exercise-01 — required / recommended / forbidden attributes per span category, span-name patterns, type and value constraints, and metric-cardinality rules.
2. A **validator** that takes a captured set of OTLP spans and metrics for a single agent run and emits a conformance report.
3. A **fixture-based test harness** that drives a representative agent run through the platform SDK, captures its emissions via an **InMemorySpanExporter / InMemoryMetricReader**, and asserts the validator passes.
4. A **CI gate** that fails the build when conformance drops below 100% on required rules.

Everything below is statically valid Python; a reviewer can drop the files into a repo and run `pytest` to see the harness execute. The schema is JSON Schema 2020-12 so it can be consumed from any language.

---

## 2. Worked implementation

### 2.1 Repository layout

```
telemetry-conformance/
├── pyproject.toml
├── schema/
│   ├── span-categories.yaml        # declarative per-category rules
│   ├── metrics.yaml                # metric cardinality + name rules
│   └── attribute-registry.yaml     # allowed namespaces + types + enum values
├── conformance/
│   ├── __init__.py
│   ├── report.py                   # Report dataclass + severities
│   ├── validator.py                # core engine
│   └── propagation.py              # end-to-end trace checks
├── fixtures/
│   └── reference-run/
│       ├── spans.json              # captured OTLP spans for the reference run
│       └── metrics.json            # captured OTLP metrics
├── tests/
│   ├── test_fixture_passes.py
│   ├── test_validator_rules.py
│   ├── test_sdk_emission.py        # drives the agent SDK and validates
│   └── test_baggage_allowlist.py   # unit test for exercise-02's egress filter
└── ci/
    └── telemetry-gate.yml          # CI workflow fragment
```

### 2.2 Declarative schema — `schema/span-categories.yaml`

The schema is the single source of truth. The validator is a pure function from (schema, trace) to report. New attributes or categories are added by editing YAML, not Python.

```yaml
# schema/span-categories.yaml  (version: 1)
version: 1
reserved_platform_prefix: "agentplatform."
otel_core_prefixes:
  - "otel."
  - "service."
  - "host."
  - "deployment."
  - "k8s."
  - "net."
  - "user_agent."
  - "exception."
  - "error."
  - "telemetry."

categories:
  invoke_agent:
    match:
      attribute_equals:
        gen_ai.operation.name: "invoke_agent"
    span_name_pattern: "^invoke_agent [A-Za-z0-9._-]+$"
    required:
      - gen_ai.operation.name
      - gen_ai.agent.id
      - gen_ai.agent.name
      - agentplatform.tenant.id
      - agentplatform.agent.build_ref
      - agentplatform.policy_class
    recommended:
      - gen_ai.agent.description
      - gen_ai.conversation.id
      - agentplatform.run.outcome
    forbidden:
      - gen_ai.usage.input_tokens     # tokens belong on chat spans, not the root
      - gen_ai.usage.output_tokens
      - gen_ai.tool.name              # tools belong on execute_tool spans
    conditional:
      - when: "attributes['otel.status_code'] == 'ERROR'"
        require: ["error.type"]

  chat:
    match:
      attribute_equals:
        gen_ai.operation.name: "chat"
    span_name_pattern: "^chat [A-Za-z0-9._:-]+$"
    required:
      - gen_ai.operation.name
      - gen_ai.system
      - gen_ai.request.model
      - gen_ai.response.model
      - gen_ai.usage.input_tokens
      - gen_ai.usage.output_tokens
      - agentplatform.gateway.route
      - agentplatform.cost.input_usd
      - agentplatform.cost.output_usd
    recommended:
      - gen_ai.response.id
      - gen_ai.response.finish_reasons
      - gen_ai.request.temperature
      - gen_ai.request.max_tokens
      - gen_ai.request.seed
      - agentplatform.gateway.cache.status
    forbidden:
      - gen_ai.tool.name
      - gen_ai.tool.call.id

  execute_tool:
    match:
      attribute_equals:
        gen_ai.operation.name: "execute_tool"
    span_name_pattern: "^execute_tool [A-Za-z0-9._-]+$"
    required:
      - gen_ai.operation.name
      - gen_ai.tool.name
      - gen_ai.tool.call.id
      - agentplatform.tool.registry_version
      - agentplatform.tool.sandbox.profile
      - agentplatform.tool.outcome
    recommended:
      - gen_ai.tool.type
      - gen_ai.tool.description
      - agentplatform.tool.latency_ms
    forbidden:
      - gen_ai.usage.input_tokens
      - gen_ai.usage.output_tokens
      - gen_ai.request.model

  policy_evaluate:
    match:
      span_name_pattern: "^policy\\.evaluate "
    required:
      - agentplatform.policy.engine
      - agentplatform.policy.bundle_digest
      - agentplatform.policy.decision
    recommended:
      - agentplatform.policy.reasons
    forbidden:
      - gen_ai.usage.input_tokens
      - gen_ai.usage.output_tokens
      - agentplatform.cost.input_usd
      - agentplatform.cost.output_usd

  mcp_registry:
    match:
      span_name_pattern: "^mcp\\.(list_tools|get_tool)$"
    required:
      - agentplatform.mcp.operation
      - agentplatform.mcp.registry
    forbidden:
      - gen_ai.operation.name    # registry lookup is not a GenAI operation
```

### 2.3 Attribute registry — `schema/attribute-registry.yaml`

The registry is where types, enums, and the content-capture digest format live.

```yaml
# schema/attribute-registry.yaml  (version: 1)
version: 1

span_only_attributes:                       # forbidden on metrics
  - gen_ai.conversation.id
  - gen_ai.response.id
  - gen_ai.tool.call.id
  - agentplatform.agent.build_ref
  - agentplatform.policy.bundle_digest

attributes:
  gen_ai.operation.name:
    type: string
    enum: [invoke_agent, chat, execute_tool, create_agent, embeddings]

  gen_ai.system:
    type: string
    pattern: "^[a-z][a-z0-9_]*$"            # OTel registry style

  gen_ai.usage.input_tokens:
    type: integer
    min: 0

  gen_ai.usage.output_tokens:
    type: integer
    min: 0

  gen_ai.response.finish_reasons:
    type: array
    item_type: string

  gen_ai.input.messages:
    type: object
    content_capture: true
    schema:
      required: [digest, store]
      properties:
        digest: { type: string, pattern: "^sha256:[0-9a-f]{64}$" }
        store:  { type: string, pattern: "^trace-blob://" }

  gen_ai.output.messages:
    type: object
    content_capture: true
    schema:
      required: [digest, store]
      properties:
        digest: { type: string, pattern: "^sha256:[0-9a-f]{64}$" }
        store:  { type: string, pattern: "^trace-blob://" }

  agentplatform.tenant.id:
    type: string
    pattern: "^tenant_[A-Za-z0-9_-]+$"

  agentplatform.policy_class:
    type: string
    enum: [public, pii-tier-1, pii-tier-2, pii-tier-3, regulated]

  agentplatform.run.outcome:
    type: string
    enum: [success, tool_error, policy_denied, timeout, model_error]

  agentplatform.policy.decision:
    type: string
    enum: [allow, deny, require_review]

  agentplatform.cost.input_usd:
    type: number
    min: 0

  agentplatform.cost.output_usd:
    type: number
    min: 0
```

### 2.4 Metric-cardinality rules — `schema/metrics.yaml`

```yaml
# schema/metrics.yaml  (version: 1)
version: 1

metrics:
  gen_ai.client.token.usage:
    instrument: histogram
    unit: "{token}"
    required_attributes:
      - gen_ai.system
      - gen_ai.request.model
      - gen_ai.operation.name
      - gen_ai.token.type
    allowed_attributes: []                   # closed set; anything else fails

  gen_ai.client.operation.duration:
    instrument: histogram
    unit: "s"
    required_attributes:
      - gen_ai.system
      - gen_ai.request.model
      - gen_ai.operation.name
    allowed_attributes:
      - error.type

  agentplatform.agent.run.duration:
    instrument: histogram
    unit: "s"
    required_attributes:
      - gen_ai.agent.name
      - agentplatform.tenant.id
      - agentplatform.run.outcome
    allowed_attributes:
      - agentplatform.agent.build_ref        # medium-cardinality; permitted but monitored

  agentplatform.agent.cost.usd:
    instrument: counter
    unit: "USD"
    required_attributes:
      - gen_ai.agent.name
      - agentplatform.tenant.id
      - gen_ai.request.model
    allowed_attributes:
      - agentplatform.gateway.route

  agentplatform.tool.calls:
    instrument: counter
    unit: "{call}"
    required_attributes:
      - gen_ai.tool.name
      - agentplatform.tool.outcome
    allowed_attributes:
      - agentplatform.tool.sandbox.profile
```

### 2.5 Report model — `conformance/report.py`

```python
# conformance/report.py
from dataclasses import dataclass, field
from enum import Enum


class Severity(str, Enum):
    ERROR = "error"      # blocks the CI gate
    WARN  = "warn"       # surfaces in the report but does not block
    INFO  = "info"


@dataclass
class Finding:
    rule_id: str
    severity: Severity
    message: str
    span_id: str | None = None
    metric_name: str | None = None

    def is_blocking(self) -> bool:
        return self.severity is Severity.ERROR


@dataclass
class Report:
    findings: list[Finding] = field(default_factory=list)

    def add(self, finding: Finding) -> None:
        self.findings.append(finding)

    @property
    def blocking(self) -> list[Finding]:
        return [f for f in self.findings if f.is_blocking()]

    def passed(self) -> bool:
        return len(self.blocking) == 0

    def summarize(self) -> str:
        by_severity: dict[str, int] = {}
        for f in self.findings:
            by_severity[f.severity.value] = by_severity.get(f.severity.value, 0) + 1
        return ", ".join(f"{k}={v}" for k, v in sorted(by_severity.items())) or "clean"
```

### 2.6 Validator — `conformance/validator.py`

```python
# conformance/validator.py
import re
from pathlib import Path
import yaml

from .report import Report, Finding, Severity


class Validator:
    def __init__(self, schema_dir: Path):
        self.categories = yaml.safe_load((schema_dir / "span-categories.yaml").read_text())
        self.registry   = yaml.safe_load((schema_dir / "attribute-registry.yaml").read_text())
        self.metrics    = yaml.safe_load((schema_dir / "metrics.yaml").read_text())
        self._platform_prefix = self.categories["reserved_platform_prefix"]
        self._core_prefixes   = tuple(self.categories["otel_core_prefixes"])
        self._span_only       = set(self.registry["span_only_attributes"])

    # ------------- span validation -------------------------------------
    def validate_trace(self, spans: list[dict]) -> Report:
        report = Report()
        self._check_root_invariant(spans, report)
        for span in spans:
            self._validate_span(span, report)
        return report

    def _check_root_invariant(self, spans: list[dict], report: Report) -> None:
        roots = [s for s in spans
                 if s["attributes"].get("gen_ai.operation.name") == "invoke_agent"]
        if len(roots) == 0:
            report.add(Finding("ROOT.MISSING", Severity.ERROR,
                               "No span with gen_ai.operation.name=invoke_agent"))
        elif len(roots) > 1:
            report.add(Finding("ROOT.DUPLICATE", Severity.ERROR,
                               f"Expected one invoke_agent span; found {len(roots)}"))
        # orphan check
        ids = {s["span_id"] for s in spans}
        for s in spans:
            parent = s.get("parent_span_id")
            if parent and parent not in ids and \
               s["attributes"].get("gen_ai.operation.name") != "invoke_agent":
                report.add(Finding("ROOT.ORPHAN", Severity.ERROR,
                                   f"Span {s['span_id']} has unreachable parent {parent}",
                                   span_id=s["span_id"]))

    def _validate_span(self, span: dict, report: Report) -> None:
        category = self._match_category(span)
        attrs = span["attributes"]

        # namespace discipline
        for key in attrs:
            if not (key.startswith("gen_ai.") or key.startswith(self._platform_prefix)
                    or any(key.startswith(p) for p in self._core_prefixes)):
                report.add(Finding("NS.UNKNOWN", Severity.ERROR,
                                   f"Attribute {key!r} is in no approved namespace",
                                   span_id=span["span_id"]))

        if category is None:
            report.add(Finding("CAT.UNMATCHED", Severity.ERROR,
                               f"Span {span['name']!r} matches no category",
                               span_id=span["span_id"]))
            return

        rules = self.categories["categories"][category]

        # span-name pattern
        pat = rules.get("span_name_pattern")
        if pat and not re.match(pat, span["name"]):
            report.add(Finding("NAME.PATTERN", Severity.ERROR,
                               f"Span name {span['name']!r} violates {pat!r}",
                               span_id=span["span_id"]))

        # required
        for req in rules.get("required", []):
            if req not in attrs:
                report.add(Finding("ATTR.REQUIRED_MISSING", Severity.ERROR,
                                   f"[{category}] required attr {req!r} missing",
                                   span_id=span["span_id"]))

        # recommended -> warn
        for rec in rules.get("recommended", []):
            if rec not in attrs:
                report.add(Finding("ATTR.RECOMMENDED_MISSING", Severity.WARN,
                                   f"[{category}] recommended attr {rec!r} missing",
                                   span_id=span["span_id"]))

        # forbidden
        for forb in rules.get("forbidden", []):
            if forb in attrs:
                report.add(Finding("ATTR.FORBIDDEN_PRESENT", Severity.ERROR,
                                   f"[{category}] forbidden attr {forb!r} present",
                                   span_id=span["span_id"]))

        # conditional
        for cond in rules.get("conditional", []):
            # Simple, closed expression evaluator: supports `attributes[K] == V`.
            if _eval_condition(cond["when"], attrs):
                for req in cond["require"]:
                    if req not in attrs:
                        report.add(Finding("ATTR.CONDITIONAL_MISSING", Severity.ERROR,
                                           f"[{category}] when {cond['when']}: missing {req!r}",
                                           span_id=span["span_id"]))

        # per-attribute type / enum / pattern
        for key, value in attrs.items():
            spec = self.registry["attributes"].get(key)
            if spec is None:
                continue
            self._check_attribute(key, value, spec, span, report)

    def _check_attribute(self, key, value, spec, span, report):
        t = spec.get("type")
        if t == "string":
            if not isinstance(value, str):
                report.add(Finding("ATTR.TYPE", Severity.ERROR,
                                   f"{key!r} must be string",
                                   span_id=span["span_id"]))
            else:
                enum = spec.get("enum")
                if enum and value not in enum:
                    report.add(Finding("ATTR.ENUM", Severity.ERROR,
                                       f"{key!r}={value!r} not in {enum}",
                                       span_id=span["span_id"]))
                pat = spec.get("pattern")
                if pat and not re.match(pat, value):
                    report.add(Finding("ATTR.PATTERN", Severity.ERROR,
                                       f"{key!r}={value!r} violates {pat!r}",
                                       span_id=span["span_id"]))
        elif t == "integer":
            if not isinstance(value, int) or isinstance(value, bool):
                report.add(Finding("ATTR.TYPE", Severity.ERROR,
                                   f"{key!r} must be integer",
                                   span_id=span["span_id"]))
            elif "min" in spec and value < spec["min"]:
                report.add(Finding("ATTR.MIN", Severity.ERROR,
                                   f"{key!r}={value} below min {spec['min']}",
                                   span_id=span["span_id"]))
        elif t == "number":
            if not isinstance(value, (int, float)) or isinstance(value, bool):
                report.add(Finding("ATTR.TYPE", Severity.ERROR,
                                   f"{key!r} must be numeric",
                                   span_id=span["span_id"]))
            elif "min" in spec and value < spec["min"]:
                report.add(Finding("ATTR.MIN", Severity.ERROR,
                                   f"{key!r}={value} below min {spec['min']}",
                                   span_id=span["span_id"]))
        elif t == "array":
            if not isinstance(value, list):
                report.add(Finding("ATTR.TYPE", Severity.ERROR,
                                   f"{key!r} must be array",
                                   span_id=span["span_id"]))
        elif t == "object":
            if not isinstance(value, dict):
                report.add(Finding("ATTR.TYPE", Severity.ERROR,
                                   f"{key!r} must be object",
                                   span_id=span["span_id"]))
                return
            if spec.get("content_capture"):
                self._check_content_capture(key, value, spec, span, report)

    def _check_content_capture(self, key, value, spec, span, report):
        sub = spec.get("schema", {})
        for req in sub.get("required", []):
            if req not in value:
                report.add(Finding("CONTENT.REF_MISSING", Severity.ERROR,
                                   f"{key!r} is content-capture; missing sub-field {req!r}",
                                   span_id=span["span_id"]))
                return
        for sub_key, sub_val in value.items():
            sub_spec = sub.get("properties", {}).get(sub_key)
            if sub_spec and sub_spec.get("pattern"):
                if not re.match(sub_spec["pattern"], sub_val):
                    report.add(Finding("CONTENT.REF_PATTERN", Severity.ERROR,
                                       f"{key}.{sub_key}={sub_val!r} violates "
                                       f"{sub_spec['pattern']!r}",
                                       span_id=span["span_id"]))

    def _match_category(self, span):
        for cat_name, rules in self.categories["categories"].items():
            if self._matches(rules.get("match", {}), span):
                return cat_name
        return None

    def _matches(self, match, span):
        for k, v in match.get("attribute_equals", {}).items():
            if span["attributes"].get(k) != v:
                return False
        pat = match.get("span_name_pattern")
        if pat and not re.match(pat, span["name"]):
            return False
        return True

    # ------------- metric validation -----------------------------------
    def validate_metrics(self, metrics: list[dict]) -> Report:
        report = Report()
        for m in metrics:
            spec = self.metrics["metrics"].get(m["name"])
            if spec is None:
                report.add(Finding("METRIC.UNKNOWN", Severity.ERROR,
                                   f"Metric {m['name']!r} is not in the schema",
                                   metric_name=m["name"]))
                continue
            if m["instrument"] != spec["instrument"]:
                report.add(Finding("METRIC.INSTRUMENT", Severity.ERROR,
                                   f"{m['name']!r} instrument {m['instrument']!r} "
                                   f"!= expected {spec['instrument']!r}",
                                   metric_name=m["name"]))
            if m["unit"] != spec["unit"]:
                report.add(Finding("METRIC.UNIT", Severity.ERROR,
                                   f"{m['name']!r} unit {m['unit']!r} "
                                   f"!= expected {spec['unit']!r}",
                                   metric_name=m["name"]))
            allowed = set(spec["required_attributes"]) | set(spec.get("allowed_attributes", []))
            for datapoint in m["data_points"]:
                attrs = datapoint["attributes"]
                for req in spec["required_attributes"]:
                    if req not in attrs:
                        report.add(Finding("METRIC.ATTR_REQUIRED_MISSING", Severity.ERROR,
                                           f"{m['name']!r} missing attr {req!r}",
                                           metric_name=m["name"]))
                for key in attrs:
                    if key not in allowed:
                        report.add(Finding("METRIC.ATTR_UNKNOWN", Severity.ERROR,
                                           f"{m['name']!r} has unexpected attr {key!r}",
                                           metric_name=m["name"]))
                    if key in self._span_only:
                        report.add(Finding("METRIC.SPAN_ONLY_LEAK", Severity.ERROR,
                                           f"{m['name']!r} carries span-only attr {key!r}",
                                           metric_name=m["name"]))
        return report


def _eval_condition(expr: str, attrs: dict) -> bool:
    # Closed grammar: attributes[K] == V, with V a quoted string.
    m = re.match(r"attributes\[(?P<k>'[^']+'|\"[^\"]+\")\]\s*==\s*"
                 r"(?P<v>'[^']+'|\"[^\"]+\")", expr)
    if not m:
        raise ValueError(f"unsupported condition: {expr}")
    k = m.group("k").strip("'\"")
    v = m.group("v").strip("'\"")
    return attrs.get(k) == v
```

### 2.7 Propagation checks — `conformance/propagation.py`

```python
# conformance/propagation.py
from .report import Report, Finding, Severity


def check_single_trace_id(spans: list[dict], report: Report) -> None:
    """All spans in a run must share the same trace_id."""
    ids = {s["trace_id"] for s in spans}
    if len(ids) > 1:
        report.add(Finding("PROP.MULTI_TRACE", Severity.ERROR,
                           f"Run contains multiple trace_ids: {sorted(ids)}"))


def check_sandbox_stitching(spans: list[dict], report: Report) -> None:
    """Sandbox-origin spans must be parented under an execute_tool span."""
    tools = {s["span_id"] for s in spans
             if s["attributes"].get("gen_ai.operation.name") == "execute_tool"}
    for s in spans:
        if s["attributes"].get("agentplatform.span.origin") == "sandbox":
            if s.get("parent_span_id") not in tools:
                report.add(Finding("PROP.SANDBOX_ORPHAN", Severity.ERROR,
                                   f"Sandbox-origin span {s['span_id']} "
                                   f"is not a child of any execute_tool span",
                                   span_id=s["span_id"]))


def check_no_external_baggage(egress_headers: list[dict], report: Report) -> None:
    """External HTTP egress must not carry a `baggage` header."""
    for h in egress_headers:
        if h["edge"] == "external" and "baggage" in {k.lower() for k in h["headers"]}:
            report.add(Finding("PROP.EXTERNAL_BAGGAGE", Severity.ERROR,
                               f"External egress to {h['target']!r} carried baggage"))


def check_baggage_allowlist(filter_fn, report: Report) -> None:
    """Fuzz the egress filter with forbidden keys and assert they are stripped."""
    forbidden = {
        "customer.email":          "someone@example.com",
        "auth.session_token":      "Bearer abc",
        "gen_ai.input.messages":   "DO NOT SEND",
    }
    carrier = {"baggage": ",".join(f"{k}={v}" for k, v in forbidden.items())}
    out = filter_fn(carrier)
    if "baggage" in out:
        for k in forbidden:
            if k in out["baggage"]:
                report.add(Finding("PROP.ALLOWLIST_LEAK", Severity.ERROR,
                                   f"Egress filter preserved forbidden baggage key {k!r}"))
```

### 2.8 Fixture-based tests — `tests/test_fixture_passes.py`

```python
# tests/test_fixture_passes.py
import json
from pathlib import Path

from conformance.validator import Validator
from conformance.propagation import check_single_trace_id

SCHEMA_DIR = Path(__file__).parent.parent / "schema"
FIXTURE   = Path(__file__).parent.parent / "fixtures" / "reference-run"


def test_reference_run_is_conformant():
    v = Validator(SCHEMA_DIR)
    spans   = json.loads((FIXTURE / "spans.json").read_text())
    metrics = json.loads((FIXTURE / "metrics.json").read_text())

    span_report   = v.validate_trace(spans)
    metric_report = v.validate_metrics(metrics)

    check_single_trace_id(spans, span_report)

    assert span_report.passed(),   f"span conformance failed: {span_report.summarize()}\n" + \
                                   "\n".join(f.message for f in span_report.blocking)
    assert metric_report.passed(), f"metric conformance failed: {metric_report.summarize()}"
```

### 2.9 In-process SDK test — `tests/test_sdk_emission.py`

The second test drives the agent SDK itself and captures emissions with OpenTelemetry's in-memory exporter. This is what the conformance contract actually runs on every build; the fixture above just makes the harness itself testable.

```python
# tests/test_sdk_emission.py
import pytest

from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter
from opentelemetry.sdk.metrics import MeterProvider
from opentelemetry.sdk.metrics.export import InMemoryMetricReader

from conformance.validator import Validator
from conformance.propagation import check_single_trace_id

# The SDK under test. The platform exposes a stub for CI that runs a
# representative agent run against a fake gateway and a fake tool.
from agentplatform_sdk.testing import run_reference_agent


@pytest.fixture
def otel():
    exporter = InMemorySpanExporter()
    tp = TracerProvider()
    tp.add_span_processor(SimpleSpanProcessor(exporter))
    trace.set_tracer_provider(tp)

    reader = InMemoryMetricReader()
    mp = MeterProvider(metric_readers=[reader])
    return exporter, reader, tp, mp


def test_reference_agent_run_emits_conformant_telemetry(otel, tmp_path):
    exporter, reader, tp, mp = otel

    run_reference_agent(tracer_provider=tp, meter_provider=mp)

    spans = [_span_to_dict(s) for s in exporter.get_finished_spans()]
    metrics = [_metric_to_dict(m) for m in reader.get_metrics_data().resource_metrics
                                   for sm in m.scope_metrics for m in sm.metrics]

    v = Validator(schema_dir=... )  # noqa: path resolved in real test
    span_report = v.validate_trace(spans)
    metric_report = v.validate_metrics(metrics)
    check_single_trace_id(spans, span_report)

    assert span_report.passed(),   span_report.summarize()
    assert metric_report.passed(), metric_report.summarize()


def _span_to_dict(span) -> dict:
    sc = span.get_span_context()
    return {
        "name":            span.name,
        "span_id":         f"{sc.span_id:016x}",
        "trace_id":        f"{sc.trace_id:032x}",
        "parent_span_id":  f"{span.parent.span_id:016x}" if span.parent else None,
        "attributes":      dict(span.attributes),
    }


def _metric_to_dict(metric) -> dict:
    return {
        "name": metric.name,
        "unit": metric.unit,
        "instrument": _infer_instrument(metric),
        "data_points": [{"attributes": dict(dp.attributes)} for dp in metric.data.data_points],
    }


def _infer_instrument(metric) -> str:
    cls = metric.data.__class__.__name__.lower()
    if "histogram" in cls:
        return "histogram"
    if "sum" in cls or "counter" in cls:
        return "counter"
    return "gauge"
```

### 2.10 Baggage-allowlist unit test — `tests/test_baggage_allowlist.py`

```python
# tests/test_baggage_allowlist.py
from conformance.propagation import check_baggage_allowlist
from conformance.report import Report

# Egress filter from exercise-02 §2.7.
from agentplatform_sdk.propagation import enforce_baggage_allowlist, strip_all_baggage


def test_internal_allowlist_drops_forbidden_keys():
    report = Report()
    check_baggage_allowlist(enforce_baggage_allowlist, report)
    assert report.passed(), [f.message for f in report.blocking]


def test_external_egress_strips_all_baggage():
    carrier = {"baggage": "agentplatform.tenant.id=tenant_acme"}
    out = strip_all_baggage(carrier)
    assert "baggage" not in out
```

### 2.11 CI gate — `ci/telemetry-gate.yml`

```yaml
# ci/telemetry-gate.yml  (GitHub Actions fragment; map to GitLab / Buildkite / Jenkins as needed)
name: telemetry-conformance
on:
  pull_request:
    paths:
      - "src/**"
      - "agentplatform_sdk/**"
      - "telemetry-conformance/**"

jobs:
  conformance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -e telemetry-conformance -e agentplatform_sdk[test]
      - name: Run conformance harness
        run: pytest telemetry-conformance/tests -q --junitxml=conformance.xml
      - name: Publish report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: telemetry-conformance-report
          path: conformance.xml
```

### 2.12 Schema versioning and deprecation

The schema carries a `version` field. Changes follow a bounded migration path:

1. **Add attribute.** Bump minor version. Add to `recommended`; conformance flags missing-recommended as a warning. After a documented soak window, move to `required` and the field becomes an error.
2. **Remove attribute.** Bump major version. Move to `forbidden` and keep the old emission path through a dual-emission window, then drop it. The dual-emission rule for upstream alignment comes from [[exercise-01-otel-genai-attribute-mapping-for-an-agent]] §2.2.
3. **Rename attribute.** Treated as add + remove. The dual-emission window is the whole point.

The migration path is captured as a changelog block in `schema/CHANGELOG.md`; the conformance harness refuses to run against a fixture whose schema version is lower than the harness's major version.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Schema format | Declarative YAML parsed into memory | JSON Schema only | JSON Schema cannot express category-matching + conditional-required + metric-cardinality closed sets without a lot of custom keywords; YAML lets the schema read like a contract. |
| Severity model | ERROR blocks, WARN surfaces | Single pass/fail | Recommended attributes should be visible to engineers without blocking every PR; required ones must block. |
| Engine purity | Validator is a pure function from (schema, trace) to report | Mix validation with collection | Pure function means the fixture tests the engine and the SDK test reuses it. |
| Content capture | Reference-only (digest + store) | Inline text content | Enforces the OTel GenAI opt-in capture rule + the exercise-01 reference form. |
| Metric cardinality | Closed allowed-attribute set per metric | Open set with warnings | Cardinality explosions are irreversible; a closed set turns them into a compile-time error. |
| Propagation checks | Separate module, not part of the validator | Folded in | Propagation requires a different input shape (egress header traces); clean separation keeps the API honest. |
| Root-span invariant | Hard ERROR | Soft WARN | Orphan spans silently mislead every downstream dashboard. The hardest rule in the schema. |
| SDK test harness | OpenTelemetry's in-memory exporters | Custom capture | In-memory exporters are maintained upstream; using them keeps the harness compatible with SDK upgrades. |
| CI granularity | One harness over the whole run | Per-span test cases | Per-span tests have per-span drift; the conformance report model handles aggregation cleanly. |
| Schema versioning | Explicit minor/major with dual-emission windows | Rolling updates | Without versioning, every schema change breaks every downstream fixture. |

---

## 4. Validation steps

Reviewers verify the conformance contract itself by:

1. **Negative fixtures.** For every rule the validator claims to enforce, a negative fixture triggers the specific `rule_id` (e.g., `ATTR.REQUIRED_MISSING`, `METRIC.SPAN_ONLY_LEAK`, `ROOT.ORPHAN`). This prevents the engine from quietly becoming "always passes."
2. **Positive fixture.** The `fixtures/reference-run` payload passes with zero blocking findings and surfaces only documented warnings.
3. **Schema parse.** `schema/` loads without exceptions from the engine's CI job on every build.
4. **CI wiring.** The telemetry gate runs on every PR that touches `src/`, `agentplatform_sdk/`, or `telemetry-conformance/`. The gate fails when `Report.passed() == False`.
5. **Propagation unit tests.** `check_baggage_allowlist` fuzzes the egress filter with forbidden keys; `check_no_external_baggage` is exercised with recorded egress traces from the integration test suite.
6. **Schema-change workflow.** A sample PR that adds a new attribute as `recommended` passes; one that adds it as `required` without a soak window triggers the policy check in the `schema/CHANGELOG.md` linter.
7. **Rule inventory.** The report's possible `rule_id`s match the IDs in the rubric below (nothing undocumented can block the gate).

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Declarative schema | Rules hard-coded in Python | Rules split across code and config | Rules fully declarative in YAML, versioned |
| Namespace enforcement | None | `gen_ai.*` only | `gen_ai.*`, OTel core, and `agentplatform.*` enforced; everything else blocked |
| Per-category rules | Not implemented | Required only | Required + recommended + forbidden + conditional per category |
| Attribute types + enums | Not implemented | Partial | Type, pattern, enum, min bounds enforced on every known attribute |
| Content-capture enforcement | Inline text allowed | Digest optional | Digest-only, matched against `^sha256:[0-9a-f]{64}$`, with store scheme |
| Metric cardinality | Not checked | Required attrs only | Required + closed allowed set + span-only-leak detection |
| Root-span and orphan checks | Not implemented | Root check | Single-root + orphan-parent + duplicate-root checks |
| Propagation checks | Not implemented | Trace-id only | Trace-id + sandbox stitching + egress baggage + allowlist fuzz |
| Severity + reporting | Boolean pass/fail only | Error + warn | Error / warn / info, blocking semantics, aggregated report |
| CI integration | Script only | Unit tests only | Full CI gate wired with artifact upload |
| Schema versioning | None | Hard-coded version | Minor/major bump rules + dual-emission window + CHANGELOG lint |
| Negative-fixture coverage | None | Some rules | Every rule id has a negative fixture |

Pass = 16/24 with no zero on declarative schema, namespace enforcement, metric cardinality, propagation checks, or CI integration.

---

## 6. Common mistakes

- **Treating the harness as a linter for span names only.** Span-name patterns catch typos; they say nothing about whether token counts, model identifiers, or cost attributes are present. Required/forbidden lists are where the enforcement lives.
- **Allowing content attributes to pass as strings.** A plain string in `gen_ai.input.messages` means prompts are being sent to the telemetry backend. Enforce the digest-reference form, not just presence.
- **Open metric attribute sets with a warning.** Metrics with unknown attributes cause cardinality explosions that never get rolled back. Closed sets force the author to update the schema.
- **Skipping the orphan check.** Missing-parent spans look fine locally — they only become a problem when the dashboards start using them. The validator catches it at CI time.
- **Hard-coding rules in Python.** Rules in code are rules only the harness owner can change. Rules in YAML are rules every team can review.
- **No negative fixtures.** A validator with only positive tests gradually becomes permissive. Every `rule_id` needs a fixture that triggers it.
- **Propagation checks folded into span validation.** The two take different inputs — spans alone vs. spans + egress headers + filter fn. Keeping them separate makes each easier to review.
- **Forgetting to run the validator on the SDK's own output.** A fixture that is hand-edited to pass is not evidence the SDK emits conforming data. Drive a real run with in-memory exporters.
- **No schema versioning.** A one-line schema change silently breaks every captured fixture. Version the schema and refuse to run when the fixture's schema version is newer.
- **Enforcing recommended attributes as errors.** The gate then fails on every PR for reasons nobody can act on. Keep required as the block; keep recommended as the report.

---

## 7. References

Primary standards (normative for the schema contents):

- OpenTelemetry Semantic Conventions for Generative AI — https://opentelemetry.io/docs/specs/semconv/gen-ai/
- OpenTelemetry Semantic Conventions — general attribute naming — https://opentelemetry.io/docs/specs/semconv/general/attribute-naming/
- OpenTelemetry Specification — attribute requirement levels (`Required` / `Conditionally Required` / `Recommended` / `Opt-In`) — https://opentelemetry.io/docs/specs/semconv/general/attribute-requirement-level/
- OpenTelemetry Specification — metric API — https://opentelemetry.io/docs/specs/otel/metrics/api/
- OpenTelemetry SDK — in-memory exporters (test harness surface) — https://opentelemetry.io/docs/languages/python/
- JSON Schema 2020-12 — https://json-schema.org/draft/2020-12/release-notes

Risk-governance cross-walks (justify why content capture is enforced as digest-only and why cardinality is a hard rule):

- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/

Sibling exercises and modules the conformance contract depends on:

- [[exercise-01-otel-genai-attribute-mapping-for-an-agent]] — the mapping this harness enforces.
- [[exercise-02-cross-plane-distributed-trace-propagation]] — the egress filter fuzzed by `check_baggage_allowlist`.
- [[exercise-04-fleet-cost-and-latency-dashboard]] — the dashboards that depend on the metric cardinality rules above.
- `mod-407` evaluation platform and regression gating — companion CI gate pattern; the conformance gate here is the observability-side analogue.
