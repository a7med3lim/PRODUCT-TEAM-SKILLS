# Version — existing-project-analyzer

Version: 0.2.0

## Changelog
- **0.2.0** (Phase 0.4 — Architecture Gap Closure) — Additive: fixed the `project_type`
  precondition/enum values that previously used the non-canonical `"Existing Product"`/`"Existing
  Design System"` literals instead of the real `existing_product`/`existing_design_system` (see
  `reports/phase-0/phase-0.4-gap-closure-audit.md`); added `"ai-workflow"` to `system_category`'s enum for the
  `ai_workflow_improvement` scenario (system boundary: this skill still never engineers the AI
  workflow's prompts itself — that remains `prompt-engineer`'s, per `RESPONSIBILITIES.md`'s new
  out-of-scope bullet). Both changes are additive/corrective — no existing enum value removed, no
  required field renamed.
- **0.1.0** (initial release) — Full authoring of all 19 Foundation Contract files for
  `existing-project-analyzer`, a new skill closing the "analyze an existing system" gap for the
  `"Existing Product"`/`"Existing Design System"` project types. Defines the
  `existing-project-analysis` artifact (Gap Analysis, Technical Analysis, UX Audit, UI Audit,
  Architecture Report, Dependency Map, Improvement Roadmap, Migration Report). Scoped explicitly to
  avoid overlap with `design-intelligence-analyzer` (detailed design-system audit),
  `technology-advisor` (technology recommendation), `ux-architect`/`ui-designer` (redesign
  decisions), and `business-analyst`/`product-manager` (goals/scope). Added per the "Complete the
  Missing Architecture" task's Phase D.

## Semver policy
- **Patch** (`0.1.x`): wording clarifications, non-breaking documentation fixes.
- **Minor** (`0.x.0`): additive, backward-compatible changes — new optional input, a new
  `system_category`/finding-category enum *value* that doesn't remove or reinterpret an existing
  one, new finding category that doesn't change the artifact's required shape.
- **Major** (`x.0.0`): breaking contract change — any removal/rename of a required field, removal
  or redefinition of an existing enum value, or a change to the owned dimensions in
  `RESPONSIBILITIES.md`.
