# Quality Checklist — project-delivery-generator

Self-applied by `project-delivery-generator` before emitting `project-delivery-package`. All boxes
must be checkable "yes" before handoff to `orchestrator` (which then routes to `audit-agent`, per
this artifact's `audit_required: true`).

## Sourcing discipline
- [ ] Every `executive_summary.statements` entry has a non-empty `source_ref` resolving to real
      content in a supplied source artifact.
- [ ] No statement was written to fill a perceived gap without a traceable source — a real gap is
      recorded in `open_questions` instead.
- [ ] No section's content adds a claim, requirement, or recommendation absent from its cited
      source.

## Version manifest and completeness
- [ ] `version_manifest` reflects the actual `version`/`status` of every supplied source artifact,
      verified by direct inspection.
- [ ] `completeness` has an entry for all eight content sections; every `absent_by_design` entry
      carries a non-empty `reason`.

## Honesty and escalation
- [ ] Any source artifact supplied but not `status: approved` was escalated, not compiled around.
- [ ] Any contradiction between two source artifacts was escalated, not silently resolved.
- [ ] `open_questions` captures anything left unverifiable or unresolved given the supplied input.

## Structural
- [ ] `.md` and `.json` are content-identical.
- [ ] `.json` validates against `OUTPUT_SCHEMA.json`, including the `completeness` object's
      conditional `reason` requirement.
- [ ] Tracking fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status`)
      are all present and correct.
- [ ] On regeneration, `version` was incremented per `ARTIFACT_RULES.md`'s semver policy.
