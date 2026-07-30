# audit-agent

**Audit Agent** — packaging-level overview for this skill. This file is the "storefront" entry
point when browsing `skills/`; the full, authoritative skill definition is
[`SKILL.md`](SKILL.md) and the 17 supporting files alongside it (unchanged, unmodified by this
packaging layer).

## What This Skill Does
Runs an independent, evidence-cited audit of any one artifact against its own producing skill's
`REVIEW_CRITERIA.md`/`QUALITY_CHECKLIST.md`, plus structural, traceability, and ownership-boundary
checks — advisory only, never a binding approve/reject.

## Inputs
- The target artifact's `.md` + `.json` pair (any skill, any artifact type)
- The target skill's `REVIEW_CRITERIA.md`, `QUALITY_CHECKLIST.md`, `OUTPUT_SCHEMA.json`,
  `RESPONSIBILITIES.md`

## Outputs
- `audit-report.md`
- `audit-report.json`

## Pipeline Position
Cross-cutting — not fixed to one point in the Product → UX → UI → Handoff chain. `orchestrator`
invokes it on any artifact, typically just before that artifact reaches a human approval gate.
Full dependency graph: [`architecture/skill-dependency-map.md`](../../architecture/skill-dependency-map.md)
(not yet updated to include this skill — see this skill's `VERSION.md` changelog).

## Installing Just This Skill
This skill can be loaded on its own — see
[`docs/installation/install-single-skill.md`](../../docs/installation/install-single-skill.md).
Note that it expects the target skill's own contract files as input (see Inputs above); loading it
individually means you supply those yourself rather than relying on `orchestrator` to route them.

## Full Definition
- [`SKILL.md`](SKILL.md) — entry point: role, mission, workflow, links to every other file
- [`skill-manifest.json`](skill-manifest.json) — machine-readable packaging metadata (this
  README's structured counterpart)
- [`references/`](references/) — pointers into this skill's full contract
- [`templates/`](templates/) and [`examples/`](examples/) — ready-to-fill templates and worked
  examples for this skill's output
