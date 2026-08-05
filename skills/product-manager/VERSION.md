# Version — product-manager

## Current Version

`0.2.0` — Brand & Localization Foundation.

## Changelog

- **0.2.0** — Additive expansion: this skill now always attempts two additional artifacts
  alongside `prd` — `brand-guidelines` (brand personality, voice, values, visual tone,
  communication principles) and `localization-rules` (languages, RTL/LTR, date/time/currency/
  number formats, localization-specific accessibility rules). Neither is a new skill
  responsibility area — both are product-scope decisions (what the brand/target markets are),
  distinct from `ui-designer`'s visual/layout execution of them. Every field is sourced or
  explicitly marked `assumption`; neither artifact is ever skipped, but either may be entirely
  assumption-based when no signal exists. `design-prompt-generator` consumes both automatically
  whenever available, closing the Brand/Localization gaps disclosed in
  `reports/archive/agentic-system-completeness-audit.md`. No existing `prd` field changed.
- **0.1.0** (Phase 2 initial release) — First full implementation of the `product-manager` skill:
  identity, mission, responsibilities, capabilities, workflow, thinking framework, decision rules,
  collaboration rules, input/output contracts and schemas for the `prd` artifact
  (`PRD.md` + `PRD.json`, staged MVP 1–4), review criteria, quality checklist, memory rules,
  artifact rules, plus initial `templates/` and `examples/`.

## Semver Policy

- **Major** — any breaking change to the `prd` contract: removed/renamed required field in
  `OUTPUT_SCHEMA.json`, changed MVP staging structure, or changed the artifact's required-field
  set in a way that breaks a downstream consumer (`ux-researcher`, `ux-architect`, `ui-designer`,
  `orchestrator`).
- **Minor** — additive, backward-compatible changes: new optional field, new workflow step that
  doesn't change the output contract, expanded decision rules.
- **Patch** — wording, clarification, or non-functional documentation fixes with no contract or
  behavior impact.
