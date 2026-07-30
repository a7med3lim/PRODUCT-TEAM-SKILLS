# Review Criteria — {{skill-name}}

Criteria `orchestrator`, `audit-agent` (where installed), or a human reviewer applies before
accepting `{{primary-artifact-name}}`.

## Content criteria
1. **{{Boundary criterion}}.** {{e.g. "No field names a decision outside this skill's authority."}}
2. **{{Traceability criterion}}.** Every non-trivial claim traces back to a supplied input or
   named grounding source (Constitution Principle 7) — never invented ad hoc.
3. **{{Domain-specific completeness criterion}}.**
4. **Honest gaps.** `open_questions` is populated whenever required input left a dimension
   underspecified; a suspiciously empty `open_questions` on thin input is a reason to probe
   further before accepting.

## Structural criteria
5. Tracking fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status`)
   are present and correct; `project_id` matches the originating `project-context`.
6. `.md` and `.json` are content-identical.
7. `.json` validates against `OUTPUT_SCHEMA.json`.
8. On re-emission (change-driven), `version` is incremented and prior `status` is not silently
   left as `approved` when content materially changed (should revert to `in_review`).

## Rejection handling
If the artifact fails any criterion, `orchestrator` returns it to `{{skill-name}}` with the
specific criterion cited; this skill revises per `WORKFLOW.md` rather than patching only the
flagged field in isolation, since related fields may need to move together.
