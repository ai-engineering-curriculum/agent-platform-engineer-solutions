# Exercise 04 — Dataset Versioning and Provenance (Solution)

> Module: `mod-407-evaluation-platform-and-regression-gating`
> Type: design + implementation exercise (worked manifest schema, runnable CLI sketch, decision rationale, rubric)

---

## 1. Solution overview

Every regression gate ([[exercise-02-promptfoo-based-regression-gate]]) and every harness template ([[exercise-01-inspect-harness-template-library]]) ultimately reads from a dataset. A dataset without versioning and provenance is a slow-moving incident waiting to happen:

- A dataset edited in place turns a historical pass/fail trend into a lie.
- A dataset re-derived from traces ([[exercise-03-trace-replay-store-schema-design]]) that have since been deleted cannot be reproduced.
- A dataset whose labels were produced by an unpinned LLM or an un-named human workflow has no recoverable truth.
- A dataset that contains customer data has to honor data-subject deletion requests without silently invalidating every past eval that used that row.

The deliverable is a **dataset versioning and provenance system**: a manifest schema that is the authoritative description of a dataset version, a content-addressed storage layout, a small CLI for publishing / verifying / resolving versions, and a lifecycle policy for deletion requests. Everything in this exercise is designed to be adopted incrementally — a team can start by writing manifests for their existing datasets without moving a single byte.

The system has three design pillars:

1. **Datasets are immutable; names resolve.** A "version" is content-addressed. A human-readable tag like `customer-support/v3` resolves to a version; the version itself is a digest and never changes.
2. **Provenance is first-class, not a README.** Who, what, when, from where, labeled by whom, under which policy — all of that lives in the manifest and is verified by the CLI.
3. **Deletion is explicit and reversible-ish.** The system supports removing a row or redacting a cell in a way that produces a new version and keeps the old one for exactly as long as retention policy allows — so past gates can still be explained even after a data-subject request.

---

## 2. Worked implementation

### 2.1 Storage layout

Datasets live in an object store (S3, GCS, or a filesystem for local dev). The layout is strictly content-addressed.

```
dataset-store/
├── blobs/
│   └── sha256/
│       └── ab/cd/abcdef...                      # one file per unique content blob
├── manifests/
│   └── sha256/
│       └── 12/34/123456...                      # one file per unique manifest
└── tags/
    └── customer-support/
        ├── v3                                   # file containing a manifest sha256
        └── v3.1
```

Three properties fall out of this layout:

- **Blobs dedupe.** A row that survives from v3 to v4 is stored once, not twice.
- **Manifests are themselves addressable.** A manifest's sha256 is the canonical version identifier; tags are just pointers.
- **Tags are mutable, versions are not.** `tags/customer-support/v3` can be updated (rare — usually to correct a tagging error), but the manifest it used to point to is still there.

### 2.2 Manifest schema (the normative artifact)

The manifest is YAML on disk, validated against a JSON Schema at every publish and resolve.

```yaml
# manifest example: customer-support v3
schema_version: 1
dataset_id: customer-support
version: v3

# Content identity of the manifest is its sha256; this field records the
# digest for human readability and is verified by the CLI on resolve.
manifest_sha256: null  # populated at publish time

# The dataset is the ordered list of rows, each referencing a blob.
rows:
  - id: csat-0001
    sha256: 7f3e1a...        # digest of the row bytes in its canonical JSON form
    bytes: 412
    media_type: application/json
    labels:
      topic: billing
      sensitivity: pii-present
  - id: csat-0002
    sha256: 2a8c9d...
    bytes: 388
    media_type: application/json
    labels:
      topic: shipping
      sensitivity: pii-absent

# Source: where the rows came from. Multiple sources are allowed; each row
# must trace back to at least one. The CLI verifies at least one source
# matches each row.
sources:
  - kind: trace_store
    description: "Sampled from production traces for customer-support agent."
    trace_store:
      schema_version: 1                              # from [[exercise-03-trace-replay-store-schema-design]]
      selection:
        tenant: "acme"
        outcome: "ok"
        time_range: ["2026-10-01T00:00:00Z", "2026-10-07T00:00:00Z"]
        sampled_at: "2026-10-14T18:22:00Z"
        sample_size: 300
        random_seed: 1739
      run_ids_file: inputs/customer-support/run-ids-v3.txt  # explicit list, content-addressed
      run_ids_sha256: 4b1d02...
  - kind: human_authored
    description: "Hand-written edge cases for refund policy."
    human_authored:
      authors: ["alice@example.internal", "bob@example.internal"]
      authored_at: "2026-10-12"
      rows: ["csat-1001", "csat-1002", "csat-1003"]

# Labels: provenance of the ground truth (expected outputs / rubrics / tags).
labels_provenance:
  - row_ids: ["csat-0001", "csat-0002"]
    method: llm_assisted_human_reviewed
    llm:
      model_binding: "pinned-labeler-v2"           # pinned; no floating alias
      prompt_sha256: 9e2a11...
      temperature: 0
      seed: 11
    reviewers: ["carol@example.internal"]
    reviewed_at: "2026-10-13"
  - row_ids: ["csat-1001", "csat-1002", "csat-1003"]
    method: human_only
    reviewers: ["alice@example.internal", "bob@example.internal"]
    reviewed_at: "2026-10-12"

# Policy envelope: inherited from mod-405 (policy plane). Datasets in a more
# permissive policy class cannot be joined to a more restrictive agent.
policy:
  data_residency: internal-only
  pii_tier: tier-2                                   # contains quasi-identifiers
  lawful_basis: internal-training
  retention:
    class: standard
    until: "2027-10-14"

# Lineage: predecessors in the dataset's history. Required for v > v1.
lineage:
  parent_version: v2
  parent_manifest_sha256: 5a21cb...
  changes:
    added_rows: ["csat-1001", "csat-1002", "csat-1003"]
    removed_rows: []
    redacted_rows: []                               # row-level redactions; see §2.5
    relabeled_rows: []

# Signatures: who signed off on the version. Enforced by the CLI at publish.
signatures:
  - signer: "eval-platform-reviewers"
    signed_at: "2026-10-14T18:45:00Z"
    signature: "<opaque; e.g., sigstore bundle reference>"

# Standards mapping: which catalog items this dataset is meant to exercise.
standards:
  nist_rmf_functions: [MEASURE, MANAGE]
  owasp_ml_top_10: []                                # applicable risk IDs after cross-walk
  mitre_atlas: []                                    # applicable tactic / technique IDs
```

The JSON Schema (abbreviated — the full schema would include each `$defs` entry):

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id":     "https://platform.example/dataset/manifest.v1.json",
  "title":   "Dataset Manifest v1",
  "type":    "object",
  "required": [
    "schema_version", "dataset_id", "version",
    "rows", "sources", "labels_provenance", "policy"
  ],
  "properties": {
    "schema_version": { "const": 1 },
    "dataset_id":     { "type": "string", "pattern": "^[a-z0-9][a-z0-9-]*$" },
    "version":        { "type": "string", "pattern": "^v[0-9]+(\\.[0-9]+)*$" },
    "manifest_sha256":{ "type": ["string","null"], "pattern": "^[0-9a-f]{64}$" },
    "rows": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["id","sha256","bytes","media_type"],
        "properties": {
          "id":        { "type": "string" },
          "sha256":    { "type": "string", "pattern": "^[0-9a-f]{64}$" },
          "bytes":     { "type": "integer", "minimum": 0 },
          "media_type":{ "type": "string" },
          "labels":    { "type": "object", "additionalProperties": true }
        }
      }
    },
    "sources": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["kind"],
        "properties": {
          "kind": { "enum": ["trace_store","human_authored","synthetic","external"] }
        }
      }
    },
    "labels_provenance": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["row_ids","method"],
        "properties": {
          "row_ids":   { "type": "array", "items": { "type": "string" } },
          "method":    { "enum": ["human_only","llm_only","llm_assisted_human_reviewed","synthetic"] },
          "reviewers": { "type": "array", "items": { "type": "string" } },
          "reviewed_at": { "type": "string", "format": "date" },
          "llm": {
            "type": "object",
            "properties": {
              "model_binding": { "type": "string" },
              "prompt_sha256": { "type": "string" },
              "temperature":   { "type": "number" },
              "seed":          { "type": "integer" }
            }
          }
        }
      }
    },
    "policy": {
      "type": "object",
      "required": ["data_residency","pii_tier","lawful_basis","retention"],
      "properties": {
        "data_residency": { "type": "string" },
        "pii_tier":       { "type": "string" },
        "lawful_basis":   { "type": "string" },
        "retention": {
          "type": "object",
          "required": ["class","until"],
          "properties": {
            "class": { "enum": ["short","standard","forensic","legal-hold"] },
            "until": { "type": "string", "format": "date" }
          }
        }
      }
    },
    "lineage": {
      "type": "object",
      "properties": {
        "parent_version":         { "type": "string" },
        "parent_manifest_sha256": { "type": "string", "pattern": "^[0-9a-f]{64}$" },
        "changes": {
          "type": "object",
          "properties": {
            "added_rows":     { "type": "array", "items": { "type": "string" } },
            "removed_rows":   { "type": "array", "items": { "type": "string" } },
            "redacted_rows":  { "type": "array", "items": { "type": "string" } },
            "relabeled_rows": { "type": "array", "items": { "type": "string" } }
          }
        }
      }
    },
    "signatures": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["signer","signed_at","signature"],
        "properties": {
          "signer":    { "type": "string" },
          "signed_at": { "type": "string", "format": "date-time" },
          "signature": { "type": "string" }
        }
      }
    },
    "standards": {
      "type": "object",
      "properties": {
        "nist_rmf_functions": { "type": "array", "items": { "enum": ["GOVERN","MAP","MEASURE","MANAGE"] } },
        "owasp_ml_top_10":    { "type": "array", "items": { "type": "string" } },
        "mitre_atlas":        { "type": "array", "items": { "type": "string" } }
      }
    }
  }
}
```

### 2.3 Row canonicalization

Row digests must be stable across writers; two editors producing "the same row" must get the same sha256. The canonicalization rule is:

1. The row is represented as UTF-8 JSON.
2. Object keys are sorted lexicographically at every depth.
3. No trailing whitespace; a single `\n` terminates the file.
4. Numbers use JSON's canonical form (no exponents for integers; no trailing zeros on floats).

Any row that fails canonicalization is rejected at publish; the CLI re-canonicalizes and shows the diff, but will not publish a non-canonical row.

### 2.4 CLI — publish, verify, resolve, diff (worked reference)

A minimal Python CLI illustrates the moving parts. The structure matters more than the exact language.

```python
#!/usr/bin/env python3
"""datasetctl — a small reference CLI for dataset versioning.

Subcommands:
  publish <dataset_id> <version> <dir>   Canonicalize, hash, upload, write manifest, tag.
  verify  <ref>                          Resolve ref to manifest; verify every blob matches sha256.
  resolve <ref>                          Print the manifest sha256 that <ref> resolves to.
  diff    <ref_a> <ref_b>                Row-level diff (added / removed / relabeled / byte-changed).
"""
from __future__ import annotations

import argparse
import hashlib
import json
import sys
from pathlib import Path
from typing import Any

MANIFEST_SCHEMA_VERSION = 1


def canonical_row_bytes(row: dict[str, Any]) -> bytes:
    # Sort keys at every depth; UTF-8; single trailing newline.
    return (json.dumps(row, sort_keys=True, separators=(",", ":"), ensure_ascii=False) + "\n").encode("utf-8")


def sha256_hex(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def load_manifest(path: Path) -> dict[str, Any]:
    # Real implementation uses a YAML parser; using JSON here keeps dependencies trivial.
    return json.loads(path.read_text())


def publish(args: argparse.Namespace) -> int:
    manifest_in = load_manifest(Path(args.dir) / "manifest.yaml")
    rows_file = Path(args.dir) / "rows.jsonl"
    if not rows_file.exists():
        print(f"missing {rows_file}", file=sys.stderr)
        return 2

    manifest = {
        "schema_version": MANIFEST_SCHEMA_VERSION,
        "dataset_id": args.dataset_id,
        "version": args.version,
        "rows": [],
        **{k: v for k, v in manifest_in.items() if k not in {"rows", "schema_version", "dataset_id", "version"}},
    }

    seen_ids: set[str] = set()
    for line in rows_file.read_text().splitlines():
        row = json.loads(line)
        row_id = row["id"]
        if row_id in seen_ids:
            print(f"duplicate row id: {row_id}", file=sys.stderr)
            return 2
        seen_ids.add(row_id)

        row_bytes = canonical_row_bytes(row)
        row_sha = sha256_hex(row_bytes)
        manifest["rows"].append({
            "id": row_id,
            "sha256": row_sha,
            "bytes": len(row_bytes),
            "media_type": "application/json",
            "labels": row.get("labels", {}),
        })
        upload_blob(row_sha, row_bytes)              # upload if absent

    manifest_bytes = (json.dumps(manifest, sort_keys=True, separators=(",", ":")) + "\n").encode("utf-8")
    manifest_sha = sha256_hex(manifest_bytes)
    manifest["manifest_sha256"] = manifest_sha
    manifest_bytes = (json.dumps(manifest, sort_keys=True, separators=(",", ":")) + "\n").encode("utf-8")

    upload_manifest(manifest_sha, manifest_bytes)
    write_tag(args.dataset_id, args.version, manifest_sha)
    print(f"published {args.dataset_id}/{args.version} as {manifest_sha}")
    return 0


def verify(args: argparse.Namespace) -> int:
    manifest_sha = resolve_ref(args.ref)
    manifest = fetch_manifest(manifest_sha)
    mismatches = 0
    for r in manifest["rows"]:
        blob = fetch_blob(r["sha256"])
        if sha256_hex(blob) != r["sha256"]:
            print(f"blob mismatch for row {r['id']}: {r['sha256']}", file=sys.stderr)
            mismatches += 1
        if len(blob) != r["bytes"]:
            print(f"size mismatch for row {r['id']}: {r['bytes']} vs {len(blob)}", file=sys.stderr)
            mismatches += 1
    if mismatches:
        return 1
    print(f"verified {manifest_sha}: {len(manifest['rows'])} rows, all match")
    return 0


def diff(args: argparse.Namespace) -> int:
    a = fetch_manifest(resolve_ref(args.ref_a))
    b = fetch_manifest(resolve_ref(args.ref_b))
    a_rows = {r["id"]: r for r in a["rows"]}
    b_rows = {r["id"]: r for r in b["rows"]}
    added = sorted(set(b_rows) - set(a_rows))
    removed = sorted(set(a_rows) - set(b_rows))
    changed = sorted(
        rid for rid in set(a_rows) & set(b_rows)
        if a_rows[rid]["sha256"] != b_rows[rid]["sha256"]
    )
    relabeled = sorted(
        rid for rid in set(a_rows) & set(b_rows)
        if a_rows[rid].get("labels") != b_rows[rid].get("labels")
        and a_rows[rid]["sha256"] == b_rows[rid]["sha256"]
    )
    print(json.dumps({
        "a": args.ref_a, "b": args.ref_b,
        "added": added, "removed": removed, "changed": changed, "relabeled": relabeled,
    }, indent=2))
    return 0


# upload_blob / upload_manifest / write_tag / resolve_ref / fetch_blob / fetch_manifest
# are thin wrappers over the object store. Elided here; the reference implementation
# writes to ./dataset-store/ for local dev and S3 for production.


def main() -> int:
    ap = argparse.ArgumentParser(prog="datasetctl")
    sub = ap.add_subparsers(dest="cmd", required=True)
    p = sub.add_parser("publish"); p.add_argument("dataset_id"); p.add_argument("version"); p.add_argument("dir"); p.set_defaults(fn=publish)
    v = sub.add_parser("verify");  v.add_argument("ref");                           v.set_defaults(fn=verify)
    d = sub.add_parser("diff");    d.add_argument("ref_a"); d.add_argument("ref_b"); d.set_defaults(fn=diff)
    args = ap.parse_args()
    return args.fn(args)


if __name__ == "__main__":
    sys.exit(main())
```

Four behaviors of this CLI are load-bearing:

- **Publish is a pure function of input.** Given the same `rows.jsonl` and the same manifest metadata, publish produces the same `manifest_sha256`.
- **Verify is standalone.** It does not trust the tag; it resolves and re-hashes every blob. An operator who suspects tampering can run verify without the rest of the system cooperating.
- **Diff is row-level, not line-level.** The output is machine-readable so the regression gate can consume it to decide "this dataset change should require re-establishing the baseline."
- **Canonicalization is explicit and tested.** A test suite feeds a dozen edge-case rows (unicode normalization, nested whitespace, duplicate keys) and asserts stable digests.

### 2.5 Deletion, redaction, and data-subject requests

A data-subject-deletion request is where naïve "immutable datasets" collapse. The system handles it in three steps:

1. **Identify rows.** The incoming request has a subject identifier (a salted hash from the trace store's redaction profile, [[exercise-03-trace-replay-store-schema-design]]). The CLI scans each version of the affected dataset and reports every `(version, row_id)` that contains data about the subject.
2. **Publish a redacted successor version.** For each affected version, a new version is published (`v3 → v3.r1`) whose manifest has `lineage.changes.redacted_rows` populated and whose row blobs are replaced by a redacted form of the same row id. Past tags are updated **only** for the active (production) version; historical tags point at the originals.
3. **Expire the originals on policy.** The original row blobs are retained until `policy.retention.until` — which for a PII-containing row should be short — and then deleted by a lifecycle job. The manifest still references them but `verify` on a legal-hold-released original version will fail after retention expiry; this failure is **expected** and is itself the proof that the data was deleted.

A `legal-hold` retention class blocks step 3 entirely — the lifecycle job must skip any manifest whose retention is legal hold, even if the subject requested deletion, until legal hold is released. The CLI records refusals as events so the request-handling log is complete.

### 2.6 Interaction with other exercises

- **Regression gate** (exercise 02) resolves dataset references by tag at the start of each run; the manifest sha256 is baked into the gate's result JSON so a failure can be reproduced against the exact dataset it fired on.
- **Harness template library** (exercise 01) requires every template-record to point at a dataset manifest; a template without a manifest reference is deprecated.
- **Trace store** (exercise 03) is a source for seeding datasets. The `sources[].trace_store.run_ids_file` is itself content-addressed; the same manifest can be resolved and re-verified even after a trace-store retention run deletes the underlying traces, because the digest-level content is preserved in the dataset's blobs.
- **Policy plane** (mod-405) owns `policy.pii_tier` and `policy.data_residency`. Datasets inherit those fields and the gate refuses to apply a dataset to an agent whose policy class is more restrictive.

### 2.7 Lineage queries

Because each manifest records `parent_manifest_sha256`, a lineage graph can be reconstructed by following the chain. The CLI offers a `lineage` subcommand that walks the chain and prints each version with the summary of changes — useful when "when did `csat-0042` enter this dataset?" is the operational question.

---

## 3. Decision rationale

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Version identity | Manifest sha256 (content-addressed) | Monotonic version number only | Numbers can be reused, edited, or collide across forks; a digest cannot. |
| Tag semantics | Mutable pointer to a manifest sha | Tag == version | Mutable tags allow fast-forward promotion ("v3 now points at v3.r1 after redaction"); content-addressing preserves history. |
| Blob dedupe | Content-addressed by row | Per-version copy | Datasets that evolve one or two rows at a time dedupe almost entirely; also makes partial fetches viable. |
| Row canonicalization | Explicit rule, tested | Whatever the YAML dumper produces | Two writers must produce the same digest for the same row; dumper defaults vary across libraries. |
| Label provenance | Required, with methods enum | Optional free text | An LLM-labeled dataset with no pinning is noise; the enum forces the right questions. |
| Policy fields | Inherited from mod-405 | Dataset invents its own | Prevents a lax dataset from being applied to a stricter agent. |
| Lineage | Parent pointer + changes | Opaque fork | A reviewer must be able to answer "what changed between v3 and v3.1?" without replaying the whole history. |
| Deletion | Redacted-successor version + original lifecycle expiry | In-place delete of rows | In-place deletion rewrites history and silently invalidates past gates; a successor keeps the audit trail. |
| Legal hold | Hard-block on deletion | Longer retention_until | Retention is time; legal hold is event-driven and must override time. |
| Signatures | On the manifest | On blobs | A reviewer signs off on the dataset version, not on individual bytes; the manifest is the unit of review. |
| Verification | Standalone CLI | Trust-the-tag | Any operator can verify a dataset without privileged access; this is the whole point of content-addressing. |
| Standards mapping | Required fields on every manifest | Prose in a README | The gate can mechanically check that a security-tagged dataset has an OWASP ML or MITRE ATLAS mapping. |

---

## 4. Validation steps

A dataset versioning system passes review when:

1. **Versions are content-addressed.** The manifest sha256 is the canonical version identifier; tags resolve to digests.
2. **Blobs dedupe.** Publishing a successor version that touches one row writes one new blob, not N.
3. **Row canonicalization is explicit and tested.** A test fixture with Unicode, nesting, and key ordering produces stable digests.
4. **Label provenance is required.** Every row is covered by a `labels_provenance` entry whose `method` is one of the enum values; LLM entries carry pinned `model_binding`, `prompt_sha256`, `temperature`, `seed`.
5. **Policy envelope is inherited from mod-405.** `pii_tier`, `data_residency`, `lawful_basis`, and retention are on every manifest.
6. **Lineage is explicit.** For `v > v1`, `parent_version`, `parent_manifest_sha256`, and the four changes arrays (added/removed/redacted/relabeled) are all filled in.
7. **Deletion produces a successor version.** The system does not edit a published manifest in place; deletion emits a `v*.r*` with `redacted_rows` populated.
8. **Legal-hold is enforced.** The lifecycle deleter refuses to expire a legal-hold-tagged manifest.
9. **Verify is standalone.** The CLI's `verify` can be run without talking to the publisher; a fresh checkout and object-store read-only credentials are enough.
10. **Standards mapping is required.** Every manifest carries NIST RMF function, OWASP ML Top 10 and MITRE ATLAS arrays (possibly empty, but present).
11. **Interoperation with exercise 02 and 03 is documented.** The regression gate consumes manifest digests; datasets seeded from traces reference the trace-store schema version.

---

## 5. Rubric

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Version identity | Mutable version number | Digest alongside number | Manifest sha256 is canonical; tags are pointers |
| Blob dedupe | Full copy per version | Shared store, no dedupe policy | Content-addressed blobs + written only if new |
| Row canonicalization | Dumper default | Rule stated | Rule stated + tests + CLI enforcement |
| Label provenance | Free text | Mentioned | Enum method + pinned LLM fields + reviewer identity |
| Policy envelope | Absent | PII field only | Full envelope from mod-405 (residency, PII tier, lawful basis, retention) |
| Lineage | Absent | Parent pointer only | Parent + four change arrays |
| Deletion flow | In-place edit | Successor without lifecycle | Successor + lifecycle expiry + legal-hold override |
| Verify tool | No CLI | Partial (tag resolution only) | Standalone verify re-hashes every blob |
| Interop | Not addressed | Mentioned | Manifest digests baked into gate results; trace-store source block present |
| Standards mapping | Missing | Prose | Required fields on every manifest; CLI validates |

Pass = 12/20 with no zero on version identity, label provenance, or deletion flow.

---

## 6. Common mistakes

- **Mutable versions.** "Just overwrite `v3` with the fixed rows" turns every historical pass/fail into fiction. Publish `v3.1`; let `v3` keep the receipts.
- **No row canonicalization.** Two writers produce different digests for the same row because their YAML dumpers quote strings differently; dedupe fails and lineage lies.
- **Labels without method.** A dataset labeled by an unpinned LLM is a stochastic process pretending to be ground truth. The method enum and the pinned fields force the honesty.
- **Deletion by in-place row removal.** A row that disappears from `v3` without a successor manifest invalidates every past gate that referenced that row, with no audit trail of why.
- **Using tags as keys in downstream artifacts.** Regression-gate results that store `dataset: customer-support/v3` and not the manifest digest cannot be reproduced after a tag move.
- **Letting datasets invent their own policy fields.** A dataset that declares itself `pii_tier: tier-0` without the policy plane's agreement is a loophole. Inherit from mod-405.
- **One monolithic retention window.** PII rows need short retention; synthetic rows can live a long time. Retention lives on the manifest, not on the storage tier.
- **Treating legal hold as "really long retention."** Legal hold is event-driven; a time-based policy that happens to be long can expire silently. Encode it as a hard-block class.
- **No signature.** A dataset version that nobody signed cannot be defended when it is the cause of a regression gate's decision.
- **Deleting blobs eagerly.** A blob referenced by a legal-held manifest or by an undeleted historical tag must not be reaped; add the grace window and make the reaper read the manifest graph.
- **Not mapping to standards.** A reviewer asking "which OWASP ML risk does this dataset exercise?" should get the answer from the manifest, not from a Slack thread.
- **Hand-written manifests.** The CLI exists so that the manifest is a build artifact. Hand-editing invites canonicalization drift and missing fields.

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
