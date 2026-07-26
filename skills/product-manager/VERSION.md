# Version — product-manager

## Current Version

`0.1.0`

## Changelog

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
