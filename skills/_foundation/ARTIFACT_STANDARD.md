# Artifact Standard v1.0

Specializes `PROJECT_CONSTITUTION.md` principle 1 ("every artifact has `.md` + `.json`") into the
universal Artifact Rule every skill's own `ARTIFACT_RULES.md` inherits and specializes further.
This document defines the shared rules; it does not define any one skill's specific artifact
fields — that is each skill's own `OUTPUT_CONTRACT.md`/`OUTPUT_SCHEMA.json`.

## Artifact Lifecycle

Every artifact instance moves through a fixed status sequence, recorded in its own `status`
tracking field:

```
draft → in_review → approved → superseded
```

- **`draft`** — first emission, or a revision not yet reviewed.
- **`in_review`** — under Self Review, Peer Review, or Audit Review (see `REVIEW_STANDARD.md`),
  or awaiting a human decision at an approval gate (see `APPROVAL_STANDARD.md`).
- **`approved`** — accepted, either by passing review with no gate required, or by an explicit
  human approval decision where Constitution Principle 3 applies.
- **`superseded`** — a newer version of the same artifact family (same `project_id`, same
  `artifact_type`) has reached `approved`; the superseded version is retained as historical
  record, never deleted.

A version never regresses from `approved` back to `draft`. A materially revised artifact
(following a `change-request` or a rejected/conditioned approval) is emitted as a **new version**
with `status: in_review` (or `draft`, if not yet resubmitted for review), not by editing the
`approved` version in place.

## Artifact Ownership

Every artifact family has exactly one owning skill, stated in `artifacts/registry/`:
- The **owner skill** is the only skill authorized to emit a new version of that artifact family.
- A skill that finds another skill's artifact insufficient does not edit it — it raises a
  conflict to `orchestrator`, which routes the concern back to the owning skill (see every
  skill's `COLLABORATION_RULES.md`: "no skill silently overrides another skill's output").
- `audit-agent` and `approval-agent` never become the owner of an artifact they process
  (`audit-report`, `approval-package`, `approval-decision` are their *own* owned artifacts — the
  artifact they audit or route for approval remains owned by its original producer).

## Artifact Metadata

Every artifact's JSON projection carries these tracking fields, with no exceptions:

| Field | Type | Description |
|---|---|---|
| `artifact_type` | string (const) | The artifact family name, e.g. `"business-analysis"`. |
| `skill` | string (const) | The owning skill's `skill_id`. |
| `version` | string (semver) | This artifact instance's version — see Artifact Versioning below. |
| `project_id` | string | The project this artifact belongs to. |
| `created_at` | string (ISO 8601) | Timestamp of this emission. |
| `status` | string (enum) | One of `draft`/`in_review`/`approved`/`superseded`. |

A JSON projection missing any of these six fields fails validation and must not be handed off.

## Artifact Validation

An artifact is valid only when all of the following hold:
1. **Schema-valid** — the `.json` projection validates against the owning skill's
   `OUTPUT_SCHEMA.json`.
2. **Parity** — the `.md` and `.json` projections carry identical content; the `.md` is a
   human-readable rendering of the same fields, never a separate narrative with different facts.
3. **Complete tracking fields** — all six fields above are present and correctly valued (e.g.
   `project_id` matches the originating `project-context`, `skill` matches the actual producer).
4. **Self-reviewed** — the producing skill's own `QUALITY_CHECKLIST.md` has been run (see
   `REVIEW_STANDARD.md`).
5. **Audited where required** — for any artifact reaching a Constitution Principle 3 gate, an
   `audit-report` has been run per `AUDIT_STANDARD.md` before the approval package is assembled.

A skill or `orchestrator` that hands off an artifact failing any of these checks has violated this
Standard, independent of whether the artifact's *content* is otherwise good.

## Artifact Versioning

Two distinct versioning concepts apply, and must not be confused:
- **Numbered artifacts** (`change-request-<n>`, `decision-record-<n>`, and this Foundation's own
  `audit-report`/`approval-decision` when scoped per target) — append-only, immutable once
  finalized. A correction is a new numbered instance, never an edit to an existing one.
- **Non-numbered (singleton-per-project) artifacts** (`business-analysis`, `prd`,
  `ux-decision-record`, `ui-specification`, `approval-package`, and similar) — one evolving
  artifact per `project_id`, tracked via the `version` semver field, not a numeric filename suffix.
  See `VERSIONING_STANDARD.md` for the semver rules themselves (patch/minor/major).

A skill's own `ARTIFACT_RULES.md` states, for each artifact it owns, which of these two shapes
applies — this is not left to inference.

## Handoff Requirement

An artifact is never hand-delivered directly from one skill to another. Per every existing
skill's `COLLABORATION_RULES.md` and Constitution Principle 2's single-responsibility boundary, an artifact is
always returned to `orchestrator`, which places it in the project workspace and routes it onward.
See `HANDOFF_STANDARD.md` for the full mechanics.
