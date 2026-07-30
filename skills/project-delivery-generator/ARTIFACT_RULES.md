# Artifact Rules — project-delivery-generator

Specializes the universal Artifact Rule (`skills/_foundation/ARTIFACT_STANDARD.md`) to this
skill's single artifact.

## Artifact
- Name: `project-delivery-package`.
- Shipped as a pair: `project-delivery-package.md` (human-readable, for `human` review) and
  `project-delivery-package.json` (machine-readable, validated against `OUTPUT_SCHEMA.json`).
- Both projections carry identical content — the `.md` is a readable rendering of the same fields
  defined in `OUTPUT_SCHEMA.json`, not a separate narrative.
- Non-numbered, singleton-current per delivery scope: exactly one current
  `project-delivery-package` per project (or, where delivery is scoped to a specific `mvp-plan`
  stage, per project + stage combination) at a time; supersession, not numbering, tracks history —
  same pattern as `ui-specification`/`design-generation-prompt`.

## Required tracking fields (JSON projection)
Every emission carries: `artifact_type` (`"project-delivery-package"`), `skill`
(`"project-delivery-generator"`), `version` (semver, starting `"1.0.0"`), `project_id`,
`created_at` (ISO 8601), `status` (`draft`/`in_review`/`approved`/`superseded`).

## Sourcing Discipline
Every `executive_summary.statements` entry, and every other section's content, must carry a
non-empty `source_ref` field pointing back into the specific source artifact and version it
restates — the same discipline `ui-designer` and `design-prompt-generator` already apply to their
own output. A statement with no traceable source is a `QUALITY_CHECKLIST.md` failure — this skill
never invents content; see `DECISION_RULES.md`.

## Version Manifest and Delivery Scope
- Every emission's `version_manifest` field records the exact `version`/`status` of every source
  artifact actually packaged — this is the mechanism that makes two delivery-package versions
  diffable against each other, and is required, not optional.
- `delivery_scope.mvp_stage_ref` anchors a delivery package to a specific `mvp-plan` stage where
  one applies, so MVP 1's delivery package and MVP 2's delivery package are two distinct,
  separately-versioned artifacts rather than one document silently overwritten as the project
  progresses.

## Versioning and Supersession
- First emission for a project/stage: `version: "1.0.0"`, `status: "draft"`.
- On self-review completion: `status` may progress per `orchestrator`'s tracking, but this artifact
  does not enter `in_review` awaiting a human approval gate the way a Section 8 artifact does,
  since `approval_required: false` — it does pass through `audit_agent_review`
  (`audit_required: true`) before being considered final.
- On regeneration (a source artifact revised via `change-request`, or a corrected source mapping
  following a producer dispute): increment `version` per semver (see `VERSION.md`) — a
  section removal or a `completeness` state change is a major bump; additive sections/claims are a
  minor bump; wording-only corrections are a patch bump. Mark the prior version `status:
  "superseded"` only once the new version is finalized.
- Exactly one non-`superseded` `project-delivery-package` exists per project (or project + MVP
  stage) at any time.
- **Rollback**: designating a prior version as the current reference again is a
  `project-lifecycle-manager` system-of-record action, not a `project-delivery-generator` action —
  this skill only ever emits forward; it does not edit or resurrect a prior version in place.

## Handoff
- This skill always emits the artifact pair back to `orchestrator`; it never writes directly into
  `human`-facing distribution channels or `project-lifecycle-manager`'s working context.
- `orchestrator` is responsible for routing `project-delivery-package` to `audit-agent` (per its
  `audit_required: true`) and, once cleared, to `project-lifecycle-manager` for recording.

## Naming Discipline
Always reference this artifact as `project-delivery-package` in cross-skill communication — never
"delivery doc," "final package," or "handoff summary" — so `orchestrator` and downstream tooling
can match it unambiguously against the artifact registry.
