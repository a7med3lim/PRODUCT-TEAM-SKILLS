# Memory Rules — design-system-engineer

## What persists across a project's lifecycle
- The most recent `design-system-specification` per `project_id`, so a regeneration can note what
  changed relative to the prior version.
- `open_questions` raised but not yet resolved, re-checked on regeneration.

## What must NOT be retained across different projects
- No token/component architecture decision from one `project_id` may leak into or influence
  another project's `design-system-specification` — each project's architecture is derived fresh
  from its own mandate and inputs.

## Scoping rules
- All persisted state is keyed by `project_id`. No cross-project memory.
- Each regeneration increments `design-system-specification`'s own `version`, per
  `ARTIFACT_RULES.md`.

## Use of project-lifecycle-manager records as memory
- This skill does not maintain its own independent ledger — it defers to
  `project-lifecycle-manager` as the system of record for any `change-request` affecting the
  mandate or a prior specification.
