# Your First Project — `new-product` Workflow

Walks a raw product idea through the full pipeline to an approved, Figma-hand-off-ready UI
specification. This is the greenfield entry point: no existing PRD, product, or design system is
supplied. Maps to `workflows/new-product/WORKFLOW.md` and `workflows/new-product/workflow.json`.

**Worked example:** a small B2B SaaS tool called **ShiftSync** — a shift-scheduling app for
managers of hourly retail/restaurant teams, so managers can build a week's schedule and staff can
see and swap shifts, in under five minutes a week instead of a spreadsheet.

---

## Step 1 — State the idea

**You say:**

> "I want to build ShiftSync, a web app that helps retail and restaurant managers build weekly
> staff schedules and lets hourly staff view their shifts and request swaps. Managers are our
> primary users; staff are secondary. Web only for now, no existing product or design system."

**What happens:** `orchestrator` receives the raw request and invokes `project-intake` first.
Intake classifies this as project type `idea` (no PRD, no existing product, no design system
supplied), captures your stated goal, target users, and platform preference into `project-context`
, and hands it back to `orchestrator`. `orchestrator` maps `idea` to the `new-product` workflow
(`architecture/workflow-map.md`, Selection Logic step 2) and builds a `workflow-plan`.

No approval gate here — this step just establishes the record. You'll see a short
`project-status` confirming: project type `idea`, workflow `new-product`, next skill
`business-analyst`.

## Step 2 — Business analysis

**What happens:** `orchestrator` issues a `task-assignment` to `business-analyst`, which reads
`project-context` and produces `business-analysis` — the problem statement (managers lose hours a
week to manual scheduling and shift-swap chasing over text), business goals (reduce
schedule-build time, reduce no-shows caused by mishandled swaps), stakeholders (managers, hourly
staff, franchise owners), risks, and opportunities. No action needed from you yet; this feeds the
next two steps.

## Step 3 — Design intelligence and technology recommendation (parallel)

**What happens:** Because this is a from-scratch idea with no design system, `design-intelligence-
analyzer` runs in **foundation-creation mode**, grounded in `business-analysis`, the stated
platform (web), industry knowledge, and accessibility rules — it produces `design-intelligence-
report`. Since `project-context` doesn't specify a technology stack, `technology-advisor` runs in
parallel and produces `technology-recommendation` (e.g., a component-driven web framework with a
mature accessible table/grid pattern, given the schedule-grid-heavy UI). Neither depends on the
other's output (`architecture/workflow-map.md`, "Parallel Execution"). Still no approval gate —
these are advisory inputs to `product-manager`.

## Step 4 — PRD

**What happens:** `product-manager` consumes `business-analysis`, `project-context`,
`design-intelligence-report`, and `technology-recommendation`, and produces `prd`: a product
strategy summary, a prioritized feature list, an MVP 1–4 staged plan, user stories with
acceptance criteria, and a recorded accept/reject decision on the technology recommendation. For
ShiftSync, expect something like:

- MVP 1: `feat-weekly-schedule-builder`, `feat-staff-shift-view` — prove a manager can build and
  publish a week's schedule and staff can see it, in under five minutes.
- MVP 2: `feat-shift-swap-requests` — staff-initiated swap requests with manager approval.
- MVP 3+: notifications, multi-location support, reporting.

### Approval checkpoint — after `prd`

Read the PRD's Product Strategy Summary, Prioritized Features, and MVP Plan. Check that MVP 1
matches what "done" should mean for a first release, and that no feature you consider essential
got deferred silently.

**You say:** `"Approved"` to advance, or, to send it back: `"Not yet — feat-shift-swap-requests
needs to be in MVP 1, not MVP 2; managers won't adopt this if staff can't self-serve swaps from
day one."` `product-manager` revises `prd` and re-presents it; the gate holds until you approve.

## Step 5 — UX research

**What happens:** Once `prd` is approved, `orchestrator` routes to `ux-researcher`, which
consumes `prd` and `business-analysis` and produces `ux-research-package`: synthesized user needs,
personas (e.g., "Dana, a restaurant shift manager juggling 15 hourly staff on a paper schedule
today"), pain points, and confidence-tagged research insights. No approval gate here — it feeds
`ux-architect` directly.

## Step 6 — UX decision record

**What happens:** `ux-architect` consumes `prd`, `ux-research-package`, and
`design-intelligence-report`, and produces `ux-decision-record`: information architecture (e.g.,
top-level nav of Schedule / Team / Swap Requests), user flows (build-a-week, request-a-swap,
approve-a-swap), screen inventory, and UX rules for error/empty/loading states, validation, and
confirmation/undo (e.g., what happens if a manager tries to publish a schedule with an uncovered
shift).

### Approval checkpoint — after `ux-decision-record`

Read the screen inventory and the two or three core flows end to end. Check the navigation
structure matches how a manager would actually think about their week, and that edge cases (empty
schedule, no staff added yet, swap request with no eligible covering staff) are addressed, not
skipped.

**You say:** `"Approved"` to advance, or send back specific flow/screen concerns, e.g. `"The
swap-approval flow needs an explicit 'no eligible replacement' state — right now it just goes
blank."` `ux-architect` revises and re-presents; the gate holds until approved.

## Step 7 — UI specification and Figma hand-off

**What happens:** `ui-designer` consumes `ux-decision-record`, `design-intelligence-report`, and
`technology-recommendation`, and produces `ui-specification` — visual direction, component
mapping (e.g., the schedule grid as a reusable component), screen specs, and design tokens, all
traceable back to `design-intelligence-report`. Once approved, `ui-designer` also populates the
Figma Hand-Off package (`templates/figma-hand-off/00`–`08`), the build-ready package for external
Figma tooling.

### Approval checkpoint — after `ui-specification` (final gate)

Review the visual direction and screen specs against the approved `ux-decision-record` — this is
the sign-off before hand-off packaging is finalized.

**You say:** `"Approved"` to close out this phase. `project-lifecycle-manager` records the
approval in `approval-log` and the Figma Hand-Off package is finalized as build-ready.

---

## What you end up with

For the ShiftSync example, once every gate this guide walks through is cleared: `project-context`,
`business-analysis`, `design-intelligence-report`, `technology-recommendation`, `prd`,
`ux-research-package`, `ux-decision-record`, `ui-specification`, and a populated Figma Hand-Off
package — the same set listed under "Generated Artifacts" in
`workflows/new-product/WORKFLOW.md`. Cross-check any artifact's shape against
`artifacts/registry/artifact-registry.md`. (This guide narrates approval checkpoints after `prd`,
`ux-decision-record`, and `ui-specification`; see
[Governance and Approval](../concepts/governance-and-approval.md) for the full five-gate model,
which also gates `business-analysis` and `ux-research-package`.)

Next: if you later need to add a discrete feature to this same project, see
[`04-feature-request.md`](./04-feature-request.md), which assumes a project that has already been
through this guide.
