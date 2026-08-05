# Memory Rules — existing-project-analyzer

## What persists across a project's lifecycle
- The most recent `existing-project-analysis` per `project_id`, so a later regeneration (new
  material supplied, or a `change-request`) can note what changed relative to the prior version.
- `open_questions` raised but not yet resolved, re-checked on regeneration.

## What must NOT be retained across different projects
- No content from one `project_id`'s supplied material (code excerpts, architecture details,
  findings) may leak into or influence another project's `existing-project-analysis`.
- No "typical finding" pattern from one project is assumed to apply to another without being
  independently derived from that project's own supplied material.

## Scoping rules
- All persisted state is keyed by `project_id`. No cross-project memory.
- Each regeneration increments `existing-project-analysis`'s own `version`; prior versions are
  retained as historical record (`status: superseded`), per `ARTIFACT_RULES.md`.

## Use of project-lifecycle-manager records as memory
- This skill does not maintain its own independent ledger — it defers to
  `project-lifecycle-manager` as the system of record for any `change-request` affecting the
  supplied material or a prior analysis.
