# project-delivery-generator

**Project Delivery Generator** — packaging-level overview for this skill. This file is the
"storefront" entry point when browsing `skills/`; the full, authoritative skill definition is
[`SKILL.md`](SKILL.md) and the 19 supporting files alongside it (unchanged, unmodified by this
packaging layer).

## What This Skill Does
Compiles already-approved artifacts (`business-analysis`, `prd`, `ux-research-package`,
`ux-decision-record`, `ui-specification`, `design-generation-prompt`, `figma-hand-off-package`,
`decision-record-<n>`, `approval-log`) into one human-facing `project-delivery-package`, with a
required Version Manifest and full source traceability. Never originates a new requirement,
decision, or approval outcome.

## Inputs
- Up to nine source artifacts (all optional individually, but at least one is required — see
  `INPUT_CONTRACT.md`)
- `mvp-plan.md` / `.json` (optional, for delivery-scope context)

## Outputs
- `project-delivery-package.md`
- `project-delivery-package.json`

## Pipeline Position
After a workflow's terminal artifact is ready and approved — see
[`docs/reports/project-delivery-generator-implementation-report.md`](../../docs/reports/project-delivery-generator-implementation-report.md)
for the specific workflows wired in this phase.

## Installing Just This Skill
This skill can be loaded on its own — see
[`docs/installation/install-single-skill.md`](../../docs/installation/install-single-skill.md).
Note that it expects already-approved source artifacts as input; loading it individually means you
supply those yourself rather than relying on `orchestrator` to route them.

## Full Definition
- [`SKILL.md`](SKILL.md) — entry point: role, mission, workflow, links to every other file
- [`skill-manifest.json`](skill-manifest.json) — machine-readable packaging metadata (this
  README's structured counterpart)
- [`references/`](references/) — pointers into this skill's full contract
- [`templates/`](templates/) and [`examples/`](examples/) — ready-to-fill templates and worked
  examples for this skill's output
