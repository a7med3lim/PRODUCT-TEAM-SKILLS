# ux-architect

**UX Architect** — packaging-level overview for this skill. This file is the "storefront" entry
point when browsing `skills/`; the full, authoritative skill definition is
[`SKILL.md`](SKILL.md) and the 17 supporting files alongside it (unchanged, unmodified by this
packaging layer).

## What This Skill Does

Owns information architecture, user flows, navigation, screen inventory, and UX rules. Authors the UX Decision Record.

## Inputs

- `project-context.md`
- `project-context.json`
- `change-request.md`
- `change-request.json`
- `design-intelligence-report.md`
- `design-intelligence-report.json`
- `prd.md`
- `prd.json`
- `ux-research-package.md`
- `ux-research-package.json`

## Outputs

- `ux-decision-record.md`
- `ux-decision-record.json`

## Pipeline Position

Next in the default `new-product` pipeline: `ui-designer`.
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
