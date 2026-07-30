# Version — audit-agent

Version: 0.1.0

## Changelog
- **0.1.0** (initial release) — Full authoring of all 17 skill-intelligence files and the
  `templates/`, `examples/`, and `references/` directories for `audit-agent`. Defines the Audit
  Report Artifact (`audit-report`) covering independent criterion audit, structural conformance,
  traceability, and ownership-boundary checks, consumed by `orchestrator` and `approval-agent`.
  Added as an evolution of the existing ten-skill roster per `PROJECT_CONSTITUTION.md` principle 8
  review; scoped explicitly to avoid overlap with `design-intelligence-analyzer` (design-system
  content audit) and `project-lifecycle-manager` (approval/version system of record).

## Semver policy
- **Patch** (`0.1.x`): wording clarifications, non-breaking documentation fixes, added examples.
- **Minor** (`0.x.0`): additive, backward-compatible changes — new optional fields in
  `OUTPUT_SCHEMA.json`/`INPUT_SCHEMA.json`, new check types that don't change the artifact
  contract's required shape.
- **Major** (`x.0.0`): breaking contract change — any removal/rename of a required field in
  `INPUT_SCHEMA.json` or `OUTPUT_SCHEMA.json`, a change to the artifact name, or a change to the
  four owned dimensions (Independent Criterion Audit, Structural Conformance, Traceability,
  Ownership-Boundary). A major bump requires coordinating with `orchestrator` and
  `approval-agent`, its downstream consumers.
