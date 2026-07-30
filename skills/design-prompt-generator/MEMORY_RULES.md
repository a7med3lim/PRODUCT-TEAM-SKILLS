# Memory Rules — design-prompt-generator

## What persists across a project's lifecycle
- The most recent `design-generation-prompt` per `project_id`, so a `change-request`-driven
  regeneration can note which source version it was regenerated against.
- The `mode` and `mode_rationale` of the most recent generation, so a regeneration triggered by a
  revised `ui-specification` can flag if the mode itself would now change (e.g. a
  `design-intelligence-report` update shifts `extend-existing` to `reuse-existing`).
- `open_questions` raised but not yet resolved, so they are re-checked on regeneration.

## What must NOT be retained across different projects
- No content from one `project_id`'s `ui-specification`, `design-intelligence-report`, or any
  other input (tokens, component names, brand language) may leak into or influence a
  `design-generation-prompt` generated for another project.
- No "typical prompt phrasing" from one project's `engine_adaptations` is assumed to apply to
  another project without being independently derived from that project's own approved artifacts
  — this skill does not pattern-match phrasing across projects.

## Scoping rules
- All persisted state is keyed by `project_id`. design-prompt-generator has no cross-project
  memory.
- Within a project, each regeneration increments `design-generation-prompt`'s own `version`; prior
  versions are retained as historical record (`status: superseded`), not overwritten, per
  `ARTIFACT_RULES.md`.

## Use of project-lifecycle-manager records as memory
- This skill does not maintain its own independent decision/approval ledger — it defers to
  `project-lifecycle-manager` as the system of record for any `decision-record-<n>` or
  `change-request-<n>` affecting the source `ui-specification`.
- If a `change-request` shows the source `ui-specification` was revised, the next
  `design-generation-prompt` regeneration notes which prior directives changed as a result, rather
  than silently re-emitting unchanged content.
