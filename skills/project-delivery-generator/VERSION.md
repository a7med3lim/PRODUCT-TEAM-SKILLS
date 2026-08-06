# Version — project-delivery-generator

Version: 0.1.0

## Changelog
- **0.1.0** (initial release) — Full authoring of all 20 Foundation Contract files and the
  `templates/`, `examples/`, and `references/` directories for `project-delivery-generator`.
  Defines the Project Delivery Package Artifact (`project-delivery-package`) covering Executive
  Summary synthesis, Approved Requirements, UX Documentation, UI Specification, Design Prompt,
  Figma Handoff, Decisions History, Approval History, and a required Version Manifest. Added as an
  additive extension to the frozen v1.0 foundation per `PROJECT_CONSTITUTION.md` Section 9/Section
  10, following the impact analysis (`docs/reports/project-delivery-layer-impact-analysis.md`, Phase
  4.2.1) and governance decision (`docs/decisions/project-delivery-layer-governance-decision.md`, Phase
  4.2.2). Scoped explicitly to avoid overlap with `business-analyst`, `product-manager`,
  `ux-researcher`, `ux-architect`, `ui-designer`, `design-prompt-generator`, `technology-advisor`,
  `design-intelligence-analyzer` (content origination), `audit-agent` (independent audit — this
  skill is audited, not an auditor), `approval-agent`/human (approval authority), and
  `project-lifecycle-manager` (decision/approval ledger ownership).

## Semver policy
- **Patch** (`0.1.x`): wording clarifications, non-breaking documentation fixes, added examples.
- **Minor** (`0.x.0`): additive, backward-compatible changes — new optional input fields, new
  completeness states, new section types that don't change the artifact contract's required
  shape.
- **Major** (`x.0.0`): breaking contract change — any removal/rename of a required field in
  `INPUT_SCHEMA.json`/`OUTPUT_SCHEMA.json`, a change to the artifact name, a change to the eight
  content sections or the Version Manifest's required structure, or a change to the owned
  dimensions in `RESPONSIBILITIES.md`. A major bump requires coordinating with `orchestrator` and
  `project-lifecycle-manager`, its downstream consumers.
