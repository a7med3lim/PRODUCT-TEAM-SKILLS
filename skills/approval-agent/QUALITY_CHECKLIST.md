# Quality Checklist — approval-agent

Self-applied by approval-agent before emitting `approval-package` or `approval-decision`. All
boxes must be checkable "yes" before handoff to `orchestrator`.

## approval-package
- [ ] `summary` is fact-only — no recommendation or opinion.
- [ ] `open_questions` carried through from the target artifact, unfiltered.
- [ ] `audit_report_ref` included if an `audit_report` was supplied, with its verdict stated
      plainly (including a `fail`, if that's what it is).
- [ ] `delta_from_prior` is populated whenever a prior version was supplied.
- [ ] `decision_options` lists exactly the four canonical outcomes.

## approval-decision (only when human_response supplied)
- [ ] `outcome` reflects exactly what the human said — no rounding a conditional approval up to
      a plain one, no rounding a deferral down to a rejection.
- [ ] `conditions` non-empty for `approved_with_conditions`; empty otherwise.
- [ ] `reason` present for `rejected`/`deferred`.
- [ ] `approver` and `decided_at` populated.
- [ ] `raw_human_response` retained verbatim.

## Ambiguity handling
- [ ] If the human's response did not clearly map to one of the four outcomes, no
      `approval-decision` was fabricated — a clarifying question was escalated to `orchestrator`
      instead.

## Structural
- [ ] `.md` and `.json` are content-identical for both artifacts.
- [ ] Both `.json` projections validate against `OUTPUT_SCHEMA.json`.
- [ ] Tracking fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status`)
      are all present and correct on both artifacts.
