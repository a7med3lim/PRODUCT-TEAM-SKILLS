# Version — orchestrator

**Version:** 0.2.0

## Changelog

- **0.2.0** (Phase 3.4.1 — Orchestrator Contract Alignment): Added `constitution-check` as a
  fourth owned artifact family in `OUTPUT_CONTRACT.md`, `OUTPUT_SCHEMA.json`, `ARTIFACT_RULES.md`,
  and `skill-manifest.json` (`artifacts`, `outputs`, and new `artifact_governance` fields).
  Contract-only: no existing field was removed or renamed, and `WORKFLOW.md`/`DECISION_RULES.md`
  (execution logic) are unchanged — this skill does not yet actually perform the Constitution
  Check or emit this artifact in practice. Minor per the semver policy below (additive,
  backward-compatible). See `docs/reports/orchestrator-migration-impact-report.md` for the deferred
  execution-logic work this sets up, and `docs/reports/orchestrator-contract-phase3.4.1-report.md` for
  this change's own record.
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
