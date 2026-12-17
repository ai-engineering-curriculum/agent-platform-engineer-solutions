# Exercise 01 — Platform vs. Product Boundary Mapping — Solution

## 1. Solution overview

The exercise asks the learner to draw a line between **platform** concerns (shared,
multi-tenant, product-agnostic capabilities the Agent Platform team owns) and
**product** concerns (business logic, prompts, domain data, UX that each agent-owning
team owns). A good answer does three things:

1. Names a small set of **capability domains** (runtime, tool gateway, sandbox,
   policy, evaluation, observability, safety, SDK, gateway, mesh) and classifies
   each as platform-owned, product-owned, or shared.
2. For every shared domain, defines the **contract** (API, SLO, deprecation policy)
   that keeps the boundary stable.
3. Names at least one **failure mode** for drawing the line in the wrong place
   (e.g., platform team re-implementing a business rule, product team rebuilding
   a runtime shim because the platform one doesn't fit).

The structure below mirrors the stream-aligned / platform-team split described in
Skelton & Pais, *Team Topologies* (IT Revolution, 2019): the platform exists to
reduce cognitive load for stream-aligned product teams through self-service
interfaces.

## 2. Worked answer

### 2.1 Capability map

| # | Capability | Owner | Interface the other side consumes | Rationale |
|---|------------|-------|-----------------------------------|-----------|
| 1 | Agent runtime / durable execution | Platform | SDK + HTTP API: `runs.create`, `runs.resume`, idempotency keys, state checkpoint | Multi-tenant reliability is a platform problem — the platform owns retries, checkpoints, and resumability so product teams don't each re-invent them. |
| 2 | MCP tool registry & gateway | Platform | Registry CRUD + policy-gated invocation endpoint | A single source of truth for discoverable tools and uniform OAuth 2.1 / audit wiring. |
| 3 | Sandboxed code execution | Platform | `exec` API returning stdout/stderr + artifact URL; quota per tenant | Container-escape and resource-isolation concerns are specialist infra work, not product work. |
| 4 | Tool permission policy | Platform defines mechanism; **product** supplies policy data | Policy-as-code (OPA/Cedar) bundles, per-agent role bindings | Platform ships the engine and the data model; each product team declares *which* tools their agent may call. |
| 5 | Model gateway & routing | Platform | OpenAI-compatible endpoint with tenant header; routing config as code | Centralized key management, quota, failover, cost attribution. |
| 6 | Evaluation harness | Platform ships the harness; **product** owns datasets and rubrics | `evals run <suite>`; CI gate | Statistical / replay plumbing is shared; what "good" looks like is domain-specific. |
| 7 | Observability (OTel) | Platform | OTel SDK defaults, shared collectors, agent-specific semantic conventions | Traces/metrics/logs must be comparable across agents to be useful at fleet scale. |
| 8 | A2A routing / service mesh | Platform | Mesh policy + identity (SPIFFE/SPIRE) | Cross-agent identity and traffic policy is infra, not product. |
| 9 | Safety plane / guardrails | Platform offers; **product** composes | Pre/post hooks, policy packs, override workflow | Platform provides reusable classifiers and the enforcement point; product chooses which packs apply. |
| 10 | Paved-road SDK / templates | Platform | Versioned SDKs, `create agent` templates | Thinnest viable platform: the SDK is the paved road. |
| 11 | Prompts, system messages, tool definitions for a specific agent | **Product** | — | Business logic; does not generalize. |
| 12 | Domain datasets / retrieval corpora | **Product** | — | Owned by the team that owns the data. |
| 13 | Customer-facing UX | **Product** | — | — |

### 2.2 Contracts for every shared boundary

For each "Platform" row above, the team must publish:

- **Interface version** (semver, with N and N-1 supported simultaneously).
- **SLO**: availability, latency p50/p95/p99, error budget, incident severity ladder.
- **Deprecation policy**: minimum notice window, migration SDK or codemod, telemetry
  for usage of deprecated endpoints.
- **Escalation path**: who to page and in what channel.

Without these four, "we own it" is marketing, not a contract.

### 2.3 Named failure modes (and the correction)

- **Platform owns a business rule.** E.g., the platform hard-codes "refund > $50
  needs manager approval." → push rule into product-owned policy data; platform
  ships the enforcement primitive only.
- **Product re-invents a platform concern.** E.g., a product team writes their own
  retry/checkpoint loop because the runtime API feels awkward. → platform treats
  that as a defect report, not a scope breach; invest in the paved road.
- **Shared gray zone with no owner.** E.g., eval rubrics. → explicitly split:
  platform owns the harness, product owns the rubric; write it down.

## 3. Implementation

Turning the map in §2 into something a team can actually run against:

1. **Land the artifact.** Commit the capability map as
   `docs/platform/boundary-map.md` in the agent-platform repo; link from the
   team README. Treat it as versioned: every change ships via PR with at
   least one reviewer from a peer stream-aligned team.
2. **Wire interfaces to code.** For every "Platform" row, link the row to the
   service, SDK package, or OpenAPI spec that implements it. Rows without a
   link are backlog items, not contracts.
3. **Attach SLOs.** Each Platform row gets an SLO definition in the SLO
   repository (availability + latency targets + error budget). Rows without
   an SLO cannot claim "owned."
4. **Publish a deprecation policy.** A single `DEPRECATIONS.md` captures the
   window (N and N-1 supported), migration-SDK requirements, and the usage
   telemetry (OTel counter name) that measures callers still on the old
   version.
5. **Review cadence.** Walk the map in a 30-minute peer-tracks forum each
   quarter; any row where ownership drifted since last quarter is a
   retrospective item.

## 4. Validation steps

A learner's submission is validated by walking the map top-to-bottom and asking:

1. Is every row classified as Platform, Product, or explicitly Shared-with-split?
2. For every Platform row, is there an interface the product team can consume
   without filing a ticket (self-service)?
3. For every Shared row, is the split one-sentence crisp (who owns mechanism, who
   owns policy / data)?
4. Does the map name at least one concrete capability per column (not just
   abstractions)?
5. Would a product engineer reading this know which Slack channel to ping on
   Monday morning?

## 5. Rubric / review checklist

| Criterion | 0 — missing | 1 — partial | 2 — strong |
|---|---|---|---|
| Capability coverage | Names <5 capabilities | Names 5–8 | Names 9+ across runtime, tools, policy, eval, obs, safety, SDK |
| Ownership clarity | Rows ambiguous | Most rows classified | Every row classified; Shared rows split along mechanism / policy |
| Interface definition | Prose only | Named endpoints or SDK calls | Named endpoints **plus** version + SLO + deprecation stance |
| Failure modes | None | 1 generic failure mode | ≥2 concrete, named failure modes with corrections |
| Team Topologies alignment | Not referenced | Referenced in prose | Platform classified as *platform team* serving *stream-aligned* product teams; cognitive-load framing explicit |

Pass = ≥7/10 **and** no "Capability coverage" or "Ownership clarity" at 0.

## 6. Common mistakes

- **Treating the SDK as a product.** The paved-road SDK is the primary UX of a
  platform; owning it loosely leads to drift.
- **Owning the policy, not the mechanism.** The platform team should not decide
  which tools a given agent can call — only enforce the decision the product team
  made. Confusing the two creates a review bottleneck.
- **Claiming a capability without an SLO.** "Platform owns runtime" means nothing
  until a page goes to a pager when runtime is down.
- **One-way boundary.** The platform contract runs both ways: product teams also
  owe the platform traffic forecasts, label hygiene, and bug reports.
- **Treating evals as platform-owned content.** The platform owns the runner, not
  what "good" means for each agent.

## 7. References

- Skelton, M. & Pais, M. *Team Topologies: Organizing Business and Technology
  Teams for Fast Flow*. IT Revolution, 2019 — platform-team pattern,
  stream-aligned teams, thinnest viable platform.
- CNCF TAG App Delivery, *Platform Engineering Maturity Model* —
  <https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/>
  (used in Exercise 03; relevant here for the Interfaces aspect).
- NIST AI Risk Management Framework (AI RMF 1.0) —
  <https://www.nist.gov/itl/ai-risk-management-framework> — context for why
  shared risk controls (safety, eval, observability) are platform concerns.
