# Artifact Rules — design-system-engineer

Specializes the universal Artifact Rule (`skills/_foundation/ARTIFACT_STANDARD.md`) to this
skill's single, bundled artifact.

## Artifact
- Name: `design-system-specification`.
- Shipped as a pair: `.md` (human-readable) and `.json` (machine-readable, validated against
  `OUTPUT_SCHEMA.json`). Both carry identical content.
- Non-numbered (singleton-per-project): exactly one current `design-system-specification` per
  project; supersession, not numbering, tracks history.

## Required tracking fields
Every emission carries: `artifact_type` (`"design-system-specification"`), `skill`
(`"design-system-engineer"`), `version`, `project_id`, `created_at`, `status`
(`draft`/`in_review`/`approved`/`superseded`).

## Sourcing discipline
Every section carries a `source` field resolving to `mandate_source`, `ui_specification`,
`existing_project_analysis`, or `technology_recommendation`. An architecture decision with no
traceable mandate/source is a `QUALITY_CHECKLIST.md` failure — this skill never engineers a system
nobody asked for; see `DECISION_RULES.md`.

## Versioning and Supersession
- First emission: `version: "1.0.0"`, `status: "draft"`.
- On regeneration (revised mandate, revised `ui_specification`, or a `change-request`), increment
  `version` per semver — a change to `token_architecture.tiers`/`component_architecture` shape is
  a major bump; additive platform/theme support is a minor bump; wording corrections are a patch
  bump.

## Handoff
This skill always emits the artifact back to `orchestrator`; it never hands it directly to
`ui-designer`, `design-intelligence-analyzer`, or `technology-advisor`. `orchestrator` routes it
per `COLLABORATION_RULES.md`.

## Naming Discipline
Always reference this artifact as `design-system-specification` in cross-skill communication.
