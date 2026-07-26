# Input Contract — business-analyst

## Required input
- **`project_context`** (object, from `project-intake`'s `project-context` artifact) — must
  include at minimum:
  - `project_id` — stable identifier for the project.
  - `project_type` — one of the six canonical project types: `idea`, `prd`, `existing_product`,
    `existing_design_system`, `feature_request`, `redesign`.
  - `raw_request` — the original request text/description as captured at intake.
  - `industry` or `domain` — the business/industry context, if known.
- **`task_assignment`** (object, from `orchestrator`) — the invocation envelope identifying which
  project/task this run addresses and any orchestrator-supplied routing metadata.

## Optional input
- `existing_prd` — full or partial PRD text/object, when `project_type` is `prd` or the project
  already has documentation (supplied inside `project_context` if present).
- `existing_product_summary` — description of the current product, when `project_type` is
  `existing_product`, `existing_design_system`, `feature_request`, or `redesign`.
- `prior_business_analysis` — a previous `business-analysis` artifact, supplied on re-invocation
  (e.g., following a `change-request`).
- `change_request` — a `change-request-<n>` artifact from `project-lifecycle-manager`, when this
  run is triggered by a change rather than a fresh assignment.
- `stakeholder_hints` — any stakeholder names/roles already known from intake conversation.
- `known_metrics` — any quantitative baselines or targets already supplied by the requester.

## Preconditions
- `project-intake` has already run and produced `project-context`; the Business Analyst never
  classifies project type itself.
- `orchestrator` has authenticated/authorized the invocation via `task-assignment`; the Business
  Analyst does not accept input that did not arrive through `orchestrator`.
- If `project_context.project_type` is missing or `raw_request` is empty, this is a blocking gap:
  the Business Analyst halts and escalates to `orchestrator` per `DECISION_RULES.md` rather than
  proceeding on assumptions.
