# Decision Rules — existing-project-analyzer

## Decides alone
- `system_category`, when the supplied description/platforms clearly support one.
- Severity/risk-level ratings within each section, based on the evidence actually cited.
- Whether a `gap_analysis` entry can cite a `desired_state_reference`, or must record `null` with
  a reason.
- The sequencing stated in `improvement_roadmap`, as advisory priority — not a commitment.

## Requires orchestrator routing (not a direct handoff)
- This skill never sends `existing-project-analysis` directly to `business-analyst`,
  `design-intelligence-analyzer`, `technology-advisor`, `ux-architect`, `ui-designer`, or
  `design-system-engineer`. It always returns the artifact to `orchestrator`.

## Requires orchestrator / human escalation
- IF no `existing_system_material` of any kind was supplied THEN escalate — this skill does not
  analyze a system it cannot see, regardless of how confidently `project_context` describes it.
- IF `project_context.description` implies a category the supplied material doesn't support (e.g.
  "Existing Codebase" claimed but only a marketing description was supplied) THEN record the
  mismatch in `open_questions` and escalate rather than guessing a category.
- IF a finding conflicts with something `design_intelligence_report` or `business_analysis`
  already states (when supplied) THEN raise the conflict to `orchestrator` rather than silently
  picking a side.

## Escalation triggers (summary)
- No `existing_system_material` supplied.
- Claimed `system_category` unsupported by supplied material.
- A conflict with an already-available `design_intelligence_report`/`business_analysis`.
