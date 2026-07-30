# Quality Checklist — audit-agent

Self-applied by audit-agent before emitting `audit-report`. All boxes must be checkable "yes"
before handoff to `orchestrator`.

## Criterion citation
- [ ] Every `findings` entry has a `criterion_source` that resolves to a real criterion in the
      target skill's own contract, or a named system-wide rule.
- [ ] No finding is based on audit-agent's own stylistic preference.

## Structural checks
- [ ] `tracking_fields_ok`, `md_json_parity_ok`, and `schema_valid` were each independently
      verified by direct inspection, not assumed.
- [ ] `schema_validation_errors` is populated whenever `schema_valid` is false.

## Traceability checks
- [ ] Every citation the target artifact makes to an upstream source was checked against the
      supplied `related_artifacts`, and marked `resolved: true`/`false` accordingly.

## Boundary check
- [ ] Any content that reads as another skill's owned decision is recorded in `boundary_flags`
      with the specific `RESPONSIBILITIES.md` pointer it appears to cross.

## Verdict consistency
- [ ] `verdict` is `fail` only if ≥1 finding is `not_met`.
- [ ] `verdict` is `conditional_pass` only if ≥1 finding is `partially_met` and none are `not_met`.
- [ ] `verdict` is `pass` only if no finding is `not_met` or `partially_met`.

## Scope and honesty
- [ ] `scope_note` accurately reflects the actual `audit_scope` used for this run.
- [ ] `open_questions` captures anything left unverifiable given the supplied input.
- [ ] No content was authored on the target artifact's behalf — only findings about it.

## Structural
- [ ] `.md` and `.json` are content-identical.
- [ ] `.json` validates against `OUTPUT_SCHEMA.json`.
- [ ] Tracking fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status`)
      are all present and correct.
