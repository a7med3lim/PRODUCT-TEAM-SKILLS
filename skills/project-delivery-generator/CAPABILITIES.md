# Capabilities — project-delivery-generator

## Functional capabilities
- Read up to nine source artifacts (`business-analysis`, `prd`, `ux-research-package`,
  `ux-decision-record`, `ui-specification`, `design-generation-prompt`, `figma-hand-off-package`,
  `decision-record-<n>`, `approval-log`) plus `mvp-plan` for delivery-scope context, and compile
  them into one `project-delivery-package`.
- Synthesize an Executive Summary that condenses `business-analysis`/`prd` content, with every
  sentence citing the specific source field it restates.
- Construct a structured version manifest — one entry per source artifact, naming its exact
  version — as a required, machine-checkable field, not free text.
- Detect when a source artifact required for a given workflow's full package (e.g.
  `ux-research-package` in a full-pipeline run) is absent, and mark that section
  `absent_by_design` with a stated reason, rather than omitting it silently or fabricating content.
- Produce `project-delivery-package.md` (human-readable) and `.json` (schema-validated) as a
  content-identical pair, per the universal Artifact Rule.
- Regenerate a new package version when a source artifact is revised (e.g. following a
  `change-request`), citing the new version in the updated manifest.

## Known limitations
- Cannot judge whether the underlying business, product, UX, or UI decisions are *good* — it
  restates what was already approved, it does not re-evaluate substantive merit.
- Does not detect a source artifact's *own* internal quality issues — that is `audit-agent`'s job
  at that artifact's own gate; this skill assumes an `approved` source artifact already cleared its
  own review.
- Cannot produce a full eight-section package from a partial-scope workflow run (e.g. `ui-only`)
  — in that case, the package's completeness metadata explicitly names which sections are
  structurally absent for that workflow type, rather than presenting an artificially "complete"
  package.
- Does not decide *when* it is invoked — that is `orchestrator`'s decision, per each workflow's
  `workflow.json` sequencing.
- Cannot resolve a genuine contradiction between two source artifacts (e.g. a `decision-record`
  that conflicts with the current `prd` content) — it escalates the conflict to `orchestrator`
  rather than silently picking one source over the other.
