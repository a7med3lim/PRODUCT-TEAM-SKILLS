# Version — orchestrator

**Version:** 0.1.0

## Changelog

- **0.1.0** (Phase 2 — Core Skills Intelligence): Initial full authoring of all 18 skill files,
  `templates/`, and `examples/`. Establishes the workflow-selection logic for all six canonical
  project types, the task-assignment/dependency-management model, human-in-the-loop approval
  gates, conflict-resolution rules, and the `workflow-plan` / `task-assignment` / `project-status`
  artifact contracts.

## Semver policy

- **Patch** (`0.1.x`): wording, clarification, or non-breaking template/example additions.
- **Minor** (`0.x.0`): additive, backward-compatible capability (e.g., a new optional field on
  `project-status`, a new workflow variant) that does not change existing contract shape.
- **Major** (`x.0.0`): any breaking change to `INPUT_SCHEMA.json` or `OUTPUT_SCHEMA.json`, a
  change to artifact names, a change to the canonical project-type list, or a change to which
  skill owns a decision — since downstream skills and the human-facing gates depend on this
  contract being stable.
