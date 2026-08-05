# Custom Workflows

## Purpose

A sanctioned place for contributors to define new named execution paths through the skill
roster (core or core+custom) beyond the 11 workflows in `workflows/`, without modifying the core
workflow registry.

## How Contributors Add Extensions

1. Create a folder here named after the new workflow (see Naming Convention below).
2. Mirror the structure used by every core workflow: `WORKFLOW.md` + `workflow.json`, covering
   Purpose, When to Use, Required Inputs, Skills Involved, Execution Order, Human Approval
   Points, and Generated Artifacts (see any folder under `workflows/` for the exact shape).
3. Reference only skills that already exist in `skills/` or in an accepted
   `extensions/custom-skills/` folder — a workflow cannot invoke a skill that isn't real.
4. Every artifact the workflow produces must already be registered in
   `artifacts/registry/artifact-registry.md`; if it introduces a new artifact, register that
   first via the producing skill's own extension entry.
5. Open a proposal per `PROJECT_CONSTITUTION.md` principle 8 before `orchestrator` treats the
   workflow as selectable by default.

## Rules

- A custom workflow must declare a precondition if it depends on an artifact already existing
  (mirroring `ui-only`/`figma-handoff`'s pattern) — `orchestrator` must be able to check the
  precondition and fall back safely if it's unmet.
- A custom workflow must preserve the human approval points required by
  `PROJECT_CONSTITUTION.md` principle 2 for any artifact it produces that also appears in a core
  workflow (e.g. a workflow that produces `ui-specification` still requires the human approval
  gate after it).
- A custom workflow may not bypass `project-lifecycle-manager` for versioning/approval tracking.
- Core workflow files (`workflows/`) are never modified to accommodate a custom workflow.

## Naming Convention

`kebab-case`, matching the `workflow_id` used inside its own `workflow.json`. Example:
`extensions/custom-workflows/accessibility-audit-only/`.
