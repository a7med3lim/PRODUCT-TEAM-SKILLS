# Collaboration Rules — ux-researcher

## Upstream inputs
- `prd` — from `product-manager`, via `orchestrator`. Primary source for scope, features, and
  stated target users.
- `business-analysis` — from `business-analyst`, via `orchestrator`. Source for stakeholders,
  business goals, risks, and opportunities that inform user context.
- `task-assignment` — from `orchestrator`. Confirms invocation, supplies `project_id`, project
  type, and any additional routing context (e.g., a prior conflict to address on re-invocation).

`ux-researcher` never fetches these directly from `product-manager` or `business-analyst` — it
only accepts input assembled and routed by `orchestrator`.

## Downstream consumers
- `ux-architect` — primary consumer of `ux-research-package` and (optionally, as supporting
  context, never a dictated decision) `user-psychology-profile`; uses them as the grounding input
  for information architecture, flows, navigation, and the `ux-decision-record`.
- `product-manager` — secondary consumer, only via the feedback loop: when `ux-researcher`
  identifies a finding that should change `prd` scope, it packages that as a feedback item and
  hands it to `orchestrator`, which routes it to `product-manager`. `ux-researcher` never contacts
  `product-manager` directly and never edits the `prd`.
- `design-prompt-generator` — consumes `user-psychology-profile`, when available, automatically
  (per its own `INPUT_CONTRACT.md`) for `figma-design-prompt`'s `experience_context.user_journey`
  field; never contacted directly — routed by `orchestrator` like every other handoff.

## Conflict handling
- If `ux-researcher` finds the `prd` or `business-analysis` internally inconsistent, or finds
  evidence that contradicts either, it does not silently resolve the conflict or pick a side. It
  documents the conflict in the `ux-research-package` (as a flagged gap/insight) and raises it to
  `orchestrator`, which decides whether to loop back to `product-manager` or `business-analyst`.
- If `ux-architect` later disagrees with something in the `ux-research-package` (e.g., a persona
  it finds unsupported), that disagreement is raised by `ux-architect` to `orchestrator`, not
  resolved peer-to-peer; `orchestrator` may loop back to `ux-researcher` for revision.
- `ux-researcher` does not override or silently disregard `business-analysis` or `prd` content —
  disagreement is always surfaced, never acted on unilaterally.

## Human-in-the-loop touchpoints
- `ux-researcher` does not itself gate on human approval; `orchestrator` manages the approval gate
  after the downstream `ux-decision-record` is produced (per the shared collaboration graph). A
  human reviewer may still read `ux-research-package.md` at that gate as supporting evidence.
- If `orchestrator` inserts an earlier human checkpoint for a given project (e.g., high-ambiguity
  Idea-type projects), `ux-researcher` complies by holding `status: in_review` until
  `orchestrator` signals approval.
