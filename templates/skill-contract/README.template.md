# {{skill-name}}

**{{Role Title}}** — packaging-level overview for this skill. This file is the "storefront" entry
point when browsing `skills/`; the full, authoritative skill definition is
[`SKILL.md`](SKILL.md) and the 17 supporting files alongside it (unchanged, unmodified by this
packaging layer).

## What This Skill Does
{{One-sentence description — same as skill-manifest.json's "description" field.}}

## Inputs
- `{{upstream-artifact}}.md`
- `{{upstream-artifact}}.json`

## Outputs
- `{{primary-artifact-name}}.md`
- `{{primary-artifact-name}}.json`

## Pipeline Position
{{Where this skill sits — what runs before it, what runs after it.}} Full dependency graph:
[`architecture/skill-dependency-map.md`](../../architecture/skill-dependency-map.md).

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
- [`references/`](references/) — pointers into this skill's full contract
- [`templates/`](templates/) and [`examples/`](examples/) — ready-to-fill templates and worked
  examples for this skill's output
