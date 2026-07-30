# Version — approval-agent

Version: 0.1.0

## Changelog
- **0.1.0** (initial release) — Full authoring of all 17 skill-intelligence files and the
  `templates/`, `examples/`, and `references/` directories for `approval-agent`. Defines the
  Approval Package and Approval Decision artifacts (`approval-package`, `approval-decision`)
  covering package assembly, human decision capture, and decision structuring, consumed by
  `project-lifecycle-manager` and `orchestrator`. Added as an evolution of the existing ten-skill
  roster per `PROJECT_CONSTITUTION.md` principle 8 review; scoped explicitly to avoid overlap with
  `project-lifecycle-manager` (approval-log system of record) and `orchestrator` (gate sequencing).

## Semver policy
- **Patch** (`0.1.x`): wording clarifications, non-breaking documentation fixes, added examples.
- **Minor** (`0.x.0`): additive, backward-compatible changes — new optional fields in either
  `OUTPUT_SCHEMA.json` variant that don't change the required shape.
- **Major** (`x.0.0`): breaking contract change — any removal/rename of a required field, a change
  to either artifact's name, or a change to the four canonical decision outcomes
  (`approved`/`approved_with_conditions`/`rejected`/`deferred`). A major bump requires coordinating
  with `project-lifecycle-manager` and `orchestrator`, its downstream consumers.
