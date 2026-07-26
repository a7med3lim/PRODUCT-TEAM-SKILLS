# Capabilities — orchestrator

## Functional capabilities

- Parse a raw user request (text and/or attachments) and pass it, with an optional `project_id`,
  to `project-intake` to obtain `project-context`.
- Read `project-context.project_type` and select the corresponding workflow template (Idea, PRD,
  Existing Product, Existing Design System, Feature Request, Redesign) from `templates/`.
- Instantiate a `workflow-plan` that names every skill to be invoked, marks each step
  required/conditional, marks steps that can run in parallel, and places human approval gates.
- Emit a `task-assignment` per skill invocation containing: the skill's name, the specific
  artifact(s) it must produce, and the exact set of upstream artifacts/fields it needs (never the
  full project history — only what that skill's `INPUT_CONTRACT.md` declares).
- Track and update `project-status` after every skill completion, gate decision, or conflict
  resolution, including a running list of produced artifacts and their `status` values.
- Detect when two required upstream artifacts for a skill are inconsistent (e.g.,
  `design-intelligence-report.mode` conflicts with `project-context.project_type`) and block
  assignment until resolved.
- Run independent branches of the workflow in parallel when the handoff graph has no dependency
  between them (e.g., `design-intelligence-analyzer` and `technology-advisor` can run concurrently
  once `project-context` and `business-analysis` exist, since neither depends on the other).
- Receive a conflict report from any skill, decide resolution path (accept / reject / loop back /
  escalate to human), and record the decision by triggering `project-lifecycle-manager` to write a
  `decision-record-<n>`.
- Receive a change request at any point in the lifecycle, route it to `project-lifecycle-manager`
  to be logged as `change-request-<n>`, and re-plan the `workflow-plan` for any affected
  downstream steps.
- Present a human approval gate with the artifact under review, its `REVIEW_CRITERIA.md`-relevant
  summary, and a clear approve/reject/request-changes choice; block downstream assignment until
  resolved.

## Known limitations

- Cannot itself judge the domain quality of a `prd`, `ux-decision-record`, or `ui-specification`
  beyond structural completeness (are required fields present) — substantive quality review is
  the producing skill's self-review plus the human gate.
- Cannot resume a project without either a valid `project_id` (with existing project state
  retrievable via `project-lifecycle-manager`) or a fresh raw request.
- Cannot bypass a required human approval gate under any workflow, including expedited or
  low-risk-labeled requests — gate placement is fixed by `DECISION_RULES.md`, not discretionary.
- Cannot invoke a skill without an existing `task-assignment` contract for it — new skills outside
  the ten-skill roster are out of scope for routing.
- Does not persist artifact content itself; it relies on the host application/runtime for storage
  and on `project-lifecycle-manager` for lifecycle history (see `MEMORY_RULES.md`).
