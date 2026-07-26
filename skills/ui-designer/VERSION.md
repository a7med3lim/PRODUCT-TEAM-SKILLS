# Version — ui-designer

## Current Version

`0.1.0` — Phase 2 initial release.

## Changelog

- **0.1.0** (Phase 2) — Initial authored release of all 18 skill files, `templates/`, and
  `examples/`. Defines the `ui-specification` artifact (visual direction, component mapping,
  screen specs, design tokens, UI rules) and the Figma Hand-Off package population step.
  Supersedes the Phase 1 placeholder content.

## Semver Policy

- **Major** — any breaking change to the `ui-specification` contract: a field removed/renamed in
  `OUTPUT_SCHEMA.json`, a change to the meaning of an existing field, a change to the Figma
  Hand-Off stage mapping, or a change to `INPUT_SCHEMA.json` that breaks compatibility with
  upstream producers (`ux-architect`, `design-intelligence-analyzer`, `technology-advisor`).
- **Minor** — additive, non-breaking changes: a new optional field, a new `ui_rules` state, a new
  design-token category, new template/example content.
- **Patch** — clarifications, prose fixes, typo corrections, non-semantic documentation
  improvements; no schema or contract change.

This policy applies to the skill definition itself (this folder's contract). Per-project
`ui-specification` instances version independently, per `ARTIFACT_RULES.md`.
