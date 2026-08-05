# Input Contract — ux-researcher

## Required inputs
- **`prd`** (from `product-manager`, via `orchestrator`'s `task-assignment`): the product
  requirements document artifact (`.json` projection consumed programmatically, `.md` available
  for reference). Must include, at minimum, product goals, feature list/scope, and any stated
  target-user description.
- **`project_id`**: the active project's identifier, supplied via `task-assignment`, used to tag
  the emitted `ux-research-package`.
- **`project_type`**: one of the canonical project types (`idea`, `prd`, `existing_product`,
  `existing_design_system`, `feature_request`, `redesign`), supplied via `project-context` /
  `task-assignment`. Informs how much the researcher can assume about existing users (e.g.,
  `existing_product` implies real usage context may be referenced if supplied, even though no live
  research is conducted here).

## Optional inputs
- **`business-analysis`** (from `business-analyst`, via `orchestrator`): strongly recommended.
  When present, informs persona context, stakeholder-driven needs, and risk-aware pain points. When
  absent, `ux-researcher` proceeds on `prd` alone per `DECISION_RULES.md`, with reduced confidence
  noted explicitly in the output.
- **`design-intelligence-report`**: if available, may supply prior UX/UI patterns or constraints
  relevant to user context (e.g., existing product's known usability issues in audit mode).
- **Knowledge packs**: references into `knowledge/industries` and `knowledge/accessibility` (or
  equivalent supplied context) usable to ground insights in domain and accessibility norms.
- **Prior-project memory**: `project-lifecycle-manager` records for the same `project_id` on
  re-invocation (e.g., a prior `ux-research-package` version, a `change-request` prompting
  revision). See `MEMORY_RULES.md` for scoping.

## Preconditions
- `prd` must be present and valid against `product-manager`'s `OUTPUT_SCHEMA.json` shape (i.e.,
  well-formed per the artifact rule: carries `artifact_type`, `skill`, `version`, `project_id`,
  `created_at`, `status`).
- `task-assignment` must identify this invocation as the `ux-researcher` step in the pipeline
  (post-`prd`, pre-`ux-architect`).
- If `prd` is missing, malformed, or fails schema validation, `ux-researcher` halts and reports the
  gap to `orchestrator` rather than proceeding — see `DECISION_RULES.md`.

## Full machine-readable shape
See `INPUT_SCHEMA.json` (JSON Schema draft 2020-12) for the exact structure this skill expects to
receive from `orchestrator`.
