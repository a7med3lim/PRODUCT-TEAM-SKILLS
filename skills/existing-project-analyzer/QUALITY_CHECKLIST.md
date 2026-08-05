# Quality Checklist — existing-project-analyzer

Self-applied before emitting `existing-project-analysis`. All boxes must be checkable "yes" before
handoff to `orchestrator`.

## Categorization
- [ ] `system_category` matches what `project_context`/`existing_system_material` actually
      supports — not a guess beyond the evidence.

## Sourcing discipline
- [ ] Every entry in every section (`gap_analysis`, `technical_analysis`, `ux_audit`, `ui_audit`,
      `dependency_map`) carries a non-empty `source`.
- [ ] No finding was written to fill a perceived gap without a traceable source — a real gap is
      recorded in `open_questions` instead.

## Finding/recommendation separation
- [ ] `improvement_roadmap`/`migration_report` state sequencing and scope only — no technology
      choice, design decision, or product-scope decision appears anywhere in this artifact.
- [ ] `architecture_report.design_system_observation` stays high-level — no token/component-level
      audit claim appears (that's `design-intelligence-analyzer`'s).

## Honesty
- [ ] `evidence_disclosure` names exactly what material this analysis was performed against.
- [ ] `gap_analysis` entries with no available goal reference carry `desired_state_reference: null`
      with a reason, never a fabricated comparison target.
- [ ] `open_questions` captures anything left unresolved given the supplied input.

## Structural
- [ ] `.md` and `.json` are content-identical.
- [ ] `.json` validates against `OUTPUT_SCHEMA.json`.
- [ ] Tracking fields are all present and correct.
- [ ] On regeneration, `version` was incremented per `ARTIFACT_RULES.md`.
