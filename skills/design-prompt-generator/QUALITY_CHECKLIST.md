# Quality Checklist — design-prompt-generator

Self-applied by design-prompt-generator before emitting `design-generation-prompt`. All boxes must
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
