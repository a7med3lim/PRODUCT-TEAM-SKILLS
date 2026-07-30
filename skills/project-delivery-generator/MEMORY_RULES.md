# Memory Rules — project-delivery-generator

## What persists across a project's lifecycle
- The most recent `project-delivery-package` per `project_id` (and, where applicable, per
  `mvp_stage_ref`), so a regeneration can note what changed relative to the prior version's
  `version_manifest`.
- The `version_manifest` of the most recent emission, to support the change-visibility mechanic
  established in the approved governance decision — diffing two manifests shows exactly which
  source artifact changed.
- `open_questions` raised but not yet resolved, so they are re-checked on regeneration.

## What must NOT be retained across different projects
- No content from one `project_id`'s source artifacts (business details, requirements, design
  content, decisions, approvals) may leak into or influence a `project-delivery-package` compiled
  for another project.
- No "typical Executive Summary phrasing" from one project is assumed to apply to another without
  being independently derived from that project's own approved sources — this skill does not
  pattern-match summary language across projects.

## Scoping rules
- All persisted state is keyed by `project_id` (and `mvp_stage_ref`, where delivery is scoped to a
  specific MVP stage per `ARTIFACT_RULES.md`). This skill has no cross-project memory.
- Within a project, each regeneration increments `project-delivery-package`'s own `version`; prior
  versions are retained as historical record (`status: superseded`), not overwritten, per
  `ARTIFACT_RULES.md`.

## Use of project-lifecycle-manager records as memory
- This skill does not maintain its own independent decision/approval ledger — it defers to
  `project-lifecycle-manager` as the system of record for `decision-record-<n>` and `approval-log`,
  which it reads as source input rather than duplicating.
- If a `change-request` shows a source artifact was revised, the next `project-delivery-package`
  regeneration notes which packaged sections changed as a result, rather than silently re-emitting
  unchanged content under a new version number.
