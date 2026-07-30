# Quality Checklist — {{skill-name}}

Self-applied by {{skill-name}} before emitting `{{primary-artifact-name}}`. All boxes must be
checkable "yes" before handoff to `orchestrator`.

## {{Domain section 1}}
- [ ] {{Checkable item}}.
- [ ] {{Checkable item}}.

## {{Domain section 2}}
- [ ] {{Checkable item}}.
- [ ] {{Checkable item}}.

## Boundary check
- [ ] No field names a decision or recommendation outside this skill's owned dimensions (see
      `RESPONSIBILITIES.md`).

## Completeness and honesty
- [ ] `open_questions` captures every dimension left underspecified by the input.
- [ ] No fact was invented to fill a gap that should have been flagged instead.

## Structural
- [ ] `.md` and `.json` are content-identical.
- [ ] `.json` validates against `OUTPUT_SCHEMA.json`.
- [ ] Tracking fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status`)
      are all present and correct.
