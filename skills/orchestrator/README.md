# orchestrator

**AI Product Director** — packaging-level overview for this skill. This file is the "storefront" entry
point when browsing `skills/`; the full, authoritative skill definition is
[`SKILL.md`](SKILL.md) and the 17 supporting files alongside it (unchanged, unmodified by this
packaging layer).

## What This Skill Does

Routes incoming requests, selects the workflow, sequences and assigns skills, tracks project state, manages human approval gates, and resolves conflicts between skills.

## Inputs

- `project-context.md`
- `project-context.json`
- `mvp-plan.md`
- `mvp-plan.json`
- `change-request.md`
- `change-request.json`
- `approval-log.md`
- `approval-log.json`
- `prd.md`
- `prd.json`
- `ui-specification.md`
- `ui-specification.json`

## Outputs

- `workflow-plan.md`
- `workflow-plan.json`
- `task-assignment.md`
- `task-assignment.json`
- `project-status.md`
- `project-status.json`

## Pipeline Position

Next in the default `new-product` pipeline: `project-intake`.
Full dependency graph: [`architecture/skill-dependency-map.md`](../../architecture/skill-dependency-map.md).

## Installing Just This Skill

This skill can be loaded on its own — see
[`docs/installation/install-single-skill.md`](../../docs/installation/install-single-skill.md).
Note that most skills expect specific upstream artifacts (see Inputs above); loading a skill
individually means you supply those inputs yourself rather than relying on `orchestrator` to
route them.

## Full Definition

- [`SKILL.md`](SKILL.md) — entry point: role, mission, workflow, links to every other file
- [`skill-manifest.json`](skill-manifest.json) — machine-readable packaging metadata (this
  README's structured counterpart)
- [`references/`](references/) — pointers into this skill's full contract (identity, mission,
  responsibilities, decision rules, collaboration rules, quality bar)
- [`templates/`](templates/) and [`examples/`](examples/) — ready-to-fill templates and worked
  examples for this skill's output
