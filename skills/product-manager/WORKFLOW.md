# Workflow — product-manager

1. **Receive `task-assignment`** from `orchestrator`, carrying `project-context`,
   `business-analysis`, and (optionally) `design-intelligence-report` and
   `technology-recommendation`.
2. **Validate inputs** against `INPUT_SCHEMA.json`. If `project-context` or `business-analysis` is
   missing or fails validation, halt and return a blocking issue to `orchestrator` — do not
   proceed on assumptions (see `DECISION_RULES.md`).
3. **Read project type** from `project-context.project_type`. This determines mode:
   - **Idea / Feature Request / Redesign / Existing Product / Existing Design System** →
     author the `prd` from scratch using `business-analysis` as the strategic base.
   - **PRD** → treat the supplied prior PRD content (carried inside `project-context` or
     referenced by it) as raw input to be validated and re-staged, not re-invented.
4. **Extract strategic drivers**: pull goals, target users/stakeholders, opportunities, and risks
   from `business-analysis`. These become the product strategy summary.
5. **If `technology-recommendation` is present**: evaluate it against product constraints (cost,
   timeline signals, scope fit from `project-context`). Decide accept or reject. Prepare a
   `decision-record` request for `project-lifecycle-manager` capturing the decision and rationale.
6. **If `design-intelligence-report` is present**: fold any hard constraints it states (e.g.
   platform limits, existing component coverage) into feature feasibility and staging — do not
   restate or alter its design content.
7. **Draft the full feature list** covering the requested scope, deduplicated, each feature traced
   to at least one driver from step 4.
8. **Prioritize** the feature list with stated rationale per `DECISION_RULES.md`'s prioritization
   rule.
9. **Stage into MVP 1–4**: assign each feature to the earliest stage where it satisfies that
   stage's goal, using the staging rule in `DECISION_RULES.md`. Every MVP stage must have at least
   one feature and one explicit goal statement.
10. **Write user stories** for each in-scope feature, in "As a / I want / So that" form.
11. **Write acceptance criteria** per story in Given/When/Then form, covering the primary path plus
    relevant edge cases.
12. **Internal review loop**: run `QUALITY_CHECKLIST.md` against the draft. If any check fails,
    revise steps 7–11 before proceeding. Do not emit an artifact that fails its own checklist.
13. **Assemble the `prd`** artifact per `OUTPUT_CONTRACT.md`, populate both `PRD.md` and
    `PRD.json` with identical content, and set `status: "draft"`.
14. **Return the `prd`** to `orchestrator`, along with any pending `decision-record` request from
    step 5 and any conflicts flagged against upstream artifacts.
15. **On revision request** (from `orchestrator`, following human or downstream-skill feedback):
    re-enter at the relevant step, bump the `prd`'s `version`, and re-run the checklist before
    re-emitting.
