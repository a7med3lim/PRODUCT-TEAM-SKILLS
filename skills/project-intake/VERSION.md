# Version — project-intake

## Current Version

`Version: 0.2.0` (Phase 0.4 — Architecture Gap Closure)

## Changelog

- **0.2.0** — Additive: two new `project_type` values (`design_system_only`,
  `prompt_engineering_request`) for requests scoped entirely to a design system or to prompt
  engineering, with no accompanying product-development request; a new optional
  `requested_scope` field (meaningful only for `existing_product`/`existing_design_system`) that
  narrows how much of the `existing-product` workflow runs after `existing-project-analyzer` —
  `product_audit`, `product_enhancement`, `migration`, `design_system_extraction`,
  `documentation_recovery`, `full_evolution`, `ai_workflow_improvement`. Omitted `requested_scope`
  defaults to `full_evolution`, the pre-0.2.0 behavior — fully backward compatible. No existing
  field removed or renamed.
- **0.1.0** — Phase 2 initial release. Defines the full `project-intake` skill: identity,
  mission, responsibilities, capabilities, workflow, thinking framework, decision rules
  (six-way Project Type classification), collaboration rules, input/output contracts and schemas
  for the `project-context` artifact, review criteria, quality checklist, memory rules, artifact
  rules, and a starter `templates/`/`examples/` set.

## Semver Policy

- **Major** (`X.0.0`) — any breaking change to `OUTPUT_SCHEMA.json` (field removed/renamed/retyped,
  or a change to the set of canonical `project_type` values), or a change that alters the
  classification decision authority described in `DECISION_RULES.md`.
- **Minor** (`0.X.0`) — additive, non-breaking changes: new optional fields in
  `OUTPUT_SCHEMA.json`/`INPUT_SCHEMA.json`, new extraction heuristics in `CAPABILITIES.md`,
  expanded `templates/`/`examples/`.
- **Patch** (`0.0.X`) — clarifications, prose fixes, and non-functional documentation
  improvements that do not change behavior or contracts.
