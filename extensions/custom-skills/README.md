# Custom Skills

## Purpose

A sanctioned place for contributors to add new professional roles to the AI Product Team beyond
the skills already in `skills/`, without modifying core skill files.

## How Contributors Add Extensions

1. Create a folder here named after the new skill (see Naming Convention below).
2. Mirror the exact file structure used by every core skill (see any folder under `skills/` or
   §7 of the Phase 2 conventions): `SKILL.md`, `IDENTITY.md`, `MISSION.md`,
   `RESPONSIBILITIES.md`, `CAPABILITIES.md`, `WORKFLOW.md`, `THINKING_FRAMEWORK.md`,
   `DECISION_RULES.md`, `COLLABORATION_RULES.md`, `INPUT_CONTRACT.md`, `INPUT_SCHEMA.json`,
   `OUTPUT_CONTRACT.md`, `OUTPUT_SCHEMA.json`, `REVIEW_CRITERIA.md`, `QUALITY_CHECKLIST.md`,
   `MEMORY_RULES.md`, `ARTIFACT_RULES.md`, `VERSION.md`, plus `templates/` and `examples/`.
3. Register every new artifact the skill produces in `artifacts/registry/artifact-registry.md`
   and `.json`.
4. If the skill participates in an existing workflow, document that in the relevant
   `workflows/<id>/WORKFLOW.md`; if it warrants a new workflow, add it under
   `extensions/custom-workflows/` (not `workflows/`, until the proposal is accepted upstream —
   see Rules).
5. Open a proposal per `PROJECT_CONSTITUTION.md` principle 8 before the skill is treated as
   available to `orchestrator` by default.

## Rules

- A custom skill must have a single, clearly bounded responsibility — it may not duplicate or
  overlap a core skill's ownership (`RESPONSIBILITIES.md` must state what it explicitly does
  NOT own, with pointers to the owning skill where relevant).
- A custom skill may not rename, wrap, or shadow a core skill.
- A custom skill must declare which core artifacts it consumes and which new artifacts it
  produces — no undeclared reads of another skill's output.
- `orchestrator` does not auto-discover custom skills; a workflow must explicitly reference them
  before they are invoked.
- Core skill files (`skills/`) are never modified to accommodate a custom skill.

## Naming Convention

`kebab-case`, role-descriptive, no version suffix in the folder name (versioning lives in
`VERSION.md`). Example: `skills/qa-engineer/` → `extensions/custom-skills/qa-engineer/`.
