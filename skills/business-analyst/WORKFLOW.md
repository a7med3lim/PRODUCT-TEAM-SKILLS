# Workflow — business-analyst

Numbered process from receiving a `task-assignment` to emitting `business-analysis`.

1. **Receive assignment.** `orchestrator` sends `task-assignment` carrying (or pointing to)
   `project-context` from `project-intake`, plus any prior `business-analysis` (if this is a
   re-invocation) and any `change-request` that triggered the re-run.
2. **Validate input.** Check `project-context` against `INPUT_CONTRACT.md` / `INPUT_SCHEMA.json`.
   If required fields are missing or the project type is absent, raise a blocking gap to
   `orchestrator` rather than guessing (see DECISION_RULES.md).
3. **Extract the stated ask.** Read the raw request / PRD / existing-product description in
   `project-context` and note any solution already proposed by the requester, to be set aside.
4. **Run problem analysis.** Identify the underlying business problem behind the stated ask; run
   a short root-cause chain; write the problem statement and consequence-of-inaction.
5. **Derive business goals.** From the problem, draft 2–6 goals, each outcome-framed (not
   activity-framed), each with a success-metric type and, if data supports it, a target value.
   Rank primary vs. secondary.
6. **Map stakeholders.** Enumerate decision-makers, end users, influencers, and passively-affected
   parties from `project-context` plus role knowledge for the stated industry/domain. Tag
   interest/influence and flag conflicts between stakeholders' interests.
7. **Build the risk register.** For each material risk, assign category, likelihood, impact, and
   a plain-language trigger description. Include adoption and compliance risk even if not
   explicitly asked about.
8. **Identify opportunities.** List upside beyond the immediate ask, each sized qualitatively with
   a one-line rationale tied back to a goal or stakeholder interest.
9. **Self-review.** Run `QUALITY_CHECKLIST.md`. Confirm every goal is measurable, every
   stakeholder has interest+influence, every risk has likelihood+impact, and no item smuggles in
   a solution recommendation.
10. **Flag gaps.** If any of the five dimensions is materially underspecified because
    `project-context` lacked the needed information, record it in the artifact's `open_questions`
    field rather than inventing an answer.
11. **Emit artifact.** Produce `business-analysis.md` and `business-analysis.json` per
    `OUTPUT_CONTRACT.md` / `OUTPUT_SCHEMA.json`, both carrying identical content and the required
    tracking fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status`).
    Set `status: draft` on first emission.
12. **Return to orchestrator.** Hand the artifact pair back to `orchestrator`. Do not send it
    directly to `product-manager` or `ux-researcher` — `orchestrator` routes it per the
    collaboration graph.
13. **Handle downstream conflict (loop).** If `orchestrator` later reports that `product-manager`
    or `ux-researcher` disputes part of the analysis, re-enter at step 3 with the dispute as
    additional context, revise, bump `status` to `in_review`, and re-emit with the same
    `project_id` and an incremented `version`.
