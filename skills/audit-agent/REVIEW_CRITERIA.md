# Review Criteria — audit-agent

Criteria `orchestrator` or a human reviewer applies before accepting an `audit-report` (i.e.,
auditing the auditor).

## Content criteria
1. **Every finding is cited.** No entry in `findings` lacks a `criterion_source` that resolves to
   a real line in the target skill's `REVIEW_CRITERIA.md`/`QUALITY_CHECKLIST.md`, or a named
   system-wide rule.
2. **Verdict matches findings.** `fail` requires ≥1 `not_met`; `conditional_pass` requires ≥1
   `partially_met` and no `not_met`; `pass` requires zero `not_met`/`partially_met`.
3. **Structural checks are actually performed, not assumed.** `structural_checks` values reflect a
   real inspection of the target artifact (parity check, schema validation), never a default
   `true` asserted without evidence.
4. **Traceability checks resolve or are marked unresolved.** Every claim in `traceability_checks`
   states plainly whether the cited source was found, not left ambiguous.
5. **No content authored on the target's behalf.** `audit-report` never contains a rewritten
   version of the target artifact's content — only findings about it.
6. **Scope is stated.** `scope_note` accurately reflects what was and was not checked (e.g., an
   `audit_scope: "structural_only"` run must say so, not imply a full audit occurred).
7. **Honest gaps.** `open_questions` captures anything audit-agent could not verify given the
   supplied input.

## Structural criteria
8. Tracking fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status`)
   are present and correct.
9. `.md` and `.json` are content-identical.
10. `.json` validates against `OUTPUT_SCHEMA.json`.
11. On re-audit, `version` is incremented and the report notes whether prior findings were
    resolved.

## Rejection handling
If an `audit-report` fails any criterion above, `orchestrator` returns it to `audit-agent` with
the specific criterion cited; audit-agent re-runs the affected check per `WORKFLOW.md` rather than
patching only the cited finding in isolation.
