# Input Contract — ui-designer

## Required inputs

- **`task-assignment`** (from `orchestrator`) — the invocation envelope; must include `project_id`
  and references to the artifacts below.
- **`ux-decision-record`** (from `ux-architect`) — must have `status == "approved"`. Must contain a
  non-empty screen inventory, navigation structure, user flows, and UX rules. Without an approved
  record, `ui-designer` cannot proceed (see DECISION_RULES.md).
- **`design-intelligence-report`** (from `design-intelligence-analyzer`) — must have `status ==
  "approved"` and a recognized `mode` (`audit` or `foundation-creation`). Must contain either:
  - (audit) a documented inventory of existing components and tokens, or
  - (foundation-creation) an approved Foundation Strategy defining the component vocabulary, token
    set, and visual direction.
  Must also carry applicable accessibility guidance (referencing `knowledge/accessibility`).

## Optional inputs

- **`technology-recommendation`** (from `technology-advisor`) — informs which UI component library's
  components are available (e.g., shadcn/ui, Material UI, Ant Design). Optional because
  `technology-advisor` is only invoked when technology context is missing; if absent and
  `mode == "foundation-creation"`, the Foundation Strategy's own vocabulary is authoritative. If
  absent and `mode == "audit"`, the existing system's documented stack in
  `design-intelligence-report` is authoritative.
- **`business-analysis`** (from `business-analyst`, passed through via `task-assignment`) — used only
  for condensed context in Figma Hand-Off stage `01-business-context`; not used to make design
  decisions.
- **`prd`** (from `product-manager`, passed through) — used only for condensed context and brand/
  product framing; screen-level requirements are read from `ux-decision-record`, not re-derived from
  the PRD.

## Preconditions

- `ux-decision-record.status == "approved"`.
- `design-intelligence-report.status == "approved"` and `mode` is one of `audit` /
  `foundation-creation`.
- `project_id` is consistent across all supplied artifacts.
- If any precondition fails, `ui-designer` halts and escalates to `orchestrator` rather than
  producing partial output (see DECISION_RULES.md, WORKFLOW.md step 1).
