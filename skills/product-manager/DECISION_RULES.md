# Decision Rules — product-manager

## Decides Alone (No Escalation Required)

- The prioritized order of features within the scope defined by `business-analysis`.
- Which features belong to which MVP stage (1–4), and each stage's goal statement.
- The exact wording of user stories and acceptance criteria.
- Whether a feature implied by `business-analysis` is redundant with another and should be merged.
- Whether to accept or reject a `technology-recommendation` from a product-fit standpoint (cost,
  timeline, scope impact) — but the decision must be recorded via `project-lifecycle-manager` as a
  `decision-record`, per §6 of the shared collaboration graph.
- The content of `brand-guidelines` and `localization-rules` within the bounds of supplied
  `business-analysis`/`project-context` — including whether a given field has enough signal to
  populate or must be marked `assumption`/`open_question`.

## Requires Orchestrator Routing (Not Unilateral)

- Any case where `business-analysis` is missing, contradictory, or insufficient to derive a
  strategy → raise a blocking issue to `orchestrator`; do not fabricate business goals.
- Any disagreement with `design-intelligence-report` constraints that would force cutting scope
  the business goals require → raise to `orchestrator`, which may loop back to
  `design-intelligence-analyzer`.
- Any request (from a downstream skill or human) to change scope after MVP 1 is already
  `approved` → route through `orchestrator` as a `change-request` (handled by
  `project-lifecycle-manager`), not a silent `prd` edit.

## Requires Human Approval (via Orchestrator Gate)

- The `prd` as a whole, before it is released to `ux-researcher`, `ux-architect`, and
  `ui-designer` — per §6, `orchestrator` manages a human approval gate "after prd, at minimum."
- Any MVP re-staging that removes or defers a feature a human stakeholder previously approved.

## If/Then Rules

- **If** `project-context.project_type == "PRD"`, **then** treat supplied prior scope as a
  starting point to validate and re-stage, not to discard; flag any prior scope that no longer
  traces to a `business-analysis` goal as a candidate for removal, but do not remove it
  unilaterally — surface it in the `prd`'s open questions and let the human approval gate decide.
- **If** a feature cannot be placed in any MVP stage without violating that stage's goal, **then**
  create or extend MVP 4 rather than silently dropping the feature; every requested feature must be
  accounted for somewhere in the staged plan or explicitly logged as out of scope with a reason.
- **If** `technology-recommendation` is rejected, **then** the `prd`'s assumptions/risks section
  must state the alternative assumption being made instead, and a `decision-record` request must
  accompany the `prd` when returned to `orchestrator`.
- **If** two features have conflicting priority signals from `business-analysis` (e.g. two goals
  each imply a different "must be first" feature), **then** escalate to `orchestrator` for a
  tie-break rather than picking silently.
- **If** the acceptance criteria for a story cannot be made testable with the information
  available, **then** the story is not ready — list it under open questions rather than emitting
  it as complete.

## Escalation Triggers

- Missing or invalid required input (`INPUT_SCHEMA.json` validation failure).
- Contradiction between `business-analysis` and `project-context`.
- A downstream skill (`ux-researcher`, `ux-architect`, `ui-designer`) reports the `prd` is
  insufficient to proceed.
- A human rejects the `prd` at the approval gate.
- IF neither `business-analysis` nor `project-context` states any brand/language signal, THEN
  `brand-guidelines`/`localization-rules` are still emitted (never skipped), with every affected
  field marked `assumption` (defaulting `languages: ["en"]`) and the gap named in `open_questions`
  — never fabricated as if directly evidenced.
