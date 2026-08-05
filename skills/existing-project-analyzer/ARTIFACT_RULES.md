# Artifact Rules — existing-project-analyzer

Specializes the universal Artifact Rule (`skills/_foundation/ARTIFACT_STANDARD.md`) to this
skill's single, bundled artifact.

## Artifact
- Name: `existing-project-analysis`.
- Shipped as a pair: `existing-project-analysis.md` (human-readable) and `.json`
  (machine-readable, validated against `OUTPUT_SCHEMA.json`). Both carry identical content.
- Non-numbered (singleton-per-project): exactly one current `existing-project-analysis` per
  project; supersession, not numbering, tracks history.

## Required tracking fields
Every emission carries: `artifact_type` (`"existing-project-analysis"`), `skill`
(`"existing-project-analyzer"`), `version`, `project_id`, `created_at`, `status`
(`draft`/`in_review`/`approved`/`superseded`).

## Sourcing discipline
Every entry in every section (`gap_analysis`, `technical_analysis`, `ux_audit`, `ui_audit`,
`dependency_map`) carries a non-empty `source` resolving to supplied `existing_system_material`
(or, when used, `business_analysis`/`design_intelligence_report`). An entry with no traceable
source is a `QUALITY_CHECKLIST.md` failure — this skill never invents a finding about a system it
cannot see; see `DECISION_RULES.md`.

## Versioning and Supersession
- First emission: `version: "1.0.0"`, `status: "draft"`.
- On regeneration (new `existing_system_material` supplied, or a `change-request`), increment
  `version` per semver — new sections/findings are a minor bump, corrections are a patch bump, a
  change to `system_category` is a major bump. Mark the prior `approved` version `superseded` only
  once the new version reaches `approved`.

## Handoff
This skill always emits the artifact back to `orchestrator`; it never hands it directly to
`business-analyst`, `design-intelligence-analyzer`, `technology-advisor`, `ux-architect`,
`ui-designer`, or `design-system-engineer`. `orchestrator` routes it to whichever of those skills
runs next, per `COLLABORATION_RULES.md`.

## Naming Discipline
Always reference this artifact as `existing-project-analysis` in cross-skill communication.
