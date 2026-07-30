# Workflow — audit-agent

Numbered process from receiving a `task-assignment` to emitting `audit-report`.

1. **Receive assignment.** `orchestrator` sends `task-assignment` carrying `target_artifact`,
   `target_skill_contract_refs`, and (optionally) `related_artifacts`, `prior_audit_report`, and
   `audit_scope`.
2. **Validate input.** Check the assignment against `INPUT_CONTRACT.md` / `INPUT_SCHEMA.json`. If
   `target_skill_contract_refs` is missing or incomplete, raise a blocking gap to `orchestrator`
   rather than applying an invented generic quality bar.
3. **Load the target's own bar.** Parse the producing skill's `REVIEW_CRITERIA.md`,
   `QUALITY_CHECKLIST.md`, and `OUTPUT_SCHEMA.json` into a checklist of citable criteria.
4. **Run structural checks.** Verify tracking fields, `.md`/`.json` parity, and `OUTPUT_SCHEMA.json`
   validation; record results in `structural_checks`.
5. **Run traceability checks.** For every grounding citation in the target artifact, attempt to
   resolve it against `related_artifacts`; record each attempt in `traceability_checks`.
6. **Run the independent criterion pass.** Apply every criterion from step 3 to the target
   artifact's actual content, recording each as `met`/`not_met`/`partially_met` with evidence in
   `findings`.
7. **Run the boundary check.** Scan for content that reads as another skill's owned decision (per
   that skill's `RESPONSIBILITIES.md`); record any hits in `boundary_flags`.
8. **Determine verdict.** Apply the rule in `OUTPUT_CONTRACT.md`: any `not_met` → `fail`; else any
   `partially_met` → `conditional_pass`; else → `pass`.
9. **Self-review.** Run `QUALITY_CHECKLIST.md`. Confirm every finding is cited, verdict matches
   findings, and `scope_note` accurately describes what was checked.
10. **Flag gaps.** If anything could not be verified given the supplied input (e.g. an
    unresolvable citation with no `related_artifacts` supplied at all), record it in
    `open_questions` rather than assuming a result.
11. **Emit artifact.** Produce `audit-report.md` and `audit-report.json` per `OUTPUT_CONTRACT.md` /
    `OUTPUT_SCHEMA.json`, both with identical content and required tracking fields. Set
    `status: draft` on first emission.
12. **Return to orchestrator.** Hand the artifact pair back to `orchestrator`. Do not send it
    directly to the producing skill, `approval-agent`, or a human.
13. **Handle re-audit (loop).** If `orchestrator` routes a revised version of the target artifact
    (following a `fail`/`conditional_pass` and rework), re-enter at step 3, compare against
    `prior_audit_report` to note which findings were resolved, and re-emit with the same
    `target_artifact_ref` and an incremented `version`.
