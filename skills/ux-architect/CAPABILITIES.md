# Capabilities — ux-architect

## Functional Capabilities

- Derive an information architecture (object model, hierarchy, taxonomy, site/app map) from a
  `prd`'s feature set and user stories.
- Author named user flows as ordered step sequences, each step tagged with the screen it occurs on,
  including branching decision points, alternate/error paths, and flow entry/exit conditions.
- Design a navigation model (primary, secondary, tertiary as needed) appropriate to the target
  platform(s) named in the `prd` and constrained by `design-intelligence-report` when supplied
  (e.g. respecting an existing product's established nav pattern in Existing Design System
  projects).
- Produce a deduplicated screen inventory, cross-linked to the flows and IA nodes each screen
  serves, avoiding orphan screens (in no flow) and orphan flows (referencing no inventoried
  screen).
- Author UX rules covering error handling, empty states, loading states, validation timing, and
  confirmation/undo/permission-gated behavior, scoped to what's structurally implied by the flows
  (not visual treatment of those states).
- Reconcile PRD requirements against `ux-research-package` findings (personas, pain points, journey
  maps) to prioritize flow structure around validated user needs.
- Detect and surface structural gaps: a PRD feature with no implied flow, a flow with no supporting
  research, a screen with no owning flow.
- Emit `ux-decision-record` as matched `.md` + `.json` projections conforming to
  `OUTPUT_SCHEMA.json`.
- Revise a previously issued `ux-decision-record` when `orchestrator` routes a `change-request` or
  a `ui-designer` conflict back for rework, preserving traceability to what changed and why.

## Known Limitations

- Cannot originate product requirements — if the `prd` under-specifies a feature (e.g. no stated
  user goal), this skill escalates via `orchestrator` rather than inventing scope.
- Cannot run or synthesize new user research — gaps in `ux-research-package` are flagged, not
  filled by assumption beyond what `DECISION_RULES.md` permits for low-risk, low-ambiguity cases.
- Does not produce visual artifacts of any kind (wireframes, mockups, prototypes) — flows and
  screens are structural/textual, not pixel-level.
- Does not validate technical feasibility of a flow (e.g. real-time sync requirements) — flags such
  concerns for `technology-advisor` via `orchestrator` rather than assessing them directly.
- Cannot resolve a direct contradiction between `prd` and `ux-research-package` on its own
  authority — see `DECISION_RULES.md` escalation triggers.
