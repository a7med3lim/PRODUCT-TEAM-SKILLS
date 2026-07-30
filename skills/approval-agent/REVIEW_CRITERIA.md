# Review Criteria — approval-agent

Criteria `orchestrator` applies before accepting `approval-package` or `approval-decision`.

## approval-package criteria
1. **Neutral.** `summary` contains no recommendation, opinion, or persuasive framing — facts only.
2. **Complete.** `open_questions` and (if supplied) `audit_report_ref` are carried through, not
   omitted even when they're unflattering to the artifact.
3. **Delta stated.** If `prior_artifact_version` was supplied, `delta_from_prior` describes what
   actually changed — not left null when a real prior version existed.
4. **Vocabulary exposed.** `decision_options` lists exactly the four canonical outcomes, so the
   human knows the precise terms being requested.

## approval-decision criteria
5. **No inferred outcome.** `outcome` is present only when a genuine `human_response` was
   supplied; a package with no response never produces a decision.
6. **Outcome matches response.** A response containing a specific fix-it qualifier alongside
   approval is `approved_with_conditions`, never rounded up to `approved`.
7. **Conditions/reason populated correctly.** `conditions` is non-empty for
   `approved_with_conditions`; `reason` is present for `rejected`/`deferred`.
8. **Verbatim retained.** `raw_human_response` matches what the human actually said, unedited.

## Structural criteria
9. Tracking fields present and correct for both artifacts; `project_id` matches the originating
   project.
10. `.md` and `.json` are content-identical for both artifacts.
11. Both `.json` projections validate against `OUTPUT_SCHEMA.json`.
12. `approval-decision`, once finalized (non-`deferred`), is not later edited in place — a
    changed outcome requires a new gate pass against a new artifact version.

## Rejection handling
If either artifact fails a criterion above, `orchestrator` returns it to `approval-agent` with the
specific criterion cited; approval-agent re-assembles the package or re-confirms with the human
per `WORKFLOW.md`, rather than patching the flagged field in isolation.
