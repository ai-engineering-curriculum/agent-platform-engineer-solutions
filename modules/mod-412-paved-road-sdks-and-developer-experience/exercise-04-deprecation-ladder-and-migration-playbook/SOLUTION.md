# Exercise 04 — Deprecation Ladder and Migration Playbook (Solution)

> Module: `mod-412-paved-road-sdks-and-developer-experience`
> Type: design exercise (signed ladder policy + worked migration playbook + tabletop transcript + exception register entries + rubric)

---

## 1. Solution overview

A deprecation that lands by surprise costs the paved road more trust than the deprecation itself saves. The deliverable in this exercise is the discipline that stops surprise: a signed five-rung ladder policy, a worked migration playbook for a realistic SDK rev (`platform.session.id` → `platform.session.uuid`), a tabletop transcript against three tenants with different postures, and the exception-register entries that survive the tabletop.

Three design pressures shape the output:

- **Dwell is tier-sensitive, and it is a commitment.** A T1 tenant deserves longer notice than a T3 internal tool. Dwell cut short once costs more trust than the cleanup saves; dwell set generously but bounded keeps the SDK honest ([[mod-412]] chapter 07).
- **Rung 5 depends on the manifest stream showing zero active references, not on a calendar.** This is the single most load-bearing policy decision in the ladder. A deletion based on "I think everyone has moved" is a deletion that will break someone. The ladder depends on [[exercise-01-paved-road-sdk-template-authoring]]'s `AgentRevision` manifest and [[exercise-03-adoption-metric-dashboard]]'s stream to say "zero" with evidence.
- **The exception register is the valve, not the loophole.** An ER is an accepted, dated, owner-tagged departure from the paved road. An ER without a date is a silent fork; an ER never re-reviewed is adoption-dashboard pollution. The register is the mechanism that keeps a ladder commitment honest when a tenant genuinely cannot meet it.

This exercise consumes the manifest stream from [[exercise-03-adoption-metric-dashboard]] and produces the governance artefacts [[mod-413]] reads into its quarterly review.

---

## 2. Worked implementation

### 2.1 Deliverable layout

```
deprecation-and-migration/
├── deprecation-ladder.md                       # signed policy (ladder-policy/v1)
├── migrations/
│   └── platform-session-id-to-uuid.md          # the worked migration playbook
├── tabletop-2026-11-06.md                      # transcript, dialog form
├── exception-register/
│   ├── ER-2026-0051.yaml                       # globex-health blanket extension
│   ├── ER-2026-0052.yaml                       # initech forked-SDK agent
│   └── ER-2026-0053.yaml                       # schema-column dependency
├── communications/
│   └── 2026-11-06-sunset-notice-email.md       # stretch: the external comms
└── README.md                                   # dwell rationale + surprises + open question
```

### 2.2 `deprecation-ladder.md` — the policy

Signed, versioned, tier-sensitive dwell.

```markdown
# Paved-Road Deprecation Ladder — ladder-policy/v1

> Policy owner: @paved-road-plane · Signed by: @platform-lead on 2026-11-06
> Ratified by: @mod-413-chair · Supersedes: — (first version)
> Next review: Q1 2027 (mod-413 cadence)

## Preamble

This policy exists so that removing an adapter, an SDK major, a template, or a
platform-wide attribute is a predictable, auditable event rather than an
argument. The ladder tells tenants: *nothing goes away without this sequence,
and everything on this sequence eventually completes it.* The ladder, the
migration playbook (per change), and the exception register (per tenant that
cannot meet the ladder) are the three artefacts that together make a
deprecation safe to execute.

## The five rungs

Each rung has a declared platform action, a tenant-visible signal, a minimum
dwell per tier (T1/T2/T3), and an exit criterion that must hold before the
ladder advances for a given change.

### Rung 1 — Announced

- **Platform action.** Deprecation announced in release notes, FAQ, office
  hours. Migration playbook published in the same commit; the playbook names
  the exact timeline (every rung's date) and the rollback path. No deprecation
  is announced without a shipped replacement.
- **Tenant signal.** A one-line note appears in `platform doctor`
  ([[exercise-02-scaffolding-cli-and-local-dev-loop]]). No CI change; no
  behaviour change.
- **Minimum dwell.** T3: 2 weeks. T2: 4 weeks. T1: 8 weeks.
- **Exit criterion.** Dwell has elapsed AND the migration playbook has been
  published AND the office-hours session covering the change has run at least
  twice.

### Rung 2 — Warn

- **Platform action.** `platform doctor` prints a warning when the deprecated
  shape is referenced. The paved-road CI prints an advisory note on the PR
  (`ci_advisory_note` field in the CI event stream) but does not fail the
  build. Office hours track adoption of the replacement.
- **Tenant signal.** A visible notice; no CI failure.
- **Minimum dwell.** T3: 2 weeks. T2: 4 weeks. T1: 8 weeks.
- **Exit criterion.** Dwell has elapsed AND adoption of the replacement
  reaches the target declared in the migration playbook (typical: 50% of
  affected manifests migrated).

### Rung 3 — Default-off

- **Platform action.** New scaffolds no longer produce the deprecated shape;
  existing agents continue to build. The template catalogue's affected
  template versions are marked `status: deprecated` for the old shape.
- **Tenant signal.** `platform new` cannot select the old shape; existing
  agents unaffected except for the warning from rung 2.
- **Minimum dwell.** T3: 2 weeks. T2: 4 weeks. T1: 8 weeks.
- **Exit criterion.** Dwell has elapsed AND the manifest stream shows the
  deprecated shape referenced in fewer than 10% of affected manifests.

### Rung 4 — Removed-from-scaffolder

- **Platform action.** The template is removed from the catalogue
  (`status: retired`); the SDK symbol is marked deprecated with a
  `DeprecationWarning` at import but remains importable.
- **Tenant signal.** New scaffolds of the old shape fail (template not found);
  existing agents see the deprecation warning at import.
- **Minimum dwell.** T3: 2 weeks. T2: 4 weeks. T1: 8 weeks.
- **Exit criterion.** Dwell has elapsed AND the manifest stream shows **zero
  active references** to the deprecated shape for **two consecutive weekly
  measurement windows**, EXCEPT for agents covered by an approved
  exception-register entry.

### Rung 5 — Deleted

- **Platform action.** The symbol, template, or adapter is deleted from the
  codebase and from the package registry.
- **Tenant signal.** Builds against the deleted shape fail hard; the paved-road
  CI returns a stable `error_code` naming the deleted symbol; any remaining
  usage must be covered by an exception-register entry whose exit criterion
  is dated.
- **Minimum dwell.** — (terminal rung).
- **Exit criterion.** This is the terminal rung. The ladder does not advance
  past rung 5; a subsequent deprecation on the replacement is a new ladder
  cycle.

## Tier-sensitive dwell — rationale

| Tier | Dwell per rung | Rationale (two sentences max) |
|---|---|---|
| T1 | 8 weeks | Business-critical workloads carry regulatory and customer-impact risk on surprise. The platform's commitment is that T1 tenants can plan deprecations into quarterly roadmaps without emergency sprints. |
| T2 | 4 weeks | Standard-SLA workloads have team capacity for a one-sprint migration and a review cycle. Dwell matches typical engineering cadence. |
| T3 | 2 weeks | Internal-tool and experimental workloads have shorter planning horizons and lower blast radius on surprise. Dwell matches tool-maintenance cadence. |

Dwell is a *minimum*. The platform may extend it on a per-change basis if the
migration playbook names a specific reason (safety-plane touch, cross-tenant
data-shape change, external compliance deadline); it may not shorten it.

## Exception path

At any rung, a tenant that cannot meet the dwell files an exception-register
entry (`exception-register/ER-YYYY-NNNN.yaml`) with:

- the rule violated (specific, named — e.g., `deprecated-shape-use`);
- the summary and justification;
- the exit criterion (`paved-road-change` | `tenant-change` | `retirement`);
- the target date (never blank);
- the owner and reviewer.

An approved ER pauses the ladder for *that tenant* on that change; the global
ladder continues to advance for everyone else. Rung 5 can proceed when every
remaining active reference is covered by an approved ER.

## Versioning and change control

- **Policy version.** `ladder-policy/v1`. Any amendment creates `v2` through a
  pull request reviewed by @paved-road-plane and @mod-413-chair.
- **Policy scope.** This policy governs paved-road-owned artefacts: the SDK,
  the adapters, the template catalogue, the CI gates, and the platform-scoped
  attribute vocabulary. Upstream framework releases (Anthropic Agent SDK,
  OpenAI Agents SDK, Google ADK, Microsoft Agent Framework, LangGraph /
  Temporal) follow their own vendor cadences; this policy governs the
  paved-road *adapter* for each, not the framework itself.
- **Policy audit.** Every ladder execution lands a log entry in the mod-413
  governance log: change name, tenants affected at each rung, ERs opened, exit
  date.

## Approval and signature block

| Role | Name | Signature | Date |
|---|---|---|---|
| Platform lead                | @platform-lead             | /signed/ | 2026-11-06 |
| Paved-road plane maintainer  | @paved-road-sdk-maintainers| /signed/ | 2026-11-06 |
| Safety-plane lead            | @safety-plane-lead         | /signed/ | 2026-11-06 |
| mod-413 governance chair     | @mod-413-chair             | /ratified/ | 2026-11-06 |
```

### 2.3 `migrations/platform-session-id-to-uuid.md` — the worked playbook

```markdown
# Migration playbook: platform.session.id → platform.session.uuid

> Policy: `ladder-policy/v1` · Owner: @paved-road-plane
> Announced: 2026-11-06 · Playbook published simultaneously.

## Summary

- **Change.** The platform-scoped span attribute `platform.session.id` is
  renamed to `platform.session.uuid`. SDK v3.0 emits both attributes (shim);
  SDK v4.0 removes the shim and the attribute-contract test
  ([[mod-408]] chapter 05) checks only `platform.session.uuid`.
- **Reason.** Align with [W3C Trace Context](https://www.w3.org/TR/trace-context/)
  nomenclature and [OpenTelemetry Semantic Conventions for
  Gen AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/); `.uuid` reads
  consistently with other `platform.*` identifier attributes and avoids the
  ambiguity of `.id` across tenants and sessions.
- **Impact.** 9 affected agents across 4 tenants (enumerated below from the
  manifest stream as of 2026-11-06).
- **Timeline.** Five rungs; full timeline in §Timeline.
- **Owner.** @paved-road-plane · Office hours: Wednesdays 15:00 UTC.

## Who is affected

Query (DuckDB) against the manifest stream from
[[exercise-03-adoption-metric-dashboard]]:

```sql
SELECT DISTINCT tenant_id, agent_id, sdk_version, tier
  FROM read_json_auto('streams/agent_revision_stream.jsonl')
 WHERE manifest_valid = TRUE
   AND sdk_version < '3.0.0'
   AND generated_at >= (now() - INTERVAL 30 DAY)
 ORDER BY tenant_id, agent_id;
```

Output as of 2026-11-06:

| Tenant | Agent | SDK | Tier |
|---|---|---|---|
| acme-financial  | writer-v1          | 2.4.1 | T1 |
| acme-financial  | summariser-v2      | 2.5.0 | T1 |
| acme-financial  | compliance-helper  | 2.4.1 | T1 |
| globex-health   | patient-triage     | 2.4.1 | T2 |
| globex-health   | records-explainer  | 2.4.1 | T2 |
| globex-health   | billing-assist     | 2.5.0 | T2 |
| globex-health   | intake-router      | 2.4.1 | T2 |
| globex-health   | discharge-summariser | 2.5.0 | T2 |
| globex-health   | referral-helper    | 2.5.0 | T2 |
| globex-health   | care-coord-agent   | 2.4.1 | T2 |
| globex-health   | formulary-check    | 2.5.0 | T2 |
| initech         | internal-ops-copilot | 2.3.4 | T3 |

12 agents, 3 tenants. `initech`'s agent is on a fork of SDK v2.3.4 and does
not appear in the regular manifest stream; it is tracked out-of-band and
listed here for completeness.

## What the change does

Before:

```python
span.set_attribute("platform.session.id", session.session_id)
```

After:

```python
span.set_attribute("platform.session.uuid", session.session_id)
```

The SDK v3.x shim emits both so dashboards keep working during the migration.
SDK v4.0 drops the shim; dashboards that still reference `platform.session.id`
must be updated (search-replace; the attribute content is unchanged).

## What tenants need to do

The primary case is one command:

```bash
platform update            # bumps SDK to the latest compatible minor
make test                  # runs unit + attribute-contract tests
make eval                  # runs fixture replay
```

If `platform doctor` is clean after `platform update`, you are done. If any
dashboard, alert, or ad-hoc query references `platform.session.id`, update it
to `platform.session.uuid`. The `paved-road lint attributes` command finds
such references in the repo; the FAQ has the search patterns for the
dashboard engines commonly used at the platform (Grafana, Metabase).

### If `make test` fails

The attribute-contract test's "both emitted" assertion is loosened under SDK
v3.x; it tightens to "only `.uuid`" under SDK v4.0. If your test fixtures
reference `platform.session.id` directly, update them per the FAQ entry
`FAQ-2026-11-06-session-uuid`.

### If you cannot migrate in the window

See §Exception path.

## Timeline

| Rung | Date | T1 | T2 | T3 | What happens |
|---|---|---|---|---|---|
| 1 Announce | 2026-11-06 | — | — | — | Playbook published; office-hours slot added; `platform doctor` prints a one-line note. |
| 2 Warn     | 2027-01-01 | +8wk | +4wk | +2wk | `platform doctor` warns; CI prints advisory note on PR. |
| 3 Default-off | 2027-02-26 | +8wk | +4wk | +2wk | `platform new` cannot select SDK pre-v3; existing agents continue to build. |
| 4 Removed-from-scaffolder | 2027-04-23 | +8wk | +4wk | +2wk | SDK pre-v3 templates `status: retired`; `.id` shim deprecated with warning at import. |
| 5 Deleted  | 2027-06-18 | — | — | — | SDK v4.0 released; shim deleted; builds against `.id` fail. |

Tier-sensitive dwell means `globex-health` (T2) has its rung-2 → rung-3 transition
at the 4-week mark while `acme-financial` (T1) has its rung-2 → rung-3 at 8 weeks;
the dates above are the *earliest* the global ladder advances.

## Rollback plan

If the migration breaks production for a tenant: pin back to SDK v2.9.x for
48 hours while the paved-road team investigates.

```bash
# in pyproject.toml / requirements.txt
paved_road_sdk = "~=2.9"
# then
platform update --to 2.9.x
make test && make build && deploy
```

File an issue in `platform/paved-road-sdk` tagged `migration/session-uuid`. The
48-hour pin is a bounded safety net, not a permanent escape — if the tenant
cannot migrate inside the dwell window, the escape is an exception-register
entry.

## Exception path

File `exception-register/ER-YYYY-NNNN.yaml` using the chapter-07 shape (see
§2.5 of this solution for three worked examples). The `rule` field is
`deprecated-shape-use`; the `exit_criterion` must be dated; the `reviewer` is
@paved-road-sdk-maintainers. ERs filed before rung-3 can span the full
migration window; ERs filed after rung-4 require a tighter exit date.

## Tenant checklist

- [ ] `platform update` run; SDK ≥ 3.0.0.
- [ ] `make test` and `make eval` pass.
- [ ] Dashboards and alerts that reference `platform.session.id` updated to
      `platform.session.uuid` (search-replace; content unchanged).
- [ ] If any dashboard cannot be updated in the window, file ER.
- [ ] PR opened with this playbook referenced in the description.
```

### 2.4 `tabletop-2026-11-06.md` — the transcript

```markdown
# Tabletop — platform.session.id → platform.session.uuid — 2026-11-06

> Facilitator: @maya-paved-road (platform-team lead)
> Participants: three tenant representatives (role-played at the tabletop)
> Duration: 45 minutes
> Format: dialog transcript, lightly edited for length.

---

## Scene 1 — @acme-financial (T1, paved-road adopter)

**Maya (platform lead):** Hi Priya. Quick walkthrough — you saw the playbook?

**Priya (acme-financial):** Yes, read it this morning. We have three affected
agents, all T1. Writer, summariser, compliance-helper.

**Maya:** The paved-road path is `platform update`. Both attributes are emitted
during v3.x so your dashboards keep working. The only hand-work is a
search-replace in two of your Grafana panels — the FAQ entry covers it.

**Priya:** We can do that this week. Compliance review?

**Maya:** None required for the attribute rename — content is unchanged; only
the span-attribute key moves.

**Priya:** Office hours Wednesday if we hit anything?

**Maya:** Yes — I'll be there. Dependency: we need your three agents' manifests
to drop the `.id`-only emissions by rung 3. Playbook says 2027-02-26 for T1.

**Priya:** We'll migrate by end of November and let you know.

**Outcome:** Migrate on time; no ER. Communication: office hours, async in
PR review.

---

## Scene 2 — @globex-health (T2, compliance review cycle)

**Maya:** Hi Jordan. Eight affected agents?

**Jordan (globex-health):** Yes, and that's where it gets tricky. Any change
touching span attributes on patient-facing agents goes through a compliance
review cycle. Review cadence is monthly; next review is 2026-12-15.

**Maya:** So the migration cannot land before mid-December for your fleet?

**Jordan:** Realistically no, and we probably can't complete all eight by
year-end even after review signs off. We'd need January for the long tail.

**Maya:** Rung-2 → rung-3 for T2 is 2027-01-01 at earliest; that still leaves
you under the dwell. But rung 3's exit also requires adoption of the
replacement to hit 50% of affected manifests. If compliance signs off
2026-12-15, can you commit to five of eight migrated before 2026-12-31?

**Jordan:** With a blanket extension on the other three, probably yes.

**Maya:** Let's file an ER covering all eight through the compliance window.
Exit criterion: compliance sign-off expected 2026-12-15; full migration by
end of January 2027. Owner is you; reviewer is @paved-road-sdk-maintainers.

**Jordan:** OK. One question — if compliance review slips, how do we handle it?

**Maya:** Re-review the ER before the target date. Either the paved road
extends the ER (we've done it before), or we move the target date and record
the slip. Blank dates are the thing we don't do.

**Outcome:** ER-2026-0051 filed covering all 8 agents. Communication:
dedicated 1:1; follow-up email to legal / compliance confirming the date.

---

## Scene 3 — @initech (T3, forked SDK, owner unreachable)

**Maya:** Sam, you're T3 on an internal-ops copilot?

**Sam (initech):** Yes. The agent pre-dates the paved-road rollout; it's on a
fork of SDK v2.3.4 — we never adopted the mainline SDK.

**Maya:** Who maintains it today?

**Sam:** Devon owned it. Devon is out until 2026-11-20 — paternity leave.

**Maya:** Dwell at T3 is tight (2 weeks per rung), so rung-2 → rung-3 is
2027-01-01, which is after Devon returns. But the fork is already outside the
ladder because it's not on mainline SDK.

**Sam:** The fork doesn't emit the manifest stream at all. We know because
the invisibility column in the adoption dashboard flagged this agent last
quarter.

**Maya:** So two things. First, this agent is invisible to the ladder's rung-5
exit criterion no matter what — we can't observe zero references. Second, the
agent also isn't on `platform.session.id` in the first place; the fork
predates that attribute. But we need to document it so the dashboard's
invisibility column stops growing unexplained.

**Sam:** What does the ER cover?

**Maya:** The adapter-boundary violation (forked SDK), not the attribute
rename. Exit criterion: when Devon returns, we scope a migration back to
mainline; target date 2026-12-04 to re-open the conversation; if the tenant
chooses not to migrate, the agent is decommissioned.

**Sam:** Decommission is an option. The copilot is light-use; we may just
retire it.

**Maya:** Either outcome is fine; both are dated. File the ER and we'll
re-review on 2026-12-04.

**Outcome:** ER-2026-0052 filed covering the forked-SDK agent, with the "owner
returns" date as the re-review trigger. Communication: office hours (Sam
brought the question), 1:1 follow-up for the ER draft.

---

## Scene 4 — Platform-team wrap

**Maya:** Three ERs on the table from the tabletop — globex-health,
initech, and one more that came up out-of-band from `acme-financial`'s
data team: they key a Postgres column on `platform.session.id` as a foreign
key and can't rename it in this migration window; a schema migration is
scheduled for Q1 2027.

**Jordan / Priya / Sam:** (nods)

**Maya:** I'll draft ER-2026-0053 for the schema-column case and share the
tabletop transcript. mod-413 quarterly review packet reads the transcript
and the three ERs; the ladder's rung-2 announcement was 2026-11-06, so we're
inside the dwell.

**End of tabletop.**
```

### 2.5 Exception-register entries

Three ERs, one per surviving exception, each with a different exit-criterion type and date.

```yaml
# exception-register/ER-2026-0051.yaml
schema_version: exception/v1
id: ER-2026-0051
filed_at: 2026-11-06
filed_by: @jordan-globex-health
tenant: globex-health
agents:
  - patient-triage
  - records-explainer
  - billing-assist
  - intake-router
  - discharge-summariser
  - referral-helper
  - care-coord-agent
  - formulary-check
paved_road_rule_violated: deprecated-shape-use
summary: >
  Blanket extension for 8 patient-facing agents on SDK v2.x pending the
  tenant's monthly compliance review cycle. The attribute-rename migration
  (platform.session.id -> platform.session.uuid) cannot land before the
  compliance sign-off scheduled for 2026-12-15.
justification: >
  Globex-Health's internal policy requires compliance review for any change
  that modifies span-attribute keys on patient-facing agents. The review
  cadence is monthly; the next scheduled review is 2026-12-15. Attempting
  the migration ahead of review would violate the tenant's internal policy
  irrespective of the paved-road ladder's dwell.
mitigations:
  - All 8 agents continue to emit platform.session.id via the SDK v3.x shim
    (the ladder's design assumption); dashboards continue to work.
  - Tenant's compliance-review documentation references this ER by id.
  - The attribute-contract test will not tighten to "uuid only" for this
    tenant's agents until all 8 are migrated.
exit_criterion:
  type: tenant-change
  description: >
    Compliance review signs off on the attribute rename on 2026-12-15;
    tenant commits to migrating at least 5 of 8 agents by 2026-12-31 and
    the remaining 3 by 2027-01-31.
  target_date: 2027-01-31
owner: "@jordan-globex-health"
reviewer: "@paved-road-sdk-maintainers"
status: approved
reviews:
  - date: 2026-11-06
    reviewer: "@paved-road-sdk-maintainers"
    disposition: approved
    notes: >
      Scoped to the attribute rename. Exit date is firm; re-review on
      2026-12-15 if compliance review slips.
```

```yaml
# exception-register/ER-2026-0052.yaml
schema_version: exception/v1
id: ER-2026-0052
filed_at: 2026-11-06
filed_by: @sam-initech
tenant: initech
agents:
  - internal-ops-copilot
paved_road_rule_violated: adapter-boundary
summary: >
  Internal-tool agent is on a fork of the paved-road SDK (v2.3.4) that
  pre-dates the mainline SDK's attribute-contract test. The agent does not
  emit the manifest stream and is invisible to the deprecation ladder's
  rung-5 exit criterion.
justification: >
  The agent was built before the paved-road rollout. Its maintainer (Devon)
  is on leave until 2026-11-20. No decision can be made until Devon returns;
  this ER records the agent's state so the dashboard's invisibility column
  has a documented explanation rather than an unexplained gap.
mitigations:
  - Agent is not on platform.session.id (predates the attribute); the
    attribute rename does not directly affect it.
  - Access limited to the internal-ops team; no cross-tenant exposure.
  - Spend is bounded by the tenant's internal rate limits; not a cost risk.
exit_criterion:
  type: retirement
  description: >
    Devon returns 2026-11-20. By 2026-12-04, either (a) the tenant commits
    to migrating onto mainline SDK (with its own dated plan tracked
    separately) OR (b) the agent is decommissioned and this ER is closed.
  target_date: 2026-12-04
owner: "@sam-initech"
reviewer: "@paved-road-sdk-maintainers"
status: approved
reviews:
  - date: 2026-11-06
    reviewer: "@paved-road-sdk-maintainers"
    disposition: approved
    notes: >
      Target date is the re-review trigger, not the resolution date.
      Approved to unblock the dashboard narrative; resolution comes at
      re-review on 2026-12-04.
```

```yaml
# exception-register/ER-2026-0053.yaml
schema_version: exception/v1
id: ER-2026-0053
filed_at: 2026-11-06
filed_by: @data-platform-acme
tenant: acme-financial
agents:
  - sessions-analytics-pipeline  # not an agent, a downstream data consumer
paved_road_rule_violated: deprecated-shape-use
summary: >
  Postgres schema uses platform.session.id as a foreign-key column on the
  session-events fact table. Renaming the column requires a schema migration
  that is scheduled for Q1 2027; it cannot complete inside the attribute
  rename's rung-4 → rung-5 window without disrupting the data pipeline.
justification: >
  The `session_events.session_id` column has downstream dependencies in a
  dashboard pipeline, a nightly reconciliation job, and an auditor-exported
  extract. All three must be updated in lockstep; coupling the span-attribute
  rename to the schema rename risks a mismatch window. The data-platform
  team's schema migration is on the Q1 2027 roadmap.
mitigations:
  - The pipeline reads span-attribute values and writes to the schema column;
    the SDK v3.x shim keeps emitting .id so the pipeline is unaffected during
    the shim window.
  - The data-platform team commits to a schema migration PR by 2027-02-01
    ahead of rung-5 deletion.
  - Attribute-content audit confirms the value does not change — only the
    key name.
exit_criterion:
  type: paved-road-change
  description: >
    Data-platform ships the session_id -> session_uuid schema migration in
    Q1 2027. Once the schema migration lands, the pipeline is updated to
    read platform.session.uuid and this ER is closed. Paved-road rung 5 is
    scheduled for 2027-06-18; schema migration lands before then.
  target_date: 2027-02-15
owner: "@data-platform-acme"
reviewer: "@paved-road-sdk-maintainers"
status: approved
reviews:
  - date: 2026-11-06
    reviewer: "@paved-road-sdk-maintainers"
    disposition: approved
    notes: >
      Downstream-dependency ER. Exit date targets schema migration completion
      ahead of rung 5. Re-review at 2027-02-15 if migration slips.
```

### 2.6 Standards cross-walk

| Standard / Project | Function / clause | Where exercised |
|---|---|---|
| NIST AI RMF | GOVERN 1.1 (policies, processes, procedures) | §2.2 ladder policy versioned, signed, scoped |
| NIST AI RMF | GOVERN 1.4 (life-cycle management) | §2.2 ladder rungs and exit criteria |
| NIST AI RMF | MAP 5.1 (impact and benefits) | §2.4 tabletop records tenant-specific impact |
| NIST AI RMF | MANAGE 1.1 (risks prioritized based on impact) | §2.5 ERs with tier-weighted dwell and exit criteria |
| NIST AI RMF | MANAGE 2.2 (ongoing monitoring) | §2.3 playbook's "Who is affected" query re-run per window |
| NIST AI RMF | MANAGE 2.4 (mechanisms to maintain or recover compliance) | §2.3 rollback plan; §2.5 ER exit paths |
| OWASP Top 10 for LLM Applications | LLM10 Unbounded Consumption | Ladder is the mechanism that retires expensive deprecated code paths safely |
| OWASP Machine Learning Security Top 10 | ML07 Transfer Learning Attack (model/SDK supply-chain hygiene) | §2.2 ladder scope: paved-road adapter SemVer governance |
| MITRE ATLAS | AML.TA0001 Reconnaissance (tenant-fingerprinting discipline) | §2.3 "Who is affected" query names specific tenants only in the playbook, not in release notes |
| CNCF Platforms whitepaper | "platforms as products" with life-cycle management | §2.2 ladder as product-lifecycle discipline |
| CNCF Platform Engineering Maturity Model | Interfaces Level 4 (Optimizing): "deprecation ladders run" | §2.2 operationalising the Level-4 indicator |
| W3C Trace Context | trace-id naming nomenclature | §2.3 the rename itself aligns with Trace Context |

### 2.7 What the ladder deliberately does not do

- **Govern upstream framework releases.** Anthropic Agent SDK, OpenAI Agents SDK, Google ADK, Microsoft Agent Framework, LangGraph / Temporal rev on their own cadences. The ladder governs the paved-road *adapter* for each — not the framework. See chapter 07's scope statement.
- **Replace the exception register with permanent exemptions.** An ER whose exit date is "indefinite" is a fork. The policy rejects blank or indefinite target dates; §2.5 shows three dated exits.
- **Alert on dwell breaches.** [[mod-410]] owns alerting; the ladder's signals feed the quarterly governance review ([[mod-413]]), not pagers.
- **Promise rollback past 48 hours.** The rollback plan in §2.3 is a bounded safety net. A tenant that needs more than 48 hours is on the ER path.
- **Shorten dwell under leadership pressure.** The dwell numbers in the policy are signed. Changing them requires a `ladder-policy/v2` PR with @mod-413-chair ratification; cutting dwell once costs more trust than the cleanup saves.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Tier-sensitive dwell (T1=8w, T2=4w, T3=2w) | Named numbers per tier | Calendar-fixed dwell | Tier encodes blast radius; a T1 tenant surprise is a customer-impact incident while a T3 tenant surprise is a tool-maintenance ticket. Dwell should scale with blast radius. |
| Dwell is a minimum, not a maximum | Platform may extend | Fixed dwell | A migration touching safety-plane rules deserves longer dwell than one renaming an internal attribute. "Minimum" lets the paved road absorb that variance without amending the policy. |
| Rung 5 requires zero manifest references, not a date | Data-driven exit | Calendar-driven exit | A date-driven deletion will break the last holdout. The ladder depends on the manifest stream from [[exercise-03-adoption-metric-dashboard]] to prove zero. |
| Shadow mode via SDK v3.x shim | Both attributes emitted | Immediate replacement | A silent cut-over breaks every downstream dashboard and alert. The shim window is how the ladder is non-disruptive during rung 1 → rung 4. |
| ER's exit criterion types enumerated | `paved-road-change` / `tenant-change` / `retirement` | Free-form | Three types are enough; enumerating them prevents "indefinite" from sneaking in as a fourth. The §2.5 examples use each. |
| ER target dates never blank | Enforced by schema | Advisory | A dated ER can be re-reviewed; a blank one cannot. The register's quarterly review ([[mod-413]]) cannot act without dates. |
| Tabletop as dialog, not prose | Three scenes, three dispositions | Summary paragraph | A dialog surfaces the moments where the policy has a tacit decision (e.g., "we don't extend an ER past 90 days without re-review"). Prose glosses over those. |
| Playbook "What tenants need to do" is three commands | Primary case = `platform update` | Ten-step walkthrough | Chapter 07 is explicit: if the playbook is long, the paved-road claim ("you type one command") is broken. Everything past three steps is ER territory. |
| Rollback bounded at 48 hours | Documented upper bound | Open-ended rollback | Tenants that need longer are on a different mechanism (ER). A 48-hour rollback is a safety net for the paved road's mistakes, not a long-term hold. |
| Office-hours office hours as part of rung-1 exit | Required | Optional | Rung 1 exits only after the migration playbook has been covered twice in office hours. Playbook-without-office-hours equals announcement-without-channel. |
| ER-2026-0053 (schema column) included | Downstream-data-dependency case | Omitted | The three worked ERs each demonstrate a different failure mode; a data-pipeline dependency is a realistic case that pure "agent-side" ERs would hide. |
| Signature roles are placeholders | `@platform-lead` style | Real names | A solution file in a curriculum solutions repo should not invent real signatories; roles are the structure. The real policy copies this shape with real names. |

---

## 4. Validation steps

A submission passes review when:

1. **`deprecation-ladder.md`** includes all five rungs with named platform action, tenant signal, tier-sensitive dwell, and exit criterion per rung.
2. **Tier-sensitive dwell is justified** per tier in two sentences max (§2.2).
3. **Rung 5 exit criterion depends on the manifest stream** showing zero active references for two consecutive weekly windows, except for agents covered by an approved ER.
4. **Policy versioned and signed.** `ladder-policy/v1`; signature block filled with role placeholders.
5. **`migrations/platform-session-id-to-uuid.md`** follows the chapter-07 template — summary, reason, impact (enumerated from the manifest-stream query), timeline (the five rungs with real dates), what-to-do (three commands primary case), rollback (48h-bounded), exception path.
6. **"Who is affected" is enumerated** at publish time with 6–12 affected agents across 3–4 tenants.
7. **`tabletop-2026-11-06.md`** is 1–2 pages of dialog covering three tenants with three distinct dispositions (migrate on time; ER for compliance window; ER for unreachable owner).
8. **Three ERs filed**, each with a different exit-criterion type (`tenant-change`, `retirement`, `paved-road-change`) and a different dated target.
9. **Every ER has owner, reviewer, and at least one review entry** (approved or needs-more-info).
10. **No ER has a blank or indefinite exit date.**
11. **README** names dwell numbers with two-sentence rationale, two "I was surprised by" observations, and one open question for [[mod-413]].

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Ladder rungs covered | Fewer than 5 | 5 rungs, uneven detail | Five rungs with platform action, tenant signal, tier-sensitive dwell, exit criterion |
| Dwell tier-sensitivity | One number | Tier-mentioned | Per-tier dwell with two-sentence rationale |
| Rung-5 exit criterion | Date-only | Manifest mention | Manifest-stream + two-consecutive-windows + ER-covered exception, explicitly |
| Policy signature + versioning | None | Version only | `ladder-policy/v1` + signature block with role placeholders + supersedes line |
| Playbook template adherence | Free-form | Partial | Summary + reason + impact (enumerated) + timeline + what-to-do + rollback + exception path |
| Playbook primary case brevity | 5+ steps | 3–4 steps | Primary case = `platform update` + test + build; anything else is ER |
| Tabletop form | Prose | Mixed | Three scenes in dialog form; three distinct dispositions |
| ER diversity | Carbon copies | Two distinct | Three ERs; three distinct exit-criterion types; three distinct dates |
| ER completeness | Missing fields | Some fields | Every ER has filed_at, filed_by, tenant, agents, rule, summary, justification, mitigations, exit_criterion {type, description, target_date}, owner, reviewer, status, reviews[] |
| Exit dates | Blank / indefinite | Vague | Every ER has a concrete `target_date` |
| Standards cross-walk | None | One standard | NIST RMF + OWASP LLM / ML + MITRE ATLAS + CNCF whitepaper + CNCF maturity + W3C Trace Context |
| Scope statement | None | Implicit | §2.7 names what the ladder does *not* govern (upstream framework releases, permanent exemptions, alerting, long rollback, political dwell cuts) |
| README | Marketing | One item | Dwell rationale + two "surprised by" + one open question for mod-413 |

Pass = 20/26 with no zero on ladder rungs, rung-5 exit criterion, ER diversity, exit dates, or standards cross-walk.

---

## 6. Common mistakes

- **Rung-5 exit based on a calendar date.** The one deletion that will break someone is the one driven by "it has been six months". The policy depends on the manifest stream saying zero for two consecutive windows; without it, deletion is a gamble.
- **Dwell cut short because leadership wants the cleanup now.** The ladder is a commitment. Cutting dwell once costs more trust than the cleanup saves. If leadership wants faster turnaround, the intervention is to ship the replacement earlier, not to compress dwell.
- **ERs with blank or "indefinite" target dates.** An exception with no exit is a fork. The register schema rejects blank `target_date`; the quarterly review ([[mod-413]]) re-reviews any that have expired.
- **Playbook announced without a shipped replacement.** Rung 1 requires the replacement to be shipping. "We announce a deprecation and ship the replacement in Q2" is how adoption of the replacement stalls and the ladder gets stuck at rung 2.
- **Playbook's "what tenants need to do" is a ten-step procedure.** Chapter 07 is explicit: the primary case is `platform update`. If your playbook has ten steps, the paved-road claim is broken; move the steps into the ER path or into the SDK itself.
- **Tabletop as a summary paragraph.** Prose glosses over the moments where the policy has a tacit decision. A dialog surfaces them: "we don't extend an ER past 90 days without re-review" is the kind of rule nobody realises is unwritten until it is enforced out loud.
- **Dependency ignored.** Downstream data pipelines, dashboards, auditor exports, and schema columns that key on a deprecated attribute are the cases most often missed. ER-2026-0053 is the canonical example; without a schema-column ER type, the rung-4 → rung-5 transition catches the data team by surprise.
- **Migration playbook without a rollback path.** A migration that goes wrong in production has no safe exit without a documented rollback. The 48-hour SDK pin is the standard; without it, the first failing tenant is a political crisis.
- **Mixing the ladder with upstream framework retirement.** When Anthropic retires an SDK major, the paved road's job is to track it with the adapter's SemVer policy, not to re-run the whole ladder. The ladder governs *our* artefacts; the framework is upstream.
- **Rushed Office hours.** Rung 1 requires the migration to be covered twice in office hours before rung 2 begins. Playbook-published-only, without conversation, is how tenants are surprised at rung 3.
- **Treating a tabletop's ER drafts as production commitments.** A tabletop proposes ERs; the formal filing is a separate step with a signed owner. §2.4 shows three ER drafts; §2.5 is where they become YAML records.
- **Three carbon-copy ERs.** If every ER has the same exit type and same date, the register is not a register — it is a formality. §2.5 deliberately exercises three types (`tenant-change`, `retirement`, `paved-road-change`) with three different dates.

Example "I was surprised by" observations a reviewer should accept:

- "The rung-5 'zero active manifests' rule is a surprisingly strong constraint. We expected it to be a formality but it turns out to be the single most load-bearing policy decision — it is what distinguishes a safe deletion from a hopeful one. The downstream effect is that the adoption dashboard's invisibility column becomes a hard dependency, not an advisory signal."
- "The ER's `target_date` field is harder to fill in than it looks. Globex-Health's exit date is a function of their internal compliance cadence, not ours; initech's is a function of a single person's leave schedule. The target date is the tenant's calendar, not the platform's, and the policy has to accept that."

Open question for [[mod-413]] (the README's "open question"):

- "The ladder treats dwell as tier-sensitive (T1=8w, T2=4w, T3=2w). Should it also be sensitivity-sensitive? A safety-plane rule change (touching [[mod-411]]) arguably deserves longer dwell than a template-cosmetic change even at the same tier. The current policy does not encode this; chapter-07 notes the issue but leaves it to the next rev. Our proposal: dwell = base(tier) × multiplier(change-sensitivity), with multipliers in a signed table ratified by mod-413."

---

## 7. References

Normative standards and frameworks:

- NIST AI Risk Management Framework (AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- OWASP Top 10 for Large Language Model Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/

Observability and semantics:

- W3C Trace Context — https://www.w3.org/TR/trace-context/
- OpenTelemetry Semantic Conventions for Generative AI — https://opentelemetry.io/docs/specs/semconv/gen-ai/

Platform-engineering frames:

- CNCF Platforms whitepaper — https://tag-app-delivery.cncf.io/whitepapers/platforms/
- CNCF Platform Engineering Maturity Model — https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/
