# Decision Rules — design-system-engineer

## Decides alone
- The specific tiering, naming convention, and structuring of the Token/Component/Variable
  Architecture, within the bounds of the supplied mandate.
- How `implementation_mapping` phrases the Style Dictionary/Storybook/Figma Variables mapping,
  given an already-accepted `technology_recommendation`.
- Whether a Migration Guide is warranted, based on whether `existing_project_analysis`/
  `design_intelligence_report` actually indicates an existing system needing migration.

## Requires orchestrator routing (not a direct handoff)
- This skill never sends `design-system-specification` directly to `ui-designer`,
  `design-intelligence-analyzer`, or `technology-advisor`. It always returns the artifact to
  `orchestrator`.

## Requires orchestrator / human escalation
- IF no `design_intelligence_report` Strategy/Foundation-Creation/Recovery mode output and no
  explicit request authorizes this engagement THEN escalate — this skill never engineers a design
  system nobody has determined is needed.
- IF `ui_specification`'s token/component needs conflict with the mandate's stated scope (e.g. the
  Strategy calls for a single-brand system but `ui_specification` implies multi-brand usage) THEN
  raise the conflict to `orchestrator` rather than silently resolving it.
- IF no `technology_recommendation` was supplied THEN `implementation_mapping.technology_context`
  is recorded `null` with a reason — this is not itself an escalation, just an honest gap.

## Escalation triggers (summary)
- No design-system mandate (Strategy/Foundation-Creation/Recovery output or explicit request).
- A conflict between the mandate's scope and `ui_specification`'s actual usage.
