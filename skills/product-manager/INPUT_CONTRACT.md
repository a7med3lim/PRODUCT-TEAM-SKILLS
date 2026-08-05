# Input Contract — product-manager

## Required Inputs

### `project-context` (from `project-intake`)

The Project Context Artifact. Must include, at minimum: `project_id`, `project_type` (one of the
canonical types: `idea`, `prd`, `existing_product`, `existing_design_system`, `feature_request`,
`redesign`), a description of the request, target platform(s), and any stated timeline/constraint
signals. `product-manager` treats `project_type` as fixed — it does not re-classify.

### `business-analysis` (from `business-analyst`)

The structured business problem: goals, target stakeholders/users, identified risks, and
identified opportunities. This is the strategic source of truth `product-manager` builds the `prd`
from. If absent or if it lacks at least one goal, `product-manager` cannot proceed (see
`DECISION_RULES.md` escalation triggers).

## Optional Inputs

### `design-intelligence-report` (from `design-intelligence-analyzer`)

Present when design context is needed for the project. Carries a `mode` field
(audit / recovery / foundation-creation / strategy). `product-manager` reads it only for hard
feasibility constraints (e.g. platform limitations, existing component coverage) that affect
scope/staging — it does not reinterpret or alter the design content itself.

### `technology-recommendation` (from `technology-advisor`)

Advisory-only technical guidance. When present, `product-manager` evaluates it for product-fit
(cost, timeline, scope impact) and records an accept/reject decision (see `DECISION_RULES.md`).

## Preconditions

- `task-assignment` must have been issued by `orchestrator` naming `product-manager` as the
  invoked skill.
- `project-context` and `business-analysis` must each validate against their own producing skill's
  `OUTPUT_SCHEMA.json` before being accepted here (assumed done upstream, but `product-manager`
  re-validates the subset of fields it depends on per `INPUT_SCHEMA.json`).
- If `project-context.project_type == "prd"`, the prior PRD content referenced by
  `project-context` must be resolvable — if not, `product-manager` treats the project as type
  **`idea`** for the purposes of authoring and flags the discrepancy to `orchestrator`.
