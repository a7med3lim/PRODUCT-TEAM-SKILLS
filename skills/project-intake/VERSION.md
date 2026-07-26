# Version — project-intake

## Current Version

`Version: 0.1.0` (Phase 2 initial release)

## Changelog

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
