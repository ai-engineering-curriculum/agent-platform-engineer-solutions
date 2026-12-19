# Exercise 01 — A2A Spec Conformance Walkthrough (Solution)

> Module: `mod-409-agent-to-agent-routing-and-service-mesh`
> Type: design exercise (worked example + decision rationale + rubric)

---

## 1. Solution overview

The A2A (Agent-to-Agent) Protocol is an open specification for one agent to invoke another across process, vendor, and framework boundaries. It defines how an agent is discovered (an `AgentCard` at a well-known URL), how a caller sends work (a `Task` carrying `Message` parts, over JSON-RPC 2.0 by default), how long-running work streams back (Server-Sent Events plus optional push webhooks), how terminal and non-terminal states are named (the `TaskState` enum), and how authentication is declared and negotiated (OpenAPI-style `securitySchemes`).

On an agent platform, A2A is not a single library you adopt — it is a wire contract many internal and external services may speak. The job of a **conformance walkthrough** is to decide, for one implementation, whether it would plug into a federation of A2A clients and servers without surprise. "Does it work against our client" is not conformance; the client may share the implementation's bugs. Conformance is measured against the specification and against a conformance suite that mirrors the specification's required behavior.

The deliverable for this exercise is a **structured walkthrough** a reviewer can run on an A2A-claiming service. It produces:

1. A **capability declaration** — which optional parts of the spec the implementation claims (streaming, push notifications, state-transition history, authenticated extended card, additional transports).
2. A **per-surface checklist** — discovery, method set, message / task / artifact shape, error mapping, streaming semantics, authentication, lifecycle, extensibility.
3. A **conformance log** — per check, what was observed and what the spec required, with citations back to the spec section.
4. A **disposition** — conforming, conforming-with-caveats, non-conforming, or out-of-scope — with a one-sentence reason per check.
5. A **grading rubric** reviewers apply to future A2A implementations submitted for platform onboarding.

The point of the walkthrough is not to catch typos. It is to catch the shape-level drift that makes agents interoperable in staging and incompatible in production: a `role` field that quietly accepts values the enum does not allow, a `TaskState` the spec does not define, an SSE stream that ends with a non-terminal status, or an `AgentCard` whose declared capabilities the server does not actually implement.

---

## 2. Implementation — walking an example implementation against the spec

The implementation below is a worked example a reviewer could use as a reference. The service is a hypothetical `docs-qa` agent wrapped as an A2A server; the exact names are illustrative, but the inspection shape transfers to any A2A implementation.

### 2.1 Surfaces the walkthrough must cover

The A2A specification groups observable behavior into a small number of surfaces. A conformance walkthrough visits each surface in order; findings on earlier surfaces often invalidate later ones (e.g., a wrong `AgentCard` makes most method-level checks moot).

| # | Surface | What it answers |
|---|---|---|
| S1 | Discovery and `AgentCard` | How does a client find the agent? What does the agent say it can do? |
| S2 | Transport and method set | Which RPC methods does the agent serve? Which transport(s)? |
| S3 | Message and Part shape | Are `Message`, `Part`, `Role`, and `kind` fields spelled and valued per spec? |
| S4 | Task object and lifecycle | Are `Task`, `TaskStatus`, and the `TaskState` enum used faithfully? |
| S5 | Streaming (`message/stream`, `tasks/resubscribe`) | Are status updates and artifact updates well-formed and terminated per spec? |
| S6 | Push notification config | If declared, does the push webhook contract match the spec? |
| S7 | Error mapping | Are JSON-RPC error codes drawn from JSON-RPC 2.0 and the A2A error range? |
| S8 | Security schemes and authenticated extended card | Do the declared schemes correspond to the actual handshake? |
| S9 | Extensibility and metadata | Are unknown fields tolerated? Are extensions declared, not injected? |

Each surface has required checks (the spec says MUST) and recommended checks (the spec says SHOULD or MAY). The walkthrough records both and treats them differently in disposition (see §2.5).

### 2.2 Per-surface checklist (worked example of the `docs-qa` agent)

Checks are grouped by surface. The "Observed" column is what the reviewer saw against the implementation; the "Spec" column is the required behavior; the "Disposition" column is the per-check verdict.

**S1 — Discovery and `AgentCard`**

| Check | Spec | Observed on `docs-qa` | Disposition |
|---|---|---|---|
| Well-known URL serves the card | `GET` at the well-known AgentCard path returns a JSON AgentCard | `GET /.well-known/agent-card.json` returns a well-formed object | PASS |
| Required fields present | AgentCard includes `name`, `description`, `version`, `url`, `protocolVersion`, `capabilities`, `defaultInputModes`, `defaultOutputModes`, `skills` | All required fields present; `protocolVersion` names the spec version served | PASS |
| `skills` well-formed | Each skill has `id`, `name`, `description`, `tags`; `examples` optional | Present with non-empty `id`s unique within the card | PASS |
| `capabilities` match reality | Flags are claims the server MUST honor (`streaming`, `pushNotifications`, `stateTransitionHistory`) | Card claims `streaming: true` and `pushNotifications: true`; both methods exist | PASS |
| `securitySchemes` declared | If auth is required, schemes are declared in OpenAPI-compatible form and `security` names the applied scheme | Declares one `oauth2` scheme and lists it under `security`; scheme names are referenced consistently | PASS |
| URL stability | `AgentCard.url` is reachable and matches the transport the client will use | Matches the JSON-RPC endpoint for the primary transport | PASS |
| No undeclared capability | Server does not silently serve a method the card does not claim | Server streams on `message/stream` only when `capabilities.streaming` is `true` | PASS |

**S2 — Transport and method set**

| Check | Spec | Observed | Disposition |
|---|---|---|---|
| JSON-RPC 2.0 envelope | Each request/response follows JSON-RPC 2.0 (`jsonrpc: "2.0"`, `id`, `method`, `params` / `result` / `error`) | Envelope present and correct on every observed call | PASS |
| Core methods served | `message/send`, `tasks/get`, `tasks/cancel`; `message/stream` and `tasks/resubscribe` if streaming; `tasks/pushNotificationConfig/{set,get,list,delete}` if push | Core methods present; stream + push methods present per claimed capabilities | PASS |
| Method name spelling | Method names use the spec's exact strings (slash-delimited) | Matches | PASS |
| Idempotency keys | If the server deduplicates retries, the mechanism is documented in metadata; A2A does not mandate a specific header | Server deduplicates by `(contextId, Idempotency-Key)` when provided; documented in AgentCard `metadata` | PASS-WITH-CAVEAT (extension disclosed; see S9) |
| Alternate transports | Only methods declared in `additionalInterfaces` are served; gRPC/REST variants, if advertised, are optional per the spec | Only JSON-RPC over HTTPS advertised and served | PASS |

**S3 — Message and Part shape**

| Check | Spec | Observed | Disposition |
|---|---|---|---|
| `Message.role` enum | `"user"` or `"agent"` | Server emits `"agent"`; client sends `"user"` | PASS |
| `Part.kind` enum | `"text"`, `"file"`, `"data"` | Present with the expected variant fields (`text`, `file`, `data`) | PASS |
| `kind` discriminators present | `Message.kind = "message"`; `Task.kind = "task"`; update events have their own `kind` values | Present | PASS |
| `messageId` uniqueness | `messageId` is a client-generated UUID; server preserves it | Preserved across history reads | PASS |
| `contextId` propagation | A new `message/send` without `contextId` yields a new context; subsequent sends reuse the server-returned `contextId` | Behaves as spec | PASS |
| Required fields on reply | A non-streaming `message/send` response is either a `Message` or a `Task` | Returns `Task` for multi-turn flows, `Message` for one-shot answers | PASS |

**S4 — Task object and lifecycle**

| Check | Spec | Observed | Disposition |
|---|---|---|---|
| `Task` fields | `id`, `contextId`, `status`, `history?`, `artifacts?`, `metadata?`, `kind: "task"` | All present | PASS |
| `TaskStatus` fields | `state`, `message?`, `timestamp` | Present; `timestamp` RFC3339 | PASS |
| `TaskState` enum values only | `submitted`, `working`, `input-required`, `completed`, `canceled`, `failed`, `rejected`, `auth-required`, `unknown` | Observed `submitted`, `working`, `input-required`, `completed`, `failed`; no out-of-enum values | PASS |
| Terminal states are terminal | `completed`, `canceled`, `failed`, `rejected` are terminal; no further transitions | Honored | PASS |
| `tasks/cancel` only on non-terminal | Cancel on a terminal task returns an error | Returns `TaskNotCancelableError` (per spec error range) | PASS |
| History inclusion controllable | Clients may request history length; server honors or caps | Server caps at 50; cap disclosed in `metadata` | PASS |
| `artifacts` only on tasks that produce them | Artifact objects have `artifactId`, `parts`, optional `name`/`description` | Present and well-formed | PASS |

**S5 — Streaming**

| Check | Spec | Observed | Disposition |
|---|---|---|---|
| SSE media type | `text/event-stream` on streaming responses | Correct | PASS |
| Event types | `TaskStatusUpdateEvent` and `TaskArtifactUpdateEvent` (plus `Message` / `Task` initial frames per spec) | Both observed | PASS |
| `final: true` on terminal update | Terminal status update sets `final: true`; stream then closes | Honored | PASS |
| `tasks/resubscribe` resumes stream | Works only if `stateTransitionHistory` and streaming are claimed | Works as expected; replays from last known state | PASS |
| Reconnection semantics | Spec leaves reconnection to transport; server should surface last-known state on resubscribe | Replays current `status`; does not replay intermediate artifact chunks (acceptable per spec) | PASS |

**S6 — Push notification config**

| Check | Spec | Observed | Disposition |
|---|---|---|---|
| Webhook URL stored per task | `pushNotificationConfig/set` associates a URL with a task | Honored | PASS |
| Authentication declared | Webhook config may declare `authentication` (OAuth2 / bearer / apiKey) | Declares bearer with JWT verification parameters | PASS |
| Server verifies webhook ownership | Spec recommends a verification step before posting | Performs an outbound `GET` with a challenge token; records webhook as verified | PASS |
| Delivery retries bounded | Spec leaves retry policy to implementer; must be bounded | Exponential backoff with hard cap at 5 attempts; failure flipped to `failed` on the task | PASS |

**S7 — Error mapping**

| Check | Spec | Observed | Disposition |
|---|---|---|---|
| Transport errors use JSON-RPC 2.0 codes | `-32700..-32603` for protocol-level errors | Correct | PASS |
| A2A-specific errors in reserved range | `TaskNotFoundError`, `TaskNotCancelableError`, `PushNotificationNotSupportedError`, `UnsupportedOperationError`, `ContentTypeNotSupportedError`, `InvalidAgentResponseError`, `AuthenticatedExtendedCardNotConfiguredError` | All observed codes match the A2A reserved range and names | PASS |
| `data` field is structured | Error `data`, when present, is an object the spec can describe | Strings-only in some responses; spec permits but recommends structured | PASS-WITH-CAVEAT |

**S8 — Security schemes and authenticated extended card**

| Check | Spec | Observed | Disposition |
|---|---|---|---|
| Declared schemes match handshake | A card declaring OAuth2 must accept OAuth2 bearer tokens | Confirmed | PASS |
| `authenticatedExtendedCard` served | If offered, the extended card is served only to authenticated callers and includes extra skills/metadata | Served; strict identity check before extending | PASS |
| No implicit elevation | Authentication ≠ authorization; downstream permission is the policy plane's job (see [[mod-405-tool-and-permission-policy-plane]]) | Card does not imply policy grants | PASS |

**S9 — Extensibility and metadata**

| Check | Spec | Observed | Disposition |
|---|---|---|---|
| Unknown fields tolerated | Implementations ignore unknown fields rather than reject | Tolerated | PASS |
| Extensions declared on card | Any extension is listed under `capabilities.extensions` with a stable URI | Idempotency extension is declared with a stable URI | PASS |
| No field repurposing | A spec field is not reused to carry extension data | None observed | PASS |

### 2.3 Conformance log — how a reviewer records evidence

Each check in §2.2 is one row in a log. The log is the evidence for the disposition; a disposition without log evidence does not count.

```yaml
# conformance-log.yaml  (one per check; appended, not rewritten)
check: S4.03
surface: task-and-lifecycle
question: "TaskState enum values only"
spec_section: "AgentCard, Task, and lifecycle — TaskState enum"      # cite exact spec section
required_level: MUST
observed:
  method: "tasks/get"
  payload_excerpt: |
    { "status": { "state": "working", "timestamp": "2026-12-18T15:04:11Z" } }
  additional_runs: 8
disposition: PASS
reviewer: alice@example.internal
captured_at: 2026-12-18T15:12:47Z
notes: |
  Exercised full happy path and cancel path. No out-of-enum values observed.
  See S4.04 for terminal transitions check.
```

The log is append-only. A re-review for a new version of the implementation appends new rows; it does not rewrite the old ones. This preserves regression history and is the data a platform owner uses to decide whether an upgrade changed conformance.

### 2.4 Capability declaration — what the implementation is on the hook for

The AgentCard is both a marketing surface and a contract. A reviewer records the claimed capabilities verbatim and matches them to observed behavior.

```yaml
# capability-declaration.yaml
implementation: docs-qa-v2.3.1
protocol_version: "<redacted — matches card>"
transports:
  advertised: [jsonrpc-2.0-over-https]
  observed:   [jsonrpc-2.0-over-https]
capabilities:
  streaming:
    claimed: true
    observed_methods: [message/stream, tasks/resubscribe]
    sse_media_type_ok: true
    final_terminal_flag_ok: true
  push_notifications:
    claimed: true
    verification_performed: true
    retry_bounded: true
  state_transition_history:
    claimed: true
    resubscribe_replays_from_last_state: true
  authenticated_extended_card:
    claimed: false
extensions:
  - uri: "urn:example:extension:idempotency-key"
    declared_in_card: true
    affects_wire_shape: false
security_schemes:
  - name: oauth2-google
    type: oauth2
    scopes_requested: [read, invoke]
    handshake_ok: true
```

A conforming implementation's capability declaration is a projection of its AgentCard with "observed" columns filled in. If any observed column disagrees with its claim, the disposition on the relevant surface is at best **PASS-WITH-CAVEAT**.

### 2.5 Dispositions

Every check gets exactly one disposition:

- **PASS** — observed equals specification for the required level.
- **PASS-WITH-CAVEAT** — observed matches specification, but a related recommendation is not met (e.g., structured error `data` recommended but strings used). The caveat is named, not hand-waved.
- **FAIL** — observed violates a spec MUST. A single FAIL on a required check blocks a "conforming" disposition for the implementation.
- **OUT-OF-SCOPE** — the check targets an optional capability the AgentCard does not claim (e.g., push notifications when the card claims `pushNotifications: false`). Not a pass and not a fail.

The implementation-level disposition is derived from the checks:

| Surface failures | Implementation disposition |
|---|---|
| No FAIL, no PASS-WITH-CAVEAT on MUST checks | Conforming |
| No FAIL on MUST, caveats only on SHOULD/MAY | Conforming with caveats (caveats listed) |
| Any FAIL on MUST | Non-conforming (specific checks named) |
| Only OUT-OF-SCOPE for the capability under question | Not applicable at that capability |

An implementation with any PASS-WITH-CAVEAT on a MUST is treated as non-conforming: a MUST either is or is not met. Caveats belong to SHOULD/MAY.

### 2.6 What "review" means versus what "testing" means

The walkthrough is a **review** — reasoning over observed behavior against the spec. It does not replace a **conformance test suite**. A reviewer running this walkthrough should assume a suite will run as well (and that any suite results will be attached to the log). The two are complementary: the suite exercises many inputs quickly; the walkthrough reasons about what the inputs mean. A suite can pass against a server that silently supports only one input mode because the suite only sent that mode; the walkthrough catches the mismatch between declared and supported modes.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Walkthrough unit | Surface-based checklist with per-check disposition | Freeform review doc | Freeform prose lets the reviewer paper over gaps; a checklist forces a yes/no per spec clause. |
| Capability source of truth | `AgentCard` claims vs. observed behavior | Code inspection | Other callers only see the wire; conformance is a wire property. Code review is useful but secondary. |
| Disposition shape | PASS / PASS-WITH-CAVEAT / FAIL / OUT-OF-SCOPE | PASS / FAIL only | A SHOULD miss is not a MUST miss. Collapsing the two over-rejects or under-rejects. |
| Required vs. recommended | MUST failure forces non-conforming; SHOULD miss is a caveat | Treat all spec clauses equally | Mirrors how the specification itself is written (MUST vs. SHOULD vs. MAY). |
| Append-only conformance log | Each re-review adds rows | Latest-version-only log | Regressions are only visible if history is kept. The log doubles as audit evidence. |
| Review vs. test suite | Walkthrough + separate suite | Walkthrough alone, or suite alone | A suite cannot infer intent; a review cannot exercise thousands of inputs quickly. Both. |
| Security coverage | Declared schemes checked against handshake only | Full authn/authz audit | A2A declares schemes; authorization is the policy plane's job ([[mod-405-tool-and-permission-policy-plane]]) and identity propagation is exercise 02. |
| Error mapping | JSON-RPC 2.0 + A2A reserved range | Implementation-specific error taxonomy | A cross-vendor federation can only consume codes from the shared surface. |
| Streaming disposition | SSE + `final: true` + bounded resubscribe | Treat streaming as "nice to have" | A claimed streaming capability that strands clients on reconnect is worse than no streaming claim. |

---

## 4. Validation steps

A walkthrough passes review when:

1. **Every surface in §2.1 has at least one check recorded**, with evidence lines in the conformance log (§2.3).
2. **Every claimed capability has an observed counterpart.** `capabilities.streaming: true` with no streaming trace captured is an automatic FAIL.
3. **Every disposition cites a spec clause.** No disposition reads "looks fine" without a spec reference and a required-level tag (MUST / SHOULD / MAY).
4. **All observed `TaskState` values are in the spec enum.** Any non-enum value is a FAIL, independent of how innocuous it seems.
5. **Error codes come from JSON-RPC 2.0 or the A2A reserved range.** Implementation-local codes are documented as extensions (§S9) or treated as a FAIL.
6. **The capability declaration file (§2.4) matches both the AgentCard and the observed runs.** Mismatches are PASS-WITH-CAVEAT at best; on MUST checks they are FAIL.
7. **Security schemes declared on the card are the ones exercised in observed handshakes.** Any undeclared scheme accepted by the server is a FAIL regardless of whether it "worked."
8. **The reviewer attaches the raw request/response excerpts** (redacted) for every PASS-WITH-CAVEAT and FAIL. Prose alone is not evidence.
9. **The disposition table in §2.5 is filled in with implementation-level verdict** and, if non-conforming, names the specific MUST checks that failed.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Surface coverage | Reviews one or two surfaces | Covers most surfaces; gaps in streaming or push | All nine surfaces in §2.1 exercised |
| Capability-claim audit | Claims not checked | Claims listed but not matched to runs | Each claim matched to observed wire evidence |
| Spec citations | None | Section titles only | Section titles plus clause-level references per check |
| Required-level tagging | Absent | Sometimes present | Every check tagged MUST / SHOULD / MAY |
| Conformance log evidence | Dispositions without excerpts | Some excerpts, inconsistent | Excerpt + timestamp + reviewer per non-trivial check |
| Disposition granularity | PASS/FAIL only | Adds caveats inconsistently | PASS / PASS-WITH-CAVEAT / FAIL / OUT-OF-SCOPE used as in §2.5 |
| Lifecycle fidelity | `TaskState` not checked | Checked, non-enum values tolerated | Strict enum enforcement with terminal-state proofs |
| Error mapping | Not reviewed | JSON-RPC checked, A2A codes skipped | JSON-RPC and A2A reserved range both verified |
| Streaming semantics | SSE not exercised | SSE exercised, terminal-flag unchecked | SSE + `final: true` + resubscribe-replay verified |
| Push notifications | Skipped despite claim | Delivered but not verified | Webhook verification + bounded retry + status propagation |
| Security declaration | Not checked | Declared schemes listed | Declared schemes matched to observed handshakes; no undeclared scheme accepted |
| Extensibility | Not reviewed | Unknown-field tolerance checked | Extensions declared on card and do not repurpose spec fields |

Pass = 16/24 with no zero on surface coverage, capability-claim audit, or disposition granularity.

---

## 6. Common mistakes

- **Reviewing against your own client instead of the spec.** If the server and client ship together, they will agree on their shared bugs. Conformance is a wire property, not an end-to-end property.
- **Trusting the AgentCard without observing behavior.** The card is a claim. A card advertising `pushNotifications: true` with no webhook handshake observed is not conforming; it is unmeasured.
- **Treating `TaskState` as advisory.** The enum is closed. "Our server returns `queued` instead of `submitted`" is a FAIL, not a stylistic preference — any A2A client will not know what `queued` means.
- **Collapsing MUST and SHOULD.** A SHOULD miss is a caveat; a MUST miss is a FAIL. Over-aggressive enforcement of SHOULDs fragments the ecosystem; under-enforcement of MUSTs breaks interoperability.
- **Not exercising terminal streams.** A stream that never emits `final: true` leaks clients. A stream that emits `final: true` on a non-terminal `TaskState` confuses them. Both must be checked.
- **Reviewing push-notification config without a verification handshake.** A webhook that accepts posts from anyone is not just a conformance miss — it is a security hole; see [[exercise-02-identity-and-permission-propagation]].
- **Checking authentication but not authorization boundaries.** A2A declares schemes; it does not dictate policy. Confusing the two drifts conformance work into policy-plane work (mod-405) and loses focus.
- **Silently supporting undeclared transports.** A server that answers gRPC without advertising it in `additionalInterfaces` creates a federation hazard: clients routed via the official transport will see different behavior from those routed via the undeclared one.
- **One-shot reviews.** A single walkthrough gives one point in time. Without the append-only log in §2.3, a version upgrade can regress conformance invisibly.
- **Prose-only findings.** A finding without a payload excerpt cannot be re-verified. The log has the excerpt; the review summary has the pointer.

---

## 7. References

Specification (normative for the surfaces and checks in §2.1–§2.2):

- A2A Protocol — specification and documentation, A2A Project (Linux Foundation) — https://a2a-protocol.org/
- A2A Protocol — reference materials and JSON Schema, A2A Project on GitHub — https://github.com/a2aproject/A2A

Transport and wire primitives the A2A spec builds on:

- JSON-RPC 2.0 Specification — https://www.jsonrpc.org/specification
- HTML Living Standard — Server-Sent Events — https://html.spec.whatwg.org/multipage/server-sent-events.html
- RFC 2119 / RFC 8174 — MUST / SHOULD / MAY keyword semantics used throughout this walkthrough — https://www.rfc-editor.org/rfc/rfc2119 and https://www.rfc-editor.org/rfc/rfc8174

Risk and governance catalogs used for cross-reference in later exercises of this module:

- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS (Adversarial Threat Landscape for AI Systems) — https://atlas.mitre.org/
