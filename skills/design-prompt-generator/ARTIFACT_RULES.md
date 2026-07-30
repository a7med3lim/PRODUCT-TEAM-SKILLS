# Artifact Rules — design-prompt-generator

Specializes the universal Artifact Rule (`skills/_foundation/ARTIFACT_STANDARD.md`) to this
skill's single artifact.

## Artifact
- Name: `design-generation-prompt`.
- Shipped as a pair: `design-generation-prompt.md` (human-readable, for `ui-designer`/human
  review) and `design-generation-prompt.json` (machine-readable, validated against
  `OUTPUT_SCHEMA.json`).
- Both projections carry identical content — the `.md` is a readable rendering of the same fields
  defined in `OUTPUT_SCHEMA.json`, not a separate narrative.
- Non-numbered (singleton-per-project): exactly one current `design-generation-prompt` per project
  at a time; supersession, not numbering, tracks history — same pattern as `ui-specification`.

## Required tracking fields (JSON projection)
Every emission carries: `artifact_type` (`"design-generation-prompt"`), `skill`
(`"design-prompt-generator"`), `version` (semver, starting `"1.0.0"`), `project_id` (matches the
source `ui-specification`'s `project_id`), `created_at` (ISO 8601), `status`
(`draft`/`in_review`/`approved`/`superseded`).

## Sourcing Discipline
Every `prompt_directives` entry must carry a non-empty `source` field pointing back into
`ui_specification` (or, when used, `design_intelligence_report`) — the same discipline
`skills/ui-designer/ARTIFACT_RULES.md` already applies to `design_tokens`/`component_mapping`
sourcing. A directive with no traceable source is a `QUALITY_CHECKLIST.md` failure — this skill
never invents an execution instruction; see `DECISION_RULES.md`.

## Versioning and Supersession
- First emission for a project: `version: "1.0.0"`, `status: "draft"`.
- On `orchestrator` routing to review (as part of, or ahead of, the Figma Hand-Off package's own
  review): `status: "in_review"`.
- On acceptance: `status: "approved"`.
- On regeneration (source `ui-specification` revised via `change-request`, or a corrected source
  mapping following a producer dispute): increment `version` per semver (see `VERSION.md`) — a
  `mode` change or a directive removal is a major bump; additive directives/engine adaptations are
  a minor bump; phrasing-only corrections are a patch bump. Mark the prior `approved` version
  `status: "superseded"` only once the new version reaches `approved`.
- Exactly one `status: "approved"` `design-generation-prompt` exists per project at any time.

## Handoff
- This skill always emits the artifact pair back to `orchestrator`; it never writes directly into
  `ui-designer`'s working context or an external design tool.
- `orchestrator` is responsible for routing `design-generation-prompt` to `ui-designer`, which
  places its content into the Figma Hand-Off package's `00-ai-design-instructions` stage — this
  does not change `ui-designer`'s existing ownership of that package, per
  `docs/design-prompt-generator-impact-report.md`'s Section 2 ownership-conflict resolution.

## Naming Discipline
Always reference this artifact as `design-generation-prompt` in cross-skill communication — never
"AI prompt," "Figma prompt," or "design brief" — so `orchestrator` and downstream tooling can match
it unambiguously against the artifact registry.
