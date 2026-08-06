# Version — design-prompt-generator

Version: 0.2.0

## Changelog
- **0.2.0** — Additive expansion: this skill's output grows from one artifact
  (`design-generation-prompt`, unchanged in shape) to four. Three new conditional derivative
  artifacts are added — `figma-design-prompt`, `implementation-context`,
  `component-generation-guide` — each produced only when explicitly requested per invocation
  (`target_engines`/`component_generation_requested`) and each strictly a rendering of
  `design-generation-prompt`, never an independent source of design intent. New optional inputs
  added: `business_analysis`/`prd`, `ux_research_package`, and three not-yet-universally-produced
  artifacts (`user_psychology_profile`, `brand_guidelines`, `localization_rules`), each consumed
  only when supplied and gracefully degrading (`absent_by_design`/`null` with a reason) otherwise.
  No existing required field, mode, or artifact name changed; `design-generation-prompt` consumers
  are unaffected. Driven by the "Design Prompt Generator as a First-Class Framework Capability"
  architecture task — this remains an expansion of the existing skill, not a new skill, per
  Constitution Principle 2 (Single Responsibility).
- **0.1.0** (initial release) — Full authoring of all 20 Foundation Contract files and the
  `templates/`, `examples/`, and `references/` directories for `design-prompt-generator`. Defines
  the Design Generation Prompt Artifact (`design-generation-prompt`) covering the three generation
  modes (`reuse-existing`, `new-foundation`, `extend-existing`) that transform an approved
  `ui-specification` into an execution-ready, target-agnostic AI design-tool instruction. Added as
  an additive extension to the frozen v1.0 skill roster (`docs/decisions/architecture-freeze-declaration.md`)
  per `PROJECT_CONSTITUTION.md` Section 9/Section 10, following the impact analysis in
  `docs/reports/design-prompt-generator-impact-report.md` (Phase 4.1). Scoped explicitly to avoid overlap
  with `ui-designer` (design specification authorship, Figma Hand-Off package ownership),
  `design-intelligence-analyzer` (design system audit/recovery/strategy), `ux-architect`
  (information architecture), and `technology-advisor` (technology recommendation).

## Semver policy
- **Patch** (`0.1.x`): wording clarifications, non-breaking documentation fixes, added examples.
- **Minor** (`0.x.0`): additive, backward-compatible changes — new optional input fields, new
  `engine_adaptations` support for an additional design engine, new directive categories that
  don't change the artifact contract's required shape.
- **Major** (`x.0.0`): breaking contract change — any removal/rename of a required field in
  `INPUT_SCHEMA.json`/`OUTPUT_SCHEMA.json`, a change to the artifact name, a change to the three
  defined modes, or a change to the owned dimensions in `RESPONSIBILITIES.md`. A major bump
  requires coordinating with `orchestrator` and `ui-designer`, its downstream consumer.
