# Review Criteria — business-analyst

Criteria `orchestrator` or a human reviewer applies before accepting `business-analysis`.

## Content criteria
1. **Solution-free.** No field names a specific UI, feature, technology, or architecture as the
   fix. If a solution slipped in, reject and return for revision.
2. **Falsifiable problem statement.** The `problem_statement` describes a real-world condition
   that could, in principle, be shown false — not a restatement of the proposed solution.
3. **Measurable goals.** Every entry in `business_goals` has a `metric_type`; goals without any
   derivable metric type must appear in `open_questions` instead, not be forced into the goals
   list.
4. **Stakeholder completeness.** At minimum one `decision_maker` and one `user` (or clear
   statement why one category is not applicable) are present; passively-affected parties are
   considered, not just the obvious requester/user pair.
5. **Conflicts surfaced, not smoothed over.** If stakeholder interests plausibly conflict given
   the problem (e.g., cost owner vs. end-user experience), `stakeholder_conflicts` reflects that
   — an empty array should be a genuine absence of conflict, not an oversight.
6. **Risk rigor.** Every risk has both `likelihood` and `impact` populated with a real
   assessment (not a default value repeated across every row); at least adoption risk is
   considered for any user-facing project.
7. **Opportunities distinct from goals.** `opportunities` are upside beyond the stated ask, not a
   restatement of `business_goals`.
8. **Honest gaps.** `open_questions` is populated whenever `project_context` left a required
   dimension underspecified; a suspiciously empty `open_questions` on a thin input is a reason to
   probe further before accepting.

## Structural criteria
9. Tracking fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status`)
   are present and correct; `project_id` matches the originating `project-context`.
10. `.md` and `.json` are content-identical.
11. `.json` validates against `OUTPUT_SCHEMA.json`.
12. On re-emission (change-driven), `version` is incremented and prior `status` is not silently
    left as `approved` when content materially changed (should revert to `in_review`).

## Rejection handling
If the artifact fails any criterion, `orchestrator` returns it to `business-analyst` with the
specific criterion cited; the Business Analyst revises per `WORKFLOW.md` step 13 rather than
patching only the flagged field in isolation, since related fields (e.g., a goal and its
downstream opportunity) may need to move together.
