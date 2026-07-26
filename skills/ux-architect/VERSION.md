# Version — ux-architect

## Current Version

`0.1.0` — Phase 2 initial release.

## Changelog

- **0.1.0** (Phase 2) — Initial authored release of all 18 skill files, `templates/`, and
  `examples/`. Defines the `ux-decision-record` artifact (information architecture, user flows,
  navigation, screen inventory, UX rules) consumed by `ui-designer`. Supersedes the Phase 1
  placeholder content.

## Semver Policy

- **Major** — any breaking change to the `ux-decision-record` contract: a field removed/renamed in
  `OUTPUT_SCHEMA.json`, a change to the meaning of an existing field, or a change to
  `INPUT_SCHEMA.json` that breaks compatibility with upstream producers.
- **Minor** — additive, non-breaking changes: a new optional field, a new `ux_rules` category, an
  expanded enum value, new template/example content.
- **Patch** — clarifications, prose fixes, typo corrections, non-semantic documentation
  improvements; no schema or contract change.

This policy applies to the skill definition itself (this folder's contract). Per-project
`ux-decision-record` instances version independently, per `ARTIFACT_RULES.md`.
