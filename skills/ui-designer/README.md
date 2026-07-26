# ui-designer

**UI Designer** — packaging-level overview for this skill. This file is the "storefront" entry
point when browsing `skills/`; the full, authoritative skill definition is
[`SKILL.md`](SKILL.md) and the 17 supporting files alongside it (unchanged, unmodified by this
packaging layer).

## What This Skill Does

Owns visual direction, component mapping, screen specifications, design tokens, and UI rules. Produces the Figma Hand-Off package.

## Inputs

- `project-context.md`
- `project-context.json`
- `change-request.md`
- `change-request.json`
- `design-intelligence-report.md`
- `design-intelligence-report.json`
- `technology-recommendation.md`
- `technology-recommendation.json`
- `prd.md`
- `prd.json`
- `ux-decision-record.md`
- `ux-decision-record.json`

## Outputs

- `ui-specification.md`
- `ui-specification.json`
- `figma-hand-off/ (00-08 stage folders)`

## Pipeline Position

Cross-cutting / terminal — see `SKILL.md` and `COLLABORATION_RULES.md` for its actual invocation pattern, which isn't a single linear "next skill."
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
