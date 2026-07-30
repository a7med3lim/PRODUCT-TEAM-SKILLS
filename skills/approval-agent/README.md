# approval-agent

**Approval Agent** — packaging-level overview for this skill. This file is the "storefront" entry
point when browsing `skills/`; the full, authoritative skill definition is
[`SKILL.md`](SKILL.md) and the 17 supporting files alongside it (unchanged, unmodified by this
packaging layer).

## What This Skill Does
Facilitates every human-in-the-loop approval gate: assembles a neutral approval package, presents
the fixed approve/condition/reject/defer vocabulary, and structures the human's actual reply into
a clean decision — never approving anything itself.

## Inputs
- The target artifact's `.md` + `.json` pair, at a documented workflow gate
- Optionally: prior artifact version, an `audit-report` from `audit-agent`, prior decision records
- The human's raw response (second call only)

## Outputs
- `approval-package.md` / `.json`
- `approval-decision.md` / `.json`

## Pipeline Position
Cross-cutting — invoked by `orchestrator` at every documented human approval gate (after `prd`,
after `ux-decision-record`, after `ui-specification`, and workflow-specific gates), not fixed to
one point in the Product → UX → UI → Handoff chain. Full dependency graph:
[`architecture/skill-dependency-map.md`](../../architecture/skill-dependency-map.md) (not yet
updated to include this skill — see this skill's `VERSION.md` changelog).

## Installing Just This Skill
This skill can be loaded on its own — see
[`docs/installation/install-single-skill.md`](../../docs/installation/install-single-skill.md).
Note that it expects a target artifact and a documented gate name as input; loading it
individually means you supply those yourself rather than relying on `orchestrator` to route them.

## Full Definition
- [`SKILL.md`](SKILL.md) — entry point: role, mission, workflow, links to every other file
- [`skill-manifest.json`](skill-manifest.json) — machine-readable packaging metadata (this
  README's structured counterpart)
- [`references/`](references/) — pointers into this skill's full contract
- [`templates/`](templates/) and [`examples/`](examples/) — ready-to-fill templates and worked
  examples for this skill's output
