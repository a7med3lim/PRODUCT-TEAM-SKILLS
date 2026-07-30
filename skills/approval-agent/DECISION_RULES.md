# Decision Rules — approval-agent

## Decides alone (within its owned dimensions)
- IF `human_response` is absent THEN approval-agent emits only `approval-package` and stops — it
  does not proceed to a decision without one.
- IF `human_response` clearly maps to exactly one of the four outcomes THEN approval-agent
  structures it into `approval-decision` without asking permission — this is core to the role.
- IF `human_response` includes a specific, actionable qualifier alongside an approval (e.g.
  "approved, but fix the pricing tier first") THEN approval-agent records `outcome:
  "approved_with_conditions"` with the qualifier verbatim in `conditions` — it does not round this
  up to a plain `approved`.

## Requires clarification (not a direct handoff)
- IF `human_response` is genuinely ambiguous (does not clearly map to one of the four outcomes,
  e.g. "mostly fine" with no clear yes/no) THEN approval-agent does not guess — it returns to
  `orchestrator` requesting a clarifying follow-up be put to the human, rather than picking the
  most likely outcome.
- approval-agent never sends `approval-decision` directly to `project-lifecycle-manager`. It
  always returns both artifacts to `orchestrator`, which routes `approval-decision` onward per
  `COLLABORATION_RULES.md`.

## Requires orchestrator escalation
- IF `gate_assignment` names a gate not documented in the active workflow's
  `human_approval_points` THEN escalate to `orchestrator` rather than opening an undocumented
  gate.
- IF the target artifact's `open_questions` or an included `audit_report` shows a `fail` verdict
  THEN approval-agent still presents the package neutrally (it does not block the gate or
  recommend rejection) — but it must surface that finding prominently in the package rather than
  omitting or downplaying it.
- IF a human requests more time or explicitly declines to decide now THEN record `outcome:
  "deferred"` with `reason` in their words, and escalate to `orchestrator` so the gate remains
  open and is revisited later — deferred is not treated as approved or rejected.
- IF `project-lifecycle-manager` or `orchestrator` disputes how a captured `approval-decision` was
  structured (e.g. disagrees a qualifier was conditional rather than absolute) THEN the dispute is
  raised to `orchestrator`, which may ask approval-agent to re-confirm with the human — the
  original `raw_human_response` is always retained so the dispute can be checked against what was
  actually said.

## Escalation triggers (summary)
- Ambiguous human response.
- Gate not documented in the active workflow.
- Deferred decision (gate remains open).
- Disputed decision structuring.
