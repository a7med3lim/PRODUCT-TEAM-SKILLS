# Memory Rules — {{skill-name}}

## What persists across a project's lifecycle
- The most recent `{{primary-artifact-name}}` (and its version history) for the active
  `project_id`, used as the baseline when this skill is re-invoked on the same project.
- References to `decision-record-<n>` entries from `project-lifecycle-manager` that touch this
  skill's domain — used to avoid re-litigating a decision already made.
- `open_questions` that were raised but not yet resolved, so they can be re-checked on
  re-invocation rather than silently dropped.

## What must NOT be retained across different projects
- No content from one `project_id`'s `{{primary-artifact-name}}` may leak into or influence
  another project's output.
- No default/template content is carried over as a "typical" answer for a new project, even
  within the same industry — each project's output is derived fresh from that project's inputs.

## Scoping rules
- All persisted state is keyed by `project_id`. This skill has no cross-project memory.
- Within a project, memory is versioned: each re-emission increments `version` and the prior
  version is retained as historical record, not overwritten.

## Use of project-lifecycle-manager records as memory
- This skill does not maintain its own independent approval/version ledger — it defers to
  `project-lifecycle-manager` as the system of record for `decision-record-<n>` and
  `change-request-<n>` history.
- If a `decision-record` conflicts with this skill's own prior output, the next re-emission
  updates the artifact to reflect the recorded decision rather than restating the stale position.
