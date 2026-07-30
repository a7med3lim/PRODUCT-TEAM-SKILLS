# Decision Rules — project-delivery-generator

## Decides alone (within its owned dimensions)
- IF a source artifact is supplied and `status: approved` THEN include its content in the
  corresponding section, cited with a `source_ref` — this is core to the role.
- IF a source artifact the triggering workflow would never produce (e.g. `ux-research-package` in
  a `ui-only` run) is absent THEN mark that section's `completeness` entry `absent_by_design` with
  a stated reason — without escalating, since this is expected, not an error.
- IF a claim cannot be traced to a supplied source field THEN it is not written — this is
  observation applied directly, not a decision requiring approval.
- IF `target_engines`-equivalent scoping (which sections apply to this workflow type) is
  determinable from `task_assignment.triggering_workflow` alone THEN determine it directly.

## Requires orchestrator routing (not a direct handoff)
- project-delivery-generator never sends `project-delivery-package` directly to `human` or
  `project-lifecycle-manager`. It always returns the artifact to `orchestrator`, which routes it
  per `COLLABORATION_RULES.md`.

## Requires orchestrator / human escalation
- IF a source artifact is supplied but NOT `status: approved` THEN escalate — this skill does not
  compile from a draft or in-review source.
- IF a source artifact the triggering workflow's `workflow.json` would normally have produced by
  this point is entirely missing (not merely absent-by-design for a partial-scope workflow) THEN
  escalate a blocking gap to `orchestrator` rather than compiling an incomplete package silently.
- IF two supplied source artifacts contradict each other (e.g. a `decision-record` states an
  outcome that conflicts with the current `prd` content) THEN escalate the conflict to
  `orchestrator` rather than silently preferring one source over the other.
- IF the Executive Summary cannot be written without exceeding what `business-analysis`/`prd`
  actually state (i.e., the source content is too sparse to summarize meaningfully) THEN record
  this in `open_questions` and escalate rather than inventing supplementary framing.
- IF a producing skill (e.g. `ui-designer`) disputes how this skill represented their content in
  the package THEN the dispute is raised to `orchestrator`, which may request regeneration with
  corrected source mapping — this skill does not defend a citation to the disputing skill
  directly.
- IF a `change-request` revises a source artifact after a `project-delivery-package` was already
  emitted THEN this skill regenerates against the new version rather than patching the existing
  artifact in place, incrementing `version` per `ARTIFACT_RULES.md`.

## Escalation triggers (summary)
- A supplied source artifact not yet `approved`.
- A source artifact structurally missing (not absent-by-design) for the triggering workflow.
- A genuine contradiction between two source artifacts.
- Source content too sparse to synthesize an Executive Summary faithfully.
- A producing skill disputing this skill's representation of their content.
- A `change-request` affecting a previously generated `project-delivery-package`.
