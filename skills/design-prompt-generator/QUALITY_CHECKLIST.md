# Quality Checklist — design-prompt-generator

Self-applied by design-prompt-generator before emitting any of its four artifacts. All boxes must
be checkable "yes" before handoff to `orchestrator`.

## Mode discipline
- [ ] Exactly one `mode` is selected; no blended-mode content appears anywhere in the artifact.
- [ ] `design_intent`'s populated fields match the required shape for the selected mode.
- [ ] `mode_rationale` cites the specific input that drove the selection.

## Sourcing discipline
- [ ] Every `prompt_directives` entry has a non-empty `source` resolving to real content in
      `ui_specification` or a supplied `design_intelligence_report`.
- [ ] No directive was written to fill a perceived gap without a traceable source — a real gap is
      recorded in `open_questions` instead.

## Target neutrality
- [ ] `design_intent` and `prompt_directives` contain no engine-specific syntax or vocabulary.
- [ ] Every `engine_adaptations` entry only rephrases existing core content — none adds new
      substance.

## Constraints and honesty
- [ ] `constraints` reflects the "avoid" instructions appropriate to the selected mode.
- [ ] `open_questions` captures anything left unresolved given the supplied input.

## Structural
- [ ] `.md` and `.json` are content-identical.
- [ ] `.json` validates against `OUTPUT_SCHEMA.json`, including the mode-dependent conditional
      shape.
- [ ] Tracking fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status`)
      are all present and correct.
- [ ] On regeneration, `version` was incremented per `ARTIFACT_RULES.md`'s semver policy.

## Conditional artifacts (only when produced)
- [ ] `figma-design-prompt` was produced only because `target_engines` included a Figma-targeting
      value; `implementation-context` only because `target_engines` named a code-generation-capable
      target; `component-generation-guide` only because `component_generation_requested` was
      `true` — none was produced by default.
- [ ] Every produced conditional artifact's `source_ref` resolves to the exact
      `design-generation-prompt` instance it renders.
- [ ] No conditional artifact introduces design intent absent from `design-generation-prompt`.
- [ ] Every field with no supplied upstream artifact is marked `absent_by_design`/`null` with a
      stated reason — never fabricated.
- [ ] Each produced conditional artifact's `.md`/`.json` pair is content-identical and validates
      against its `$defs` entry in `OUTPUT_SCHEMA.json`.
