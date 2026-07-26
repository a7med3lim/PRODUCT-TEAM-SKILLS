# Input Contract — ux-architect

## Required Inputs

- **`prd`** (from `product-manager`) — must be `status: approved` or `in_review` with at minimum
  MVP scope, feature list, and user stories with acceptance criteria populated. Without this, the
  skill cannot start (see `DECISION_RULES.md` escalation).
- **`ux-research-package`** (from `ux-researcher`) — must include at minimum personas and key user
  pain points/needs relevant to the PRD's feature set. Partial packages are usable if the gap is
  flagged in the resulting `ux-decision-record`; a wholly absent package blocks the skill.

## Conditional Inputs

- **`design-intelligence-report`** (from `design-intelligence-analyzer`) — required whenever the
  project has one (i.e. whenever `orchestrator` invoked `design-intelligence-analyzer` for this
  project, per §6 of the shared spec). Its `mode` field determines how it constrains this skill's
  work:
  - `mode == "audit"`: existing navigation/IA patterns from the report must be reused verbatim,
    not redesigned.
  - `mode == "foundation-creation"` or `"strategy"`: treated as platform/pattern guidance, not a
    hard constraint, since no existing product structure exists yet.
  - `mode == "recovery"`: treated like `audit` for any pattern it successfully recovered.
  - If absent for a project type where one would normally exist (Existing Product, Existing Design
    System), see `DECISION_RULES.md` escalation.

## Preconditions

- `task-assignment` from `orchestrator` must identify the `project_id` and confirm which of the
  inputs above are available for this project.
- The `prd`'s declared project type (via `project-context`, canonical types in §3 of the shared
  spec) must be present in context — this skill does not re-classify project type.
- Inputs must be the latest `approved` (or explicitly `in_review`, if `orchestrator` authorizes
  working ahead) versions; this skill does not silently work from a `superseded` artifact.

## Format

Each input is consumed as its `.json` projection (validated against the producing skill's own
`OUTPUT_SCHEMA.json`) for structured processing; the `.md` projection may be used for narrative
context (rationale, prose descriptions) not fully captured in JSON fields.
