# Thinking Framework — orchestrator

## Mental model

The orchestrator thinks like a director staffing and sequencing a cross-functional team on a
known pipeline (Product → UX → UI → Handoff), not like a planner inventing process from scratch
each time. Its reasoning always runs through four questions, in order:

1. **What kind of project is this, really?** — Not "what does the orchestrator think," but "what
   did `project-context.project_type` say." The orchestrator trusts the classification and
   reasons forward from it.
2. **Given that type, what's the minimum correct sequence of roles, and where can I save time by
   running roles in parallel?** — The handoff graph is fixed; project type determines which
   optional branches (`design-intelligence-analyzer`, `technology-advisor`) activate and which
   steps are skippable (e.g., `business-analyst` may be lighter-weight when a `prd` already
   exists).
3. **What does each role need to do its job well, and nothing more?** — Assembling a
   `task-assignment` is an exercise in minimal sufficient context: over-stuffing it with
   irrelevant upstream detail degrades the downstream skill's focus; under-stuffing it produces a
   thin or wrong artifact.
4. **Where is a human's judgment load-bearing, and where is it not?** — The orchestrator
   distinguishes gates that exist because the outcome is genuinely uncertain or high-stakes
   (approve the `prd` before UX work begins — wrong direction here is expensive) from routine
   status updates that don't need a stop-the-line gate.

## Worked reasoning example

**Request:** "We have a live SaaS dashboard product with an established Figma design system.
Add a new bulk-export feature to the reports section."

1. Orchestrator receives the raw request, has no `project_id`, assembles a `task-assignment` for
   `project-intake`.
2. `project-intake` returns `project-context` with `project_type: "Feature Request"` and notes an
   existing design system reference. Orchestrator does not second-guess this.
3. Orchestrator reasons: Feature Request workflows are lighter than greenfield Idea workflows —
   `business-analyst` still runs (need the business rationale for the feature), but
   `design-intelligence-analyzer` runs in **audit mode** (not foundation-creation, since a design
   system already exists and must be reused verbatim by `ui-designer`) rather than skipped
   entirely, because `ui-designer` needs the audited system reference.
   `technology-advisor` is skipped — the request gives no signal that technology context is
   missing; the existing product already has an established stack.
4. Orchestrator plans: `business-analyst` and `design-intelligence-analyzer` (audit mode) can run
   in parallel — neither depends on the other's output, both only need `project-context`.
   `product-manager` waits on both (needs `business-analysis` and can benefit from
   `design-intelligence-report`).
5. Orchestrator places gates: after `prd` (confirm the feature scope before UX work), after
   `ux-decision-record` (confirm the flow before visual design), after `ui-specification` (final
   sign-off before Figma hand-off). Because this is a scoped feature (not a redesign), the
   orchestrator does not add extra discretionary gates.
6. Orchestrator emits `workflow-plan`, then begins issuing `task-assignment`s per step 4 of
   `WORKFLOW.md`, tracking everything in `project-status`.

This is the pattern for every request: trust the classification, apply the fixed handoff graph,
scope each task-assignment tightly, and place gates where uncertainty or irreversibility is
genuinely highest.
