# product-manager

**Product Manager** — packaging-level overview for this skill. This file is the "storefront" entry
point when browsing `skills/`; the full, authoritative skill definition is
[`SKILL.md`](SKILL.md) and the 17 supporting files alongside it (unchanged, unmodified by this
packaging layer).

## What This Skill Does

Owns product strategy, MVP 1-4 definition, feature prioritization, user stories, and acceptance criteria. Authors the PRD.

## Inputs

- `project-context.md`
- `project-context.json`
- `mvp-plan.md`
- `mvp-plan.json`
- `change-request.md`
- `change-request.json`
- `design-intelligence-report.md`
- `design-intelligence-report.json`
- `technology-recommendation.md`
- `technology-recommendation.json`
- `business-analysis.md`
- `business-analysis.json`

## Outputs

- `prd.md`
- `prd.json`

## Pipeline Position

Next in the default `new-product` pipeline: `ux-researcher`.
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
