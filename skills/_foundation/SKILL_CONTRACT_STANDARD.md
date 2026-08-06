# Skill Contract Standard v1.0

Defines the JSON contract every Skill must provide as `skill-manifest.json` — the machine-readable
counterpart to the Markdown files described in `SKILL_FILE_STANDARD.md`. A host AI tool,
`orchestrator`, or `skills/index.json` reads this file to discover a skill's shape without parsing
its prose.

The full machine-checkable schema lives alongside this document at
[`skill-contract.schema.json`](skill-contract.schema.json).

## Required Fields

| Field | Type | Description |
|---|---|---|
| `skill_id` | string | Canonical, lowercase-hyphenated identifier — matches the skill's directory name under `skills/` exactly (e.g. `"business-analyst"`). |
| `name` | string | Human-readable role title (e.g. `"Business Analyst"`). |
| `version` | string | Semver string for this skill's own contract, per `VERSIONING_STANDARD.md`. |
| `mission` | string | One-sentence statement of why this role exists and what it's accountable for — a compressed pointer to `MISSION.md`, not a restatement of it in full. |
| `responsibilities` | array of strings | The skill's owned dimensions, matching `RESPONSIBILITIES.md` "In scope" — short noun phrases, not sentences. |
| `non_responsibilities` | array of strings | Explicit ownership pointers to adjacent skills, matching `RESPONSIBILITIES.md` "Out of scope" — each entry reads as `"<concern> -> owned by <skill-id>"` so the boundary is machine-checkable, not just asserted in prose. |
| `inputs` | array of strings | Artifact file names this skill consumes (e.g. `["project-context.md", "project-context.json"]`), matching `INPUT_CONTRACT.md`. |
| `outputs` | array of strings | Artifact file names this skill produces, matching `OUTPUT_CONTRACT.md`. |
| `artifacts` | array of strings | The artifact *family* name(s) this skill owns (e.g. `["business-analysis"]`) — must match an entry in `artifacts/registry/artifact-registry.json`. |
| `dependencies` | array of strings | Upstream skill name(s) this skill's `task_assignment` requires to have already run (e.g. `["project-intake"]`) — matches `COLLABORATION_RULES.md` "Upstream inputs." |
| `quality_checks` | array of strings | Filenames of this skill's own review documents, e.g. `["REVIEW_CRITERIA.md", "QUALITY_CHECKLIST.md"]`, resolved relative to `skills/<skill_id>/`. |
| `handoff_targets` | array of strings | Downstream skill name(s) this skill's output is routed to (e.g. `["product-manager", "ux-researcher"]`) — matches `COLLABORATION_RULES.md` "Downstream consumers." |
| `approval_required` | boolean | `true` if this skill's primary artifact is a Constitution Principle 3 human-approval gate (`prd`, `ux-decision-record`, `ui-specification`, or a workflow-specific gate); `false` for internal/advisory artifacts (e.g. `technology-recommendation`, `audit-report`). |

**Amendment note (Skill Contract Migration v1.0):** `quality_checks` was originally drafted here as
an object (`{"review_criteria": ..., "quality_checklist": ...}`). During the migration pass that
brought all twelve existing skills onto this contract (see
`docs/reports/SKILL-CONTRACT-MIGRATION-REPORT.md`), it was changed to an array of filenames — simpler to
populate consistently across twelve manifests and equally sufficient, since the containing
directory (`skills/<skill_id>/`) is always implicit. `skill-contract.schema.json` reflects the
array form; this is the authoritative shape going forward.

## Compatibility With Existing `skill-manifest.json` Files — Additive, Not a Rename

The twelve skills in this repository (`orchestrator` through `approval-agent`) originally shipped
manifests written against an earlier, narrower shape: `name` (used as the id), `role`,
`description`, `inputs`, `outputs`, `next_skills`, `compatible_agents`, `references`. The Skill
Contract Migration (see `docs/reports/SKILL-CONTRACT-MIGRATION-REPORT.md`) upgraded every one of them —
but **additively**: every legacy field was kept, byte-for-byte, and every v1.0 field was added
alongside it in the same file. No legacy field was renamed or removed, per the migration's
explicit compatibility rule. The conceptual correspondence between old and new fields (useful for
understanding *why* a v1.0 field has the value it does, not a statement that the old field was
replaced) is:

| Existing field (kept, unchanged) | Conceptually corresponds to new field | Notes |
|---|---|---|
| `name` | `skill_id` | Existing `name` values are already lowercase-hyphenated ids — same value, new field name, old field also retained. |
| `role` | `name` (v1.0's `name`, not the legacy one) | Existing `role` is already the human-readable title; v1.0's `name` field carries this same value. Note `name` means something different in each shape — legacy `name` is an id, v1.0 `name` is a title. Both coexist in the migrated file; read `skill_id` for the id. |
| `description` | `mission` | Existing `description` is already a one-sentence mandate; `mission` carries the same value. |
| `inputs` / `outputs` | `inputs` / `outputs` | Same field name and value in both shapes — not duplicated, shared. |
| `next_skills` | `handoff_targets` | Related but not always identical in value — `next_skills` in several existing manifests encodes "next skill in the default workflow sequence," while `handoff_targets` encodes "actual consumer(s) of this skill's artifact per its own `COLLABORATION_RULES.md`/the artifact registry." Where these differ, the migration report documents the specific case rather than silently reconciling them. |
| `compatible_agents` | (no v1.0 equivalent) | Retained as-is; still useful, not superseded. |
| `references` | (partially covered by `quality_checks` + fixed file layout) | Retained as-is; still useful for direct path lookups. |

`approval_required`, `artifacts`, `dependencies`, `quality_checks`, and `non_responsibilities` had
no legacy equivalent at all — they are pure additions, populated from each skill's own
`RESPONSIBILITIES.md`, `COLLABORATION_RULES.md`, `ARTIFACT_RULES.md`, and the workflow-map's
`human_approval_points`.

## Every Skill Now Ships Both Forms

Following the migration, every one of the twelve existing `skill-manifest.json` files carries both
the legacy field set and the v1.0 field set in the same JSON object — this is the intended
steady state, not a transitional one. A skill built fresh against this Foundation from here forward
should populate both: the legacy fields for tooling that still expects them, and the v1.0 fields as
the primary, more complete contract.

## Validation Rule

Every `skill-manifest.json` must validate against `skill-contract.schema.json`. A skill whose
manifest fails validation is not considered complete, regardless of how thorough its Markdown
files are — the Contract JSON is not optional paperwork, it is the machine-readable half of the
same contract (`SKILL_STANDARD.md`, "Definition of Skill").
