# Artifact Rules — prompt-engineer

Specializes the universal Artifact Rule (`skills/_foundation/ARTIFACT_STANDARD.md`) to this
skill's single, bundled artifact.

## Artifact
- Name: `ai-prompt-engineering-package`.
- Shipped as a pair: `.md` (human-readable) and `.json` (machine-readable, validated against
  `OUTPUT_SCHEMA.json`). Both carry identical content.
- Numbered per AI feature: a project with multiple `prd` features requiring an LLM/AI capability
  produces one `ai-prompt-engineering-package` per feature (`source_feature_ref` distinguishes
  them) — not one package trying to cover every AI feature at once.

## Required tracking fields
Every emission carries: `artifact_type` (`"ai-prompt-engineering-package"`), `skill`
(`"prompt-engineer"`), `version`, `project_id`, `created_at`, `status`
(`draft`/`in_review`/`approved`/`superseded`), plus `source_feature_ref`.

## Sourcing discipline
Every prompt-content field (`system_prompt`, `developer_prompt`, `user_prompt`, `few_shot_examples`,
`role_prompts`) carries a `source`/`rationale` grounding it in `prd`'s feature description and,
when supplied, `brand_guidelines`/UX copy constraints. A field with no traceable grounding and no
`assumption` marker is a `QUALITY_CHECKLIST.md` failure.

## Versioning and Supersession
- First emission per feature: `version: "1.0.0"`, `status: "draft"`.
- On regeneration (revised `prd` feature, new `technology_recommendation`, or a `change-request`),
  increment `version` per semver — a target-model change is a major bump; new prompt sections
  (e.g. adding `tool_calling_prompt`) are a minor bump; wording corrections are a patch bump.

## Handoff
This skill always emits the artifact back to `orchestrator`; it never hands it directly to any
downstream engineering process. `orchestrator` routes it per `COLLABORATION_RULES.md`.

## Naming Discipline
Always reference this artifact as `ai-prompt-engineering-package` — never "prompt," "design
prompt" (that is `design-prompt-generator`'s exclusive terminology), or "AI config."
