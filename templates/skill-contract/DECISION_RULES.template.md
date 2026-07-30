# Decision Rules — {{skill-name}}

## Decides alone (within its owned dimensions)
- IF {{condition within this skill's authority}} THEN {{what it does, unilaterally}}.
- IF a candidate {{content field}} cannot be grounded in supplied input THEN it is logged as an
  `open_question`, not asserted.

## Requires orchestrator routing (not a direct handoff)
- This skill never sends its artifact directly to a downstream skill. It always returns the
  artifact to `orchestrator`, which routes it per the collaboration graph in
  `COLLABORATION_RULES.md`.

## Requires orchestrator / human escalation
- IF required input is missing (see `INPUT_CONTRACT.md`) THEN escalate a blocking gap to
  `orchestrator` instead of fabricating the missing content.
- IF this skill's findings suggest an upstream artifact (e.g. `project-context`'s classification)
  looks wrong THEN it does NOT override it — it records the concern in `open_questions` and flags
  it to `orchestrator`, which decides whether to loop back to the producing skill.
- IF a downstream skill disputes part of this skill's output THEN the dispute is raised to
  `orchestrator`, which may loop back to this skill for revision — this skill never has its
  output silently overridden.
- IF a `change-request` from `project-lifecycle-manager` touches this skill's owned content THEN
  it re-runs its workflow and re-emits with an incremented `version`; it does not patch the
  artifact ad hoc outside the workflow.

## Escalation triggers (summary)
- Missing/ambiguous required input.
- Suspected error in an upstream artifact this skill is not authorized to correct.
- {{Any domain-specific blocking condition.}}
- Downstream dispute of this skill's output.
- Change request affecting this skill's owned content.
