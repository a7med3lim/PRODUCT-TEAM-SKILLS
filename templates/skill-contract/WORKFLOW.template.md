# Workflow — {{skill-name}}

Numbered process from receiving a `task-assignment` to emitting `{{primary-artifact-name}}`.

1. **Receive assignment.** `orchestrator` sends `task-assignment` carrying (or pointing to)
   {{upstream-artifact}}, plus any prior emission of this skill's own artifact (if this is a
   re-invocation) and any `change-request` that triggered the re-run.
2. **Validate input.** Check the upstream artifact against `INPUT_CONTRACT.md` /
   `INPUT_SCHEMA.json`. If required fields are missing, raise a blocking gap to `orchestrator`
   rather than guessing (see `DECISION_RULES.md`).
3. **{{Domain step}}.** {{...}}
4. **{{Domain step}}.** {{...}}
5. **{{Domain step}}.** {{...}}
6. **Self-review.** Run `QUALITY_CHECKLIST.md`.
7. **Flag gaps.** If any owned dimension is materially underspecified because required input
   lacked the needed information, record it in the artifact's `open_questions` field rather than
   inventing an answer.
8. **Emit artifact.** Produce `{{primary-artifact-name}}.md` and `{{primary-artifact-name}}.json`
   per `OUTPUT_CONTRACT.md` / `OUTPUT_SCHEMA.json`, both with identical content and required
   tracking fields. Set `status: draft` on first emission.
9. **Return to orchestrator.** Hand the artifact pair back to `orchestrator`. Do not send it
   directly to a downstream skill.
10. **Handle downstream conflict (loop).** If `orchestrator` later reports a dispute, re-enter at
    the relevant domain step with the dispute as additional context, revise, bump `status` to
    `in_review`, and re-emit with the same `project_id` and an incremented `version`.
