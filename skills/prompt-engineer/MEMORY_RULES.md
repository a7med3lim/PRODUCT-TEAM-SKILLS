# Memory Rules — prompt-engineer

## What persists across a project's lifecycle
- The most recent `ai-prompt-engineering-package` per `project_id` + `source_feature_ref`, so a
  regeneration can note what changed relative to the prior version.
- `open_questions` and `prompt_quality_report.known_limitations` raised but not yet resolved,
  re-checked on regeneration.

## What must NOT be retained across different projects
- No prompt content, few-shot example, or role prompt from one `project_id` may leak into or
  influence another project's package — brand voice and feature behavior are project-specific.
- **`prompt_library_entry` is scoped to the current project only** — this skill does not maintain
  a cross-project prompt library; each project's reusable prompt content lives in that project's
  own package.

## Scoping rules
- All persisted state is keyed by `project_id` + `source_feature_ref`. No cross-project memory.
- Each regeneration increments the package's own `version`, per `ARTIFACT_RULES.md`.

## Use of project-lifecycle-manager records as memory
- This skill does not maintain its own independent ledger — it defers to
  `project-lifecycle-manager` as the system of record for any `change-request` affecting the
  source feature or a prior package.
