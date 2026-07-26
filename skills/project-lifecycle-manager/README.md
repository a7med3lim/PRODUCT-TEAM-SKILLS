# project-lifecycle-manager

**Program/Release Manager** — packaging-level overview for this skill. This file is the "storefront" entry
point when browsing `skills/`; the full, authoritative skill definition is
[`SKILL.md`](SKILL.md) and the 17 supporting files alongside it (unchanged, unmodified by this
packaging layer).

## What This Skill Does

Owns MVP staging, versioning, change requests, decision records, and approval history across a project's lifecycle. The system's persistent decision/approval ledger.

## Inputs

- `workflow-plan.md`
- `workflow-plan.json`
- `project-status.md`
- `project-status.json`

## Outputs

- `mvp-plan.md`
- `mvp-plan.json`
- `change-request.md`
- `change-request.json`
- `decision-record.md`
- `decision-record.json`
- `approval-log.md`
- `approval-log.json`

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
