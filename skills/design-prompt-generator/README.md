# design-prompt-generator

**Design Prompt Generator** — packaging-level overview for this skill. This file is the
"storefront" entry point when browsing `skills/`; the full, authoritative skill definition is
[`SKILL.md`](SKILL.md) and the 19 supporting files alongside it (unchanged, unmodified by this
packaging layer).

## What This Skill Does
Transforms an approved `ui-specification` (plus optional `design-intelligence-report`,
`ux-decision-record`, `technology-recommendation` context) into a structured, execution-ready
`design-generation-prompt` for AI design-generation tools — selecting exactly one of three modes
(reuse an existing system, create a new foundation, extend an existing system with gaps), with
every directive traceable to its upstream source.

## Inputs
- `project-context.md` / `.json` (required)
- `ui-specification.md` / `.json` (required, must be `status: approved`)
- `ux-decision-record.md` / `.json` (optional)
- `design-intelligence-report.md` / `.json` (optional)
- `technology-recommendation.md` / `.json` (optional)

## Outputs
- `design-generation-prompt.md`
- `design-generation-prompt.json`

## Pipeline Position
After `ui-designer`'s `ui-specification` reaches `status: approved`, ahead of the Figma Hand-Off
package's `00-ai-design-instructions` stage. See
[`docs/reports/design-prompt-generator-workflow-impact.md`](../../docs/reports/design-prompt-generator-workflow-impact.md)
for the recommended placement — not yet wired into any `workflow.json` as of this skill's initial
release (see this skill's `VERSION.md` changelog).

## Installing Just This Skill
This skill can be loaded on its own — see
[`docs/installation/install-single-skill.md`](../../docs/installation/install-single-skill.md).
Note that it expects an *approved* `ui-specification` as input; loading it individually means you
supply that (and any optional context) yourself rather than relying on `orchestrator` to route it.

## Full Definition
- [`SKILL.md`](SKILL.md) — entry point: role, mission, workflow, links to every other file
- [`skill-manifest.json`](skill-manifest.json) — machine-readable packaging metadata (this
  README's structured counterpart)
- [`references/`](references/) — pointers into this skill's full contract
- [`templates/`](templates/) and [`examples/`](examples/) — ready-to-fill templates and worked
  examples for this skill's output
