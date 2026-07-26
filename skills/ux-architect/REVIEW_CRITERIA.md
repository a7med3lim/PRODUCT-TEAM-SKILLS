# Review Criteria — ux-architect

Criteria `orchestrator` or a human reviewer applies to approve or reject a `ux-decision-record`.

## Approve When

- Every feature/user story in the consumed `prd` is either represented by a `user_flows` entry or
  explicitly excluded with stated rationale.
- `screen_inventory` has zero orphan screens (no owning flow) and zero dangling references (a flow
  or nav element pointing to a screen id not in the inventory).
- `information_architecture` covers all objects implied by the `prd` and aligns with
  `ux-research-package` terminology/mental models where research speaks to it.
- `navigation` is complete enough that every screen in `screen_inventory` is reachable — no
  unreachable screens.
- `ux_rules` covers, at minimum: error handling, empty states, loading states, and validation
  timing for every flow that has a state where these apply.
- Where `design-intelligence-report.mode == "audit"` was supplied, navigation/IA reuses the
  existing pattern rather than reinventing it.
- All required tracking fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`,
  `status`) are present and correctly valued.
- `.md` and `.json` projections match in content; `.json` is valid against `OUTPUT_SCHEMA.json`.
- No placeholder language, no visual/styling content leaking into what should be structural
  content.

## Reject When

- Any PRD feature has no flow and no stated exclusion rationale.
- Any orphan screen or dangling flow/nav reference exists.
- A flow or UX rule cannot be traced to a `prd` requirement or `ux-research-package` finding.
- An existing product's navigation/IA pattern (per `design-intelligence-report` audit mode) was
  silently redesigned instead of reused.
- The record contains visual/styling decisions that belong to `ui-designer`.
- Required tracking fields are missing or `status` is inconsistent with the review stage.

## Reviewer Action on Rejection

`orchestrator` returns the artifact to this skill with the specific unmet criterion identified;
this skill re-enters `WORKFLOW.md` at the relevant step, not from scratch.
