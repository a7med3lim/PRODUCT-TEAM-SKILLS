# Overhauling an Existing Product — `redesign` Workflow

Carries an intentional overhaul of an existing product's UX/UI through re-analysis,
re-architecture, and re-specification, producing a new approved `ui-specification` and Figma
Hand-Off package that **supersedes** the prior ones. Maps to `workflows/redesign/WORKFLOW.md`.
Use this — not `feature-request` — when the change is a deliberate overhaul, not an incremental
addition.

**Worked example:** **DeskDrop**, the desk-booking tool from
[`03-existing-product.md`](./03-existing-product.md), sub-walkthrough A. It went through an
Audit-mode pass a while back and has an approved `ux-decision-record` and `ui-specification` on
file. Usage has grown past what the original booking-flow design anticipated (multi-floor
offices, team-based booking), and the product lead wants a deliberate overhaul, not another
patch.

---

## Step 1 — State the redesign and its reason

**You say:**

> "We want to redesign DeskDrop. It's grown from a single-floor tool to supporting multiple
> office floors and team-based bookings, and the current IA — built for one floor and individual
> bookings — doesn't hold up anymore. We want a deliberate overhaul of the booking flow and
> navigation, not another incremental patch. We have the prior design system and prior
> ux-decision-record / ui-specification on file."

**What happens:** `project-intake` classifies this as project type `redesign`, capturing
`existing_assets` and current `design_system_status`. `orchestrator` maps `redesign` to the
`redesign` workflow, and — because prior `ux-decision-record` / `ui-specification` artifacts
exist for this `project_id` — `project-lifecycle-manager` supplies them as the redesign's
baseline.

## Step 2 — Business analysis, capturing the redesign's own motivation

**What happens:** `business-analyst` produces `business-analysis` — explicitly capturing the
business motivation for *this* redesign (multi-floor/team-based usage outgrowing the original
single-floor IA), which is **not assumed to be identical** to the original product's goals
(`workflows/redesign/WORKFLOW.md`, step 2). Expect goals framed around the new usage pattern, not
a restatement of DeskDrop's original booking-friction goals.

## Step 3 — Design intelligence, possibly with a Strategy addendum

**What happens:** `design-intelligence-analyzer` selects its mode the same way as
`existing-product` (audit or recovery, based on current `design_system_status`) — here, Audit
mode, since a documented system still exists. A redesign commonly runs **Design Strategy Mode**
as an addendum alongside Audit mode to decide whether the platform/UI-library approach itself
should change (e.g., does a flat single-floor list component still make sense once floors are a
first-class concept, or does the whole navigation paradigm need to shift to a floor-first
structure?). `technology-advisor` runs in parallel if warranted.

## Step 4 — Revised PRD, scoped to the redesign

**What happens:** `product-manager` produces a revised `prd` scoped to the redesign — may
reference DeskDrop's prior MVP stages via `project-lifecycle-manager`, but the strategy summary
and feature set are framed around the overhaul (e.g., `feat-floor-first-navigation`,
`feat-team-booking-flow`), not the original individual-booking scope.

### Approval checkpoint — after `prd`

This gate explicitly confirms the redesign's **scope is understood and bounded**
(`workflows/redesign/WORKFLOW.md`, "Human Approval Points") — a redesign can sprawl if scope isn't
pinned down early. Check that the PRD draws a clear line around what's in scope (floor-first
navigation, team booking) versus what isn't (e.g., payment/billing, if DeskDrop has none).

**You say:** `"Approved"` to advance, or push back on scope creep, e.g. `"This is scoping in a
new admin analytics view — that's out of bounds for this redesign, split it into a separate
feature request."`

## Step 5 — UX research, surfacing pain with the *current* UX

**What happens:** `ux-researcher` produces `ux-research-package`, specifically surfacing pain
points with the **current** UX that motivate the redesign — e.g., managers on multi-floor sites
reporting they can't tell which floor a booking is on until they open it, team leads unable to
book a block of adjacent desks in one action.

## Step 6 — New UX decision record, superseding the prior one

**What happens:** `ux-architect` produces a **new** `ux-decision-record` — this is not an update
to the old one the way `feature-request` scopes its changes; it's a full re-architecture (new IA
with floor as a first-class navigation level, new team-booking flow, revised screen inventory).
Once approved, `ux-architect` explicitly supersedes the prior `ux-decision-record` via
`project-lifecycle-manager`.

### Approval checkpoint — after `ux-decision-record`

Review the new IA and flows against the old ones side by side — confirm the floor-first
navigation and team-booking flow actually resolve the pain points from step 5, and that nothing
essential from the old IA (e.g., the admin floor-map editor) got dropped without a replacement.

**You say:** `"Approved"` to advance and trigger the supersession, or send back specifics.

## Step 7 — New UI specification, superseding the prior one

**What happens:** `ui-designer` produces a **new** `ui-specification` — reflecting whatever step
3's Strategy addendum concluded about the platform/component approach — and, once approved,
explicitly supersedes the prior `ui-specification` via `project-lifecycle-manager`. The Figma
Hand-Off package is re-populated from this new specification, not patched.

### Approval checkpoint — after `ui-specification` (final gate)

Final visual/hand-off sign-off on the overhauled design.

**You say:** `"Approved"` to close out. The prior `ux-decision-record` and `ui-specification`
are now marked superseded; the new ones are the current baseline for DeskDrop going forward.

---

## What you end up with

`project-context`, `business-analysis`, `design-intelligence-report`,
`technology-recommendation` (conditional), `prd`, `ux-research-package`, `ux-decision-record`
(supersedes prior), `ui-specification` (supersedes prior), a re-populated Figma Hand-Off package —
per `workflows/redesign/WORKFLOW.md`, "Generated Artifacts." The defining difference from every
other full-pipeline guide in this set is that two of DeskDrop's artifacts explicitly replace
predecessors rather than being produced for the first time or incrementally patched — if you later
need to add a small feature to the redesigned DeskDrop, that's back to
[`04-feature-request.md`](./04-feature-request.md)'s pattern, scoped against this new baseline.
