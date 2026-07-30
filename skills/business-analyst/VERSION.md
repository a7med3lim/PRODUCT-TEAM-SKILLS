# Version — business-analyst

Version: 0.1.1

## Changelog
- **0.1.1** — Wording clarification only, no contract change: added explicit "Out of scope"
  pointers to the newly added `audit-agent` (independent artifact-quality audit) and
  `approval-agent` (human approval gate facilitation) in `RESPONSIBILITIES.md`, and updated
  `COLLABORATION_RULES.md`'s human-in-the-loop section to name `approval-agent` as the gate
  facilitator and `audit-agent` as an optional pre-gate advisory check. No field in
  `INPUT_SCHEMA.json`/`OUTPUT_SCHEMA.json` changed; no owned dimension changed.
- **0.1.0** (Phase 2 initial release) — Full authoring of all 18 skill-intelligence files and the
  `templates/` and `examples/` directories for `business-analyst`. Defines the Business Analysis
  Artifact (`business-analysis`) covering Problem Analysis, Business Goals, Stakeholders, Risks,
  and Opportunities, consumed by `product-manager` and `ux-researcher`.

## Semver policy
- **Patch** (`0.1.x`): wording clarifications, non-breaking documentation fixes, added examples.
- **Minor** (`0.x.0`): additive, backward-compatible changes — new optional fields in
  `OUTPUT_SCHEMA.json`/`INPUT_SCHEMA.json`, new workflow guidance that doesn't change the
  artifact contract's required shape.
- **Major** (`x.0.0`): breaking contract change — any removal/rename of a required field in
  `INPUT_SCHEMA.json` or `OUTPUT_SCHEMA.json`, a change to the artifact name, or a change to the
  five owned dimensions (Problem Analysis, Business Goals, Stakeholders, Risks, Opportunities).
  A major bump on this skill's contract requires coordinating with `product-manager` and
  `ux-researcher`, its downstream consumers, since they depend on `business-analysis`'s shape.
