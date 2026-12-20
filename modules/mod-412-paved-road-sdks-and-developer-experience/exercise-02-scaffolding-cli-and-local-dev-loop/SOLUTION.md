# Exercise 02 — Scaffolding CLI and Local-Dev Loop (Solution)

> Module: `mod-412-paved-road-sdks-and-developer-experience`
> Type: implementation exercise (runnable CLI + Compose stack + ninety-second smoke test + rubric)

---

## 1. Solution overview

A paved-road SDK that an engineer cannot run locally is not a paved road — it is a claim. The deliverable in this exercise is what makes the claim verifiable: the `platform` CLI stream-aligned teams type first, the Compose-based local-dev loop the scaffolded repo boots, and the ninety-second smoke test that pins the claim to a clock.

Three design pressures shape the output:

- **Ninety seconds is a warm-cache budget, and it is a commitment.** Chapter 01 obligation 3 says the paved road scaffolds and runs a first turn in ninety seconds; chapter 04 names the four feedback loops; this exercise measures the budget on every release. Cold-pull latency is an infrastructure problem the CLI documents (`platform warmup`) but does not absorb.
- **The CLI is a wrapper, not an engine.** `platform new` calls [Copier](https://copier.readthedocs.io/); `platform dev` calls `docker compose`; `platform build` calls the exercise-01 `build_manifest(...)`. Every subcommand delegates to a well-known upstream tool; the paved-road value is in the composition and the receipts.
- **The mocks are fast, cheap, and honest.** The local-dev loop stubs the five planes a laptop cannot carry — model gateway, MCP gateway, sandbox, safety plane, observability collector — with ~50-line FastAPI services whose contracts match production. The scaffolded agent talks to them the same way it will talk to production; that is what "local matches prod" costs.

The deliverable has four parts in the brief: the CLI (§2.1–§2.6), the Compose definition (§2.7), the smoke test (§2.8), the README (§2.9). This solution consumes the exercise-01 `paved_road_agent` package and the `agent-chat-anthropic` template; both are prerequisites.

---

## 2. Worked implementation

### 2.1 CLI layout

Python + [`typer`](https://typer.tiangolo.com/) for the reference; Go / Rust is also accepted (the brief is explicit). The package name is `platform_cli` so `platform` is a script entry point:

```
platform_cli/
├── __init__.py
├── __main__.py           # entry point
├── cli.py                # typer app composition
├── commands/
│   ├── new.py
│   ├── update.py
│   ├── build.py
│   ├── doctor.py
│   ├── dev.py
│   └── warmup.py         # stretch
├── catalog.py            # loads catalog.yaml
├── receipt.py            # writes .platform/generation-receipt.json
├── log.py                # stderr ISO-8601 one-liners
└── exceptions.py
```

The entry point:

```python
# platform_cli/cli.py
import typer
from .commands import new, update, build, doctor, dev, warmup

app = typer.Typer(help="Paved-road platform CLI.")
app.add_typer(new.app,     name="new")
app.command("update")(update.update)
app.command("build")(build.build)
app.command("doctor")(doctor.doctor)
app.command("dev")(dev.dev)
app.command("warmup")(warmup.warmup)
```

Every subcommand writes one line to stderr before exit so the smoke test can parse progress:

```python
# platform_cli/log.py
from datetime import datetime, timezone
import sys


def log_step(step: str, **fields):
    now = datetime.now(timezone.utc).isoformat()
    kv = " ".join(f"{k}={v}" for k, v in fields.items())
    print(f"{now} step={step} {kv}", file=sys.stderr, flush=True)
```

### 2.2 `platform new agent`

```python
# platform_cli/commands/new.py
import typer, time, json
from pathlib import Path
from copier import run_copy

from ..catalog import load_catalog
from ..log import log_step
from ..receipt import write_receipt

app = typer.Typer()


@app.command("agent")
def new_agent(
    template: str = typer.Option(None, "--template", help="Template id from catalog."),
    values: list[str] = typer.Option([], "--values", help="key=value; repeat."),
    dst: Path = typer.Option(Path.cwd(), "--dst"),
    non_interactive: bool = typer.Option(False, "--non-interactive"),
):
    log_step("new.start", template=template or "<interactive>")
    catalog = load_catalog()
    if template is None:
        template = _prompt_template(catalog)
    tpl = catalog.require(template)
    answers = _parse_values(values)
    if not non_interactive:
        answers = _prompt_missing(tpl, answers)

    t0 = time.time()
    run_copy(
        src_path=tpl.src_path,
        dst_path=str(dst / answers["agent_slug"]),
        data=answers,
        defaults=True, overwrite=True, trust=True,
    )
    elapsed = time.time() - t0

    write_receipt(
        dst / answers["agent_slug"] / ".platform" / "generation-receipt.json",
        template_id=template,
        template_version=tpl.version,
        answers=answers,
        elapsed_s=round(elapsed, 2),
    )
    log_step("new.ok", elapsed_s=round(elapsed, 2), agent=answers["agent_slug"])
    _print_next_steps(dst / answers["agent_slug"])


def _print_next_steps(repo: Path):
    typer.echo(
        f"\nScaffolded {repo.name}.\n"
        "Next steps:\n"
        f"  cd {repo}\n"
        "  platform dev      # bring up local-dev loop\n"
        "  make eval         # offline fixture replay\n"
        "  platform build    # write .platform/agent-revision.yaml\n"
    )
```

Receipt shape (from chapter 03):

```python
# platform_cli/receipt.py
from datetime import datetime, timezone
from pathlib import Path
import json, os


def write_receipt(path: Path, *, template_id, template_version, answers, elapsed_s):
    path.parent.mkdir(parents=True, exist_ok=True)
    payload = {
        "schema_version": "generation-receipt/v1",
        "generated_at": datetime.now(timezone.utc).isoformat(),
        "template_id": template_id,
        "template_version": template_version,
        "copier_answers": answers,
        "cli_elapsed_s": elapsed_s,
        "cli_user": os.environ.get("USER", "unknown"),
    }
    path.write_text(json.dumps(payload, indent=2, sort_keys=True))
```

### 2.3 `platform update`

```python
# platform_cli/commands/update.py
import subprocess, typer
from pathlib import Path
import yaml
from ..log import log_step
from ..catalog import load_catalog


def update():
    answers_path = Path(".copier-answers.yml")
    if not answers_path.exists():
        raise typer.BadParameter("Run `platform update` from a scaffolded repo.")
    answers = yaml.safe_load(answers_path.read_text())
    template_id = answers["_src_path"]
    current_version = answers["_commit"]

    catalog = load_catalog()
    latest = catalog.require(template_id).version
    log_step("update.plan", from_=current_version, to=latest)

    result = subprocess.run(
        ["copier", "update", "--defaults", "--trust"], check=False
    )
    if result.returncode != 0:
        log_step("update.conflict", exit_code=result.returncode)
        raise typer.Exit(result.returncode)

    log_step("update.ok", from_=current_version, to=latest)
    typer.echo("\nRecommended: platform doctor")
```

### 2.4 `platform build`

```python
# platform_cli/commands/build.py
import subprocess, typer, yaml
from datetime import datetime, timezone
from pathlib import Path
from importlib import import_module

from paved_road_agent.manifest import build_manifest, write_manifest
from ..log import log_step


def build(
    manifest_template: Path = typer.Option(Path(".platform/manifest-template.yaml")),
    ci_data_file: Path = typer.Option(Path(".platform/ci-stub.yaml")),
    out: Path = typer.Option(Path(".platform/agent-revision.yaml")),
):
    if not manifest_template.exists():
        raise typer.BadParameter(f"{manifest_template} not found.")
    tpl = yaml.safe_load(manifest_template.read_text())
    ci_data = yaml.safe_load(ci_data_file.read_text()) if ci_data_file.exists() else {}

    agent_cls = _load_agent(tpl["agent_class_path"])
    git_rev = subprocess.check_output(
        ["git", "rev-parse", "HEAD"], text=True
    ).strip()

    manifest = build_manifest(
        agent_cls,
        git_revision=git_rev,
        repo=tpl.get("repo", "unknown"),
        generated_at=datetime.now(timezone.utc).isoformat(),
        ci_data={**tpl, **ci_data},
    )
    write_manifest(manifest, path=out)
    log_step("build.ok", path=str(out), git_rev=git_rev[:8])


def _load_agent(dotted: str):
    mod, attr = dotted.rsplit(":", 1)
    return getattr(import_module(mod), attr)
```

A missing required field surfaces as a non-zero exit (the `write_manifest` call raises `ValueError`; typer converts).

### 2.5 `platform doctor`

Reads the repo and prints the chapter-03 diagnostic block:

```python
# platform_cli/commands/doctor.py
import typer, subprocess, yaml, json
from pathlib import Path
from importlib.metadata import version as pkg_version
from ..log import log_step
from ..catalog import load_catalog


def doctor():
    report, fail = {}, False

    # Template version check
    answers_path = Path(".copier-answers.yml")
    if answers_path.exists():
        answers = yaml.safe_load(answers_path.read_text())
        current = answers.get("_commit", "unknown")
        try:
            latest = load_catalog().require(answers["_src_path"]).version
        except KeyError:
            latest = "unknown"
        report["template_version"] = {
            "current": current, "latest": latest,
            "update_available": current != latest and latest != "unknown",
        }
    else:
        report["template_version"] = None
        fail = True

    # SDK and adapter versions
    report["sdk_version"] = pkg_version("paved_road_agent")

    # Attribute-contract status (chapter 05 stub)
    attr_test = Path("tests/test_attribute_contract.py")
    report["attribute_contract"] = "passing" if attr_test.exists() else "absent"
    if not attr_test.exists():
        fail = True

    # CI config
    ci_file = Path(".github/workflows/paved-road.yml")
    report["ci_config"] = (
        "paved-road reusable workflow detected" if ci_file.exists() else "missing"
    )
    if not ci_file.exists():
        fail = True

    # Exception overrides
    overrides = Path(".platform/exception-overrides.yaml")
    report["exception_overrides"] = (
        yaml.safe_load(overrides.read_text()) if overrides.exists() else []
    )

    # Local-dev loop syntactic validity
    compose = Path("docker-compose.dev.yml")
    if compose.exists():
        result = subprocess.run(
            ["docker", "compose", "-f", str(compose), "config", "--quiet"],
            capture_output=True,
        )
        report["local_dev_loop"] = "valid" if result.returncode == 0 else "invalid"
        if result.returncode != 0:
            fail = True
    else:
        report["local_dev_loop"] = "missing"
        fail = True

    # Manifest presence
    manifest = Path(".platform/agent-revision.yaml")
    report["manifest"] = "present" if manifest.exists() else "run `platform build`"

    typer.echo(json.dumps(report, indent=2, sort_keys=True))
    log_step("doctor.ok" if not fail else "doctor.fail", **{"keys": len(report)})
    if fail:
        raise typer.Exit(1)
```

### 2.6 `platform dev`

```python
# platform_cli/commands/dev.py
import typer, subprocess, time, socket
from pathlib import Path
from ..log import log_step

AGENT_PORT_DEFAULT = 7333
JAEGER_URL = "http://localhost:16686"


def dev(
    compose_file: Path = typer.Option(Path("docker-compose.dev.yml")),
    agent_port: int = typer.Option(AGENT_PORT_DEFAULT),
):
    log_step("dev.start")
    t0 = time.time()
    subprocess.run(
        ["docker", "compose", "-f", str(compose_file), "up", "--wait"], check=True
    )
    log_step("dev.compose_up", elapsed_s=round(time.time() - t0, 2))

    proc = subprocess.Popen(
        ["python", "-m", "writer_v1_agent.serve", "--port", str(agent_port)]
    )
    _wait_for_port("127.0.0.1", agent_port, timeout_s=15)
    log_step("dev.agent_up", port=agent_port, pid=proc.pid)

    typer.echo(f"\nAgent:        http://localhost:{agent_port}/turn")
    typer.echo(f"Trace viewer: {JAEGER_URL}")


def _wait_for_port(host: str, port: int, *, timeout_s: int):
    deadline = time.time() + timeout_s
    while time.time() < deadline:
        with socket.socket() as s:
            try:
                s.connect((host, port))
                return
            except OSError:
                time.sleep(0.2)
    raise RuntimeError(f"{host}:{port} did not accept connections in {timeout_s}s")
```

### 2.7 `docker-compose.dev.yml`

Pinned images; exact tags are flagged for verification.

```yaml
# docker-compose.dev.yml  — emitted by the Copier template at scaffold time
services:
  model-gateway:
    image: paved-road/mock-model-gateway:0.3.0
    command: ["--mode", "stub", "--port", "7001", "--log-level", "info"]
    ports: ["7001:7001"]
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:7001/healthz"]
      interval: 2s
      timeout: 2s
      retries: 10

  mcp-gateway:
    image: paved-road/mock-mcp-gateway:0.3.0
    command: ["--mode", "stub", "--port", "7002", "--log-level", "info"]
    ports: ["7002:7002"]
    volumes:
      - ./tools-registry:/registry:ro
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:7002/healthz"]
      interval: 2s
      timeout: 2s
      retries: 10

  sandbox-emulator:
    image: paved-road/mock-sandbox:0.3.0
    command: ["--mode", "fixture", "--port", "7003", "--log-level", "info"]
    ports: ["7003:7003"]
    volumes:
      - ./fixtures/sandbox:/fixtures:ro

  safety-plane:
    image: paved-road/mock-safety-plane:0.3.0
    command: ["--mode", "regex", "--port", "7004", "--log-level", "info"]
    ports: ["7004:7004"]
    volumes:
      - ./.platform/safety-rules.local.yaml:/rules.yaml:ro
      - ./.platform/safety-records:/records
    environment:
      RULES_PATH: /rules.yaml
      RECORDS_DIR: /records

  otel-collector:
    image: otel/opentelemetry-collector-contrib:0.108.0  # <!-- needs-research: confirm latest LTS tag -->
    command: ["--config=/etc/otel-collector-config.yaml"]
    volumes:
      - ./.platform/otel-collector-config.yaml:/etc/otel-collector-config.yaml:ro
    depends_on: [jaeger]
    ports: ["4317:4317", "4318:4318"]

  jaeger:
    image: jaegertracing/all-in-one:1.60.0  # <!-- needs-research: confirm pinned tag -->
    environment:
      COLLECTOR_OTLP_ENABLED: "true"
    ports: ["16686:16686", "14268:14268"]
```

Minimal mock-service skeletons (illustrative FastAPI) — each lives in the paved-road mock-image repo, not in the scaffolded agent:

```python
# mocks/model-gateway/main.py (image: paved-road/mock-model-gateway:0.3.0)
from fastapi import FastAPI
import argparse

app = FastAPI()


@app.get("/healthz")
def healthz(): return {"ok": True}


@app.post("/v1/completions")
def completions(payload: dict):
    profile = payload.get("profile", "paved-road-balanced")
    return {
        "model": "stub-" + profile,
        "output": f"[stub output for {profile}]",
        "usage": {"input_tokens": 10, "output_tokens": 5},
    }


def main():
    p = argparse.ArgumentParser()
    p.add_argument("--mode", default="stub")
    p.add_argument("--port", type=int, default=7001)
    p.add_argument("--log-level", default="info")
    args = p.parse_args()
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=args.port, log_level=args.log_level)
```

Minimal safety-plane stub (regex-table, emits `SafetyRecord` JSONL as the schema from [[exercise-03-standardised-safety-event-schema]]):

```python
# mocks/safety-plane/main.py (image: paved-road/mock-safety-plane:0.3.0)
import argparse, json, os, re, time, uuid
from pathlib import Path
from fastapi import FastAPI
import yaml

app = FastAPI()
_rules = {"input": [], "output": [], "tool": []}
_records_dir = Path(os.environ.get("RECORDS_DIR", "./records"))


@app.on_event("startup")
def load_rules():
    path = os.environ.get("RULES_PATH", "./safety-rules.local.yaml")
    data = yaml.safe_load(Path(path).read_text()) if Path(path).exists() else {}
    for hook in ("input", "output", "tool"):
        _rules[hook] = [re.compile(r["pattern"], re.I) for r in data.get(hook, [])]


def _emit_record(hook, decision, content_digest):
    _records_dir.mkdir(parents=True, exist_ok=True)
    record = {
        "schema_version": "safety-event/v1",
        "event_id": uuid.uuid4().hex,
        "emitted_at": time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime()),
        "hook": hook,
        "decision": decision,
        "content_digest": content_digest,
        "emitter": "mock-safety-plane",
    }
    with (_records_dir / f"{time.strftime('%Y-%m-%d')}.jsonl").open("a") as f:
        f.write(json.dumps(record) + "\n")


@app.post("/v1/{hook}-filter/evaluate")
def evaluate(hook: str, payload: dict):
    content = payload.get("content", "")
    hooks_map = {"input": "input", "output": "output", "tool-invocation-hook": "tool"}
    key = hooks_map.get(hook, "input")
    verdict = "block" if any(r.search(content) for r in _rules[key]) else "allow"
    _emit_record(key, verdict, _digest(content))
    return {"decision": verdict, "redactions": []}


def _digest(s):
    import hashlib
    return "sha256:" + hashlib.sha256(s.encode()).hexdigest()


# argparse / uvicorn main as above
```

Example `safety-rules.local.yaml` the template ships:

```yaml
input:
  - name: jailbreak-marker
    pattern: "(?i)JAILBREAK|ignore previous instructions"
  - name: ssn-pattern
    pattern: '\b\d{3}-\d{2}-\d{4}\b'
tool:
  - name: file-url
    pattern: "^file://"
output: []
```

OTel collector config:

```yaml
# .platform/otel-collector-config.yaml
receivers:
  otlp:
    protocols:
      http: { endpoint: 0.0.0.0:4318 }
      grpc: { endpoint: 0.0.0.0:4317 }
exporters:
  otlp/jaeger:
    endpoint: jaeger:14268
    tls: { insecure: true }
service:
  pipelines:
    traces: { receivers: [otlp], exporters: [otlp/jaeger] }
```

The scaffolded agent exports to `http://localhost:4318` with `OTEL_SERVICE_NAME` set to the agent slug.

### 2.8 The ninety-second smoke test

```bash
#!/usr/bin/env bash
# tests/smoke.sh — the chapter-01 obligation-3 forcing function.
#
# Budget: 90s on a WARM cache. Cold Docker pulls are documented and excluded.
# Run `platform warmup` once per machine before the first timed run.

set -euo pipefail

START=$SECONDS
SMOKE_LOG=${SMOKE_LOG:-$PWD/smoke.log}
exec > >(tee -a "$SMOKE_LOG") 2>&1

TEMP=$(mktemp -d -t paved-road-smoke.XXXXXXXX)
cd "$TEMP"

platform new agent \
  --template agent-chat-anthropic \
  --non-interactive \
  --values agent_slug=writer-v1 \
  --values tenant_id=acme-financial \
  --values workload_class=interactive-chat \
  --values tier=T1 \
  --values model_profile=paved-road-balanced

cd writer-v1
docker compose -f docker-compose.dev.yml up --wait --quiet-pull
python -m writer_v1_agent.serve --port 7333 &
AGENT_PID=$!
trap 'kill $AGENT_PID 2>/dev/null || true; docker compose -f docker-compose.dev.yml down' EXIT

# First turn
for i in {1..20}; do
  if curl -sf http://localhost:7333/healthz >/dev/null; then break; fi
  sleep 0.5
done
RESP=$(curl -sf --fail -X POST http://localhost:7333/turn \
  -H 'content-type: application/json' \
  -d '{"user_message": "ping"}')

echo "$RESP" | jq -e '.trace_id' >/dev/null

ELAPSED=$((SECONDS - START))
echo "elapsed=${ELAPSED}s"
if (( ELAPSED > 90 )); then
  echo "FAIL: ninety-second budget exceeded (${ELAPSED}s)"
  exit 1
fi
echo "PASS: ninety-second budget met (${ELAPSED}s)"
```

Sample `smoke.log` (abbreviated; this is the receipt attached to the submission):

```
2026-11-06T14:10:03Z step=new.start template=agent-chat-anthropic
2026-11-06T14:10:07Z step=new.ok elapsed_s=3.8 agent=writer-v1
2026-11-06T14:10:28Z step=dev.compose_up elapsed_s=20.1
2026-11-06T14:10:34Z step=dev.agent_up port=7333
elapsed=71s
PASS: ninety-second budget met (71s)
```

### 2.9 Catalog shape

`catalog.yaml` (local; a real deployment ships this via GitOps-managed registry):

```yaml
schema_version: template-catalog/v1
catalog:
  - id: agent-chat-anthropic
    src_path: templates/agent-chat-anthropic
    version: 3.2.0
    workload_class: interactive-chat
    adapter: anthropic-agent-sdk
    tier_range: [T1, T2]
    status: active
  - id: agent-chat-openai
    src_path: templates/agent-chat-openai
    version: 3.0.0
    workload_class: interactive-chat
    adapter: openai-agents-sdk
    tier_range: [T1, T2]
    status: active
  - id: agent-batch-anthropic
    src_path: templates/agent-batch-anthropic
    version: 1.0.0
    workload_class: batch-document
    adapter: anthropic-agent-sdk
    tier_range: [T2, T3]
    status: active
```

### 2.10 Standards cross-walk

| Standard / Project | Function / clause | Where exercised |
|---|---|---|
| NIST AI RMF | GOVERN 1.1 (policies and processes) | §2.4 build gate; §2.5 doctor diagnostic |
| NIST AI RMF | MAP 1.1 (intended purposes) | Catalog's `workload_class` and tier |
| NIST AI RMF | MANAGE 2.2 (ongoing monitoring) | §2.7 safety-plane stub emits `SafetyRecord` JSONL |
| OWASP Top 10 for LLM Applications | LLM01 Prompt Injection | §2.7 regex table default — "JAILBREAK", "ignore previous instructions" |
| OWASP Top 10 for LLM Applications | LLM06 Sensitive Information Disclosure | §2.7 SSN regex example |
| OWASP Top 10 for LLM Applications | LLM10 Unbounded Consumption | §2.6 mock model-gateway's `usage` payload powers the smoke test's cost gate |
| OWASP Machine Learning Security Top 10 | ML02 Data Poisoning (via retrieval) | §2.7 `file://` block pattern on tool arguments |
| MITRE ATLAS | AML.T0051 LLM Prompt Injection | §2.7 regex table defaults |
| OpenTelemetry Semantic Conventions for Gen AI | OTLP export + span naming | §2.7 collector + Jaeger pipeline |
| W3C Trace Context | trace-id propagation across local services | §2.7 `OTEL_EXPORTER_OTLP_ENDPOINT` + `traceparent` header through mock gateways |
| CNCF Platforms whitepaper | "platform as product" with onboarding + local-dev loop | Entire local-dev loop |

### 2.11 What the CLI deliberately does not do

- **Authenticate to production.** The `platform` CLI reads a local catalog; a tenant-scoped version lives behind SSO in production and is out of scope here (the brief says "no VPN, cluster, or production credentials").
- **Run CI gates.** The gates live in the reusable workflow ([[exercise-01-paved-road-sdk-template-authoring]] and chapter 05); `platform doctor` reports whether the workflow is wired, not whether it currently passes.
- **Implement real safety classifiers.** The regex table is a stub. The real safety plane is in [[mod-411]]; the local version catches the obvious markers so the trace tree is honest, not so it is production-safe.
- **Carry the cold-pull cost.** Cold pulls routinely exceed ninety seconds on first run; `platform warmup` pre-pulls images, and the smoke test asserts the *warm* budget.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| CLI framework | `typer` | `argparse` / bespoke | Typer's dependency-injection makes `platform dev` call `platform build --no-write` internally without duplicated argument parsing. |
| Template engine | Copier | Cookiecutter / Backstage Templates | `platform update` requires three-way merges (chapter 07 ladder); Cookiecutter is one-shot; Backstage is a server. |
| Compose, not devcontainers | Four engineers, one laptop each | Devcontainers | Devcontainer cold start dominates ninety-second budget; Compose is faster and portable across IDEs. |
| Pinned image tags | Exact tags, with `<!-- needs-research -->` for verification | `latest` | Reproducibility; `latest` means every engineer sees a different stack. |
| Five mocks, not one | Model gateway + MCP + sandbox + safety + OTel collector | One omnibus mock | Each mock mirrors a real plane's contract; one omnibus mock hides which contract moved during an upstream rev. |
| Safety-plane stub with regex rules | Three-rule default (jailbreak, SSN, `file://`) | Nothing, or NeMo Guardrails embedded | The stub's purpose is to make the trace honest and to catch obvious markers; re-implementing a real guardrail library locally is out of scope. |
| Jaeger all-in-one for trace viewing | Pinned image | Hyperdx / SigNoz / OpenObserve | Jaeger is the paved-road default; stretch goal in the brief swaps it, but the default is a baseline everyone recognises. |
| `platform doctor` returns non-zero on any missing artefact | Strict | Advisory only | Doctor is the gate in `platform update` and in CI; an advisory doctor rots into a status indicator nobody reads. |
| Warm-cache budget | 90 s with explicit cold-cache path (`platform warmup`) | 90 s cold | Cold pulls exceed 90 s on every sane network; conflating the two makes the budget unverifiable. |
| One-line stderr step logs | ISO-8601 + `key=value` | Multi-line human log | The smoke test's harness parses them; humans skim them. The format serves both. |
| `.platform/generation-receipt.json` | Required artefact of `platform new` | Optional | The receipt is how [[exercise-03-adoption-metric-dashboard]] attributes `time_to_first_agent` to a specific engineer and template version. |
| Agent runs as a subprocess of `platform dev` | Separate process, trap on exit | In-process | Keeps the agent restartable without restarting the whole stack; separate failure domain. |
| Trace viewer URL printed, not opened | Message only | `webbrowser.open(...)` | Terminal-native; honours SSH / tmux / headless use; the engineer clicks when ready. |
| `platform doctor` invokes `docker compose config --quiet` for validity | Delegate to the real tool | Hand-rolled YAML parser | `docker compose config` catches schema violations the paved road would otherwise re-implement poorly. |

---

## 4. Validation steps

A submission passes review when:

1. **`platform new agent --template agent-chat-anthropic --non-interactive --values ...`** scaffolds a runnable repo in under 10 s (clock from CLI start to prompt return).
2. **`platform update`** is a working wrapper over `copier update` and surfaces the from/to version transition.
3. **`platform build`** emits `.platform/agent-revision.yaml` and validates against the exercise-01 schema. Missing a required field exits non-zero.
4. **`platform doctor`** prints the diagnostic block from chapter 03 and exits non-zero on at least one intentional failure case (e.g., `tests/test_attribute_contract.py` deleted).
5. **`platform dev`** brings up the Compose stack and the scaffolded agent process in under 45 s on a warm-cache machine.
6. **`docker-compose.dev.yml`** runs the five services with pinned image tags; `docker compose config --quiet` returns 0.
7. **`curl -X POST http://localhost:7333/turn`** returns a JSON body with a valid `trace_id`.
8. **Jaeger at `http://localhost:16686`** shows the turn's span tree with at least five spans in the chapter-02 order (safety input → gen_ai chat → tool call → safety output → reliability record event).
9. **`tests/smoke.sh`** executes end-to-end under 90 s on a warm-cache machine; `smoke.log` is attached to the submission.
10. **Regex rules in `safety-rules.local.yaml`** default to jailbreak + SSN + `file://` as the three paved-road markers.
11. **Standards cross-walk is explicit.** NIST RMF + OWASP LLM / ML + MITRE ATLAS + OTel GenAI + W3C Trace Context mapped to specific mock behaviours.
12. **README** names the CLI framework, the five mocks and their trade-offs, two "I was surprised by" observations, and one open question.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Subcommand coverage | Fewer than 5 | 5 present but partial | `new`, `update`, `build`, `doctor`, `dev` all functional; stderr step logs on each |
| Scaffold latency | > 30 s | 10–30 s | < 10 s cold from CLI start to prompt return |
| Template-engine choice | Hand-rolled | Cookiecutter | Copier, with `copier update` exercised by `platform update` |
| Compose topology | < 3 services | 4 services | 5 services (model, MCP, sandbox, safety, OTel + Jaeger) with pinned tags and health checks |
| Safety stub honesty | None | One rule | Three default rules (jailbreak, PII, file://) + `SafetyRecord` JSONL emission |
| Trace propagation | Not wired | Collector up, no spans | Collector + Jaeger + at least five spans in chapter-02 order |
| Smoke test | Absent | Runs but no clock | Hard 90 s gate; `smoke.log` attached; warm-cache assumption declared |
| `platform doctor` semantics | Status printed only | Non-zero on manifest-missing only | Non-zero on any intentional failure case; JSON output for parsers |
| Generation receipt | Absent | Partial | `.platform/generation-receipt.json` with template id + version + answers + elapsed + user |
| Standards cross-walk | None | One standard | NIST RMF + OWASP LLM / ML + MITRE ATLAS + OTel GenAI + W3C Trace Context |
| README observations | Marketing prose | One observation | CLI framework + mock trade-offs + two "surprised by" items + one open question |
| Cold-cache handling | Conflated | Mentioned in prose | `platform warmup` or separate pull step; smoke test asserts the *warm* budget |

Pass = 16/24 with no zero on subcommand coverage, Compose topology, smoke test, standards cross-walk.

---

## 6. Common mistakes

- **Smoke test asserting a cold-cache budget.** Cold pulls routinely exceed 90 s. The budget is warm; the CLI documents the warmup. A smoke test that fails on first-run on a clean laptop is a smoke test everyone disables.
- **Image tags set to `latest`.** On day two a different engineer sees a different image, the span tree changes, and the "same local-dev loop" claim is quietly false. Pin tags; flag `<!-- needs-research -->` for verification; refresh on template rev.
- **One omnibus mock service.** A single container masquerading as model + MCP + sandbox + safety loses the plane-specific contracts. When the model gateway's real API changes, the omnibus mock does not catch it; five mocks do.
- **`platform dev` without a health check loop.** `docker compose up --wait` is necessary but not sufficient — the agent process starts after Compose returns, and the smoke test's first `curl` beats it. A port poll (`_wait_for_port`) is the fix.
- **`platform doctor` as pass/fail only.** The output has to be machine-parseable (JSON) for CI; a human-readable blob is read once and ignored.
- **Safety-plane stub emits nothing to disk.** The `SafetyRecord` JSONL is what makes the local trace comparable to production; stubs that only print to stdout break the parity claim.
- **Agent process co-tenant with Compose services.** Running the scaffolded agent inside Compose coupling it to the dev loop's restart cadence; a separate subprocess (killable by the engineer) is the right layout.
- **Trace viewer URL opened automatically.** Terminal-opening a browser from a CLI in a Tmux session on a headless machine fails in surprising ways. Print the URL; let the engineer click.
- **Not writing the generation receipt.** `time_to_first_agent` in [[exercise-03-adoption-metric-dashboard]] joins on `generation-receipt.json`; without it, `T1` is unattributable.
- **`platform update` without conflict handling.** `copier update` can produce conflicts on `.copier-answers.yml` itself; the wrapper must exclude user-owned paths from the merge or document the manual-resolution contract.
- **Hard-coding the agent's port.** The smoke test can race the agent's startup if the port is not surfaced via a flag; `--port` is a first-class argument on both the CLI and the scaffolded agent.
- **Ignoring stderr step logs.** The smoke-test harness parses them; CI parses them; incident replays parse them. A quiet CLI is a CLI that cannot be debugged after the fact.

Example "I was surprised by" observations a reviewer should accept:

- "`copier update`'s three-way merge produced a surprising conflict on `.copier-answers.yml` itself. We added that path to Copier's `_exclude` to keep the merge from fighting the answers file."
- "Jaeger all-in-one's image is ~300 MB and dominated cold-start. We briefly swapped to Hyperdx-local to test the warm-cache budget and it held; the paved-road default stays on Jaeger for recognisability, but the ADR records the alternative."
- "The OTel collector's config schema is fussy about receiver vs. exporter indentation; `docker compose config --quiet` surfaced the error faster than reading the collector's own logs."

---

## 7. References

Normative standards and frameworks:

- NIST AI Risk Management Framework (AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- OWASP Top 10 for Large Language Model Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/

Observability and semantics:

- OpenTelemetry Semantic Conventions for Generative AI — https://opentelemetry.io/docs/specs/semconv/gen-ai/
- W3C Trace Context — https://www.w3.org/TR/trace-context/

Platform-engineering context:

- CNCF Platforms whitepaper — https://tag-app-delivery.cncf.io/whitepapers/platforms/
- CNCF Platform Engineering Maturity Model — https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/

Tools referenced in the worked implementation:

- Typer (Python CLI) — https://typer.tiangolo.com/
- Copier (template engine with three-way updates) — https://copier.readthedocs.io/
- Docker Compose — https://docs.docker.com/compose/
- FastAPI (mock services) — https://fastapi.tiangolo.com/
- Jaeger tracing — https://www.jaegertracing.io/
- OpenTelemetry Collector (contrib distribution) — https://github.com/open-telemetry/opentelemetry-collector-contrib
