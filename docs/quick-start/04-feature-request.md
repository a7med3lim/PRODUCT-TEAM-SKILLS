# Adding a Feature to an Existing Project — `feature-request` Workflow

Adds or changes a discrete piece of functionality on a project the system already knows, with
minimal overhead — using `project-lifecycle-manager`'s change-request mechanism instead of a full
re-run of every skill. Maps to `workflows/feature-request/WORKFLOW.md`.

This guide assumes you've already been through [`01-first-project.md`](./01-first-project.md):
**ShiftSync**, the shift-scheduling app, has an approved `prd`, `ux-decision-record`, and
`ui-specification` for MVP 1 (`feat-weekly-schedule-builder`, `feat-staff-shift-view`), already
shipped as version `1.0.0`.

---

## Step 1 — State the change

**You say:**

> "On ShiftSync, managers keep asking for a way to duplicate last week's schedule as a starting
> point instead of building each week from scratch. Add a 'Copy from last week' action on the
> schedule builder."

**What happens:** `orchestrator` invokes `project-intake`. Because this `project_id` already has
a `project-context`, intake **updates** it rather than starting fresh, classifying the request as
project type `feature_request`. `orchestrator` maps `feature_request` to the `feature-request`
workflow.

## Step 2 — Change request and impact analysis

**What happens:** `project-lifecycle-manager` creates `change-request-1` (ShiftSync's first
change request) and performs impact analysis — which existing artifacts, screens, and flows this
touches. This follows the same shape as the worked "Checkout Screen" example in
`skills/project-lifecycle-manager/examples/example-checkout-change.md`: expect the impact
analysis to name affected artifacts (`ux-decision-record` — new action on the schedule-builder
screen and a new "copy applied" state; `ui-specification` — a new button/action component;
possibly `prd` — a new acceptance criterion), affected skills (`ux-architect`, `ui-designer`,
and `product-manager` if scope is non-trivial), the affected MVP stage (MVP 1, status `shipped`),
and an estimated rework scope (small — one new action, one new state, no new screen). Because MVP
1 is already shipped, this requires a human approval gate before rework is routed — you'll see
`change-request-1.status: in_review` pending that.

## Step 3 — Business analysis (conditional — skipped here)

**What happens:** `business-analyst` only runs if the feature has non-trivial business/risk
implications. "Copy from last week" is a small usability addition with no new risk surface, so
`orchestrator` skips this step — you won't see a new `business-analysis` produced. (If the
feature had touched, say, payroll data, this step would run.)

## Step 4 — Updated PRD

**What happens:** `product-manager` updates `prd` with the new feature
(`feat-copy-previous-schedule`), prioritized against the existing MVP stages. For a small addition
like this, expect it slotted into the current MVP as an added acceptance criterion rather than a
new MVP stage.

### Approval checkpoint — after updated `prd`

Read the added acceptance criterion and confirm it captures what you actually asked for (e.g.,
does "copy" mean staff assignments carry over too, or just the shift slots?).

**You say:** `"Approved"` to advance, or clarify, e.g. `"Copy should bring over shift slots only,
not staff assignments — managers still need to re-assign each week."` `product-manager` revises.

## Step 5 — Updated UX decision record (scoped)

**What happens:** `ux-architect` updates **only the affected portions** of `ux-decision-record` —
the new "Copy from last week" action on the schedule-builder screen, and what happens when it's
used (e.g., confirmation state if the current week already has shifts entered, so the copy
doesn't silently overwrite work in progress). It does not re-touch the rest of the IA or
unrelated flows.

### Approval checkpoint — after updated `ux-decision-record`

Check the overwrite-confirmation behavior specifically — this is the part most likely to surprise
a manager if it's wrong.

**You say:** `"Approved"` or flag it, e.g. `"Needs a clear warning if copying would overwrite
shifts already entered this week."`

## Step 6 — Updated UI specification (scoped)

**What happens:** `ui-designer` updates only the affected portions of `ui-specification` — the
new action/button and its states — reusing existing components and tokens from ShiftSync's
current system rather than introducing new ones. Only the affected Figma Hand-Off stages are
re-populated, not the whole package.

### Approval checkpoint — after updated `ui-specification` (final gate)

**You say:** `"Approved"` to close out.

## Step 7 — New version

**What happens:** Once all three approvals land, `project-lifecycle-manager` finalizes
`change-request-1` (`cr_status: applied`, with `resolution.decided_by`, `decision_at`, and
`outcome_notes`), records a `decision-record` for the scope decision, and cuts a new version —
e.g. `1.0.0` → `1.1.0` (minor, additive, non-breaking), with an `approval-log` entry for the
shipped-stage change and a `mvp-plan.version_history` entry summarizing the change.

---

## What you end up with

`project-context` (updated), `change-request-1`, `prd` (new version), `ux-decision-record` (new
version), `ui-specification` (new version), and the affected Figma Hand-Off stages (updated) — per
`workflows/feature-request/WORKFLOW.md`, "Generated Artifacts." Note `ux-researcher` and
`design-intelligence-analyzer` did not run at all in this pass — they're only added back if impact
analysis in step 2 had surfaced a research or design-system gap.
