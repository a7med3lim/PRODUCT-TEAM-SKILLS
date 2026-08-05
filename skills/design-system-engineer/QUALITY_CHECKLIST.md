# Quality Checklist — design-system-engineer

Self-applied before emitting `design-system-specification`. All boxes must be checkable "yes"
before handoff to `orchestrator`.

## Mandate discipline
- [ ] `mandate_source` resolves to a real `design_intelligence_report` Strategy/Foundation-
      Creation/Recovery output or an explicit request — never absent.

## Sourcing discipline
- [ ] Every section (`token_architecture`, `component_architecture`, `variable_architecture`,
      `implementation_mapping`, `migration_guide`) carries a non-empty `source`.
- [ ] `implementation_mapping.technology_context` is `null` with a reason if no
      `technology_recommendation` was supplied — never fabricated.

## Screen/system boundary
- [ ] Nothing in this artifact specifies a screen's visual direction or a specific token/component
      choice for one screen.
- [ ] `component_architecture` describes patterns/families, never individual component instances.

## Honesty
- [ ] `migration_guide.migration_needed` is `false` (with `steps`/`risks` empty) when no existing
      system material implies a migration — never fabricated to appear thorough.
- [ ] `open_questions` captures anything unresolved given the supplied input.

## Structural
- [ ] `.md` and `.json` are content-identical.
- [ ] `.json` validates against `OUTPUT_SCHEMA.json`.
- [ ] Tracking fields are all present and correct.
- [ ] On regeneration, `version` was incremented per `ARTIFACT_RULES.md`.
