# Example: FieldSync — Reconciling a Supplied PRD With Staged MVPs

## Scenario

A field-services company's product lead has already written a PRD for FieldSync, a mobile-first
tool for dispatching technicians to job sites, tracking job status, and capturing customer
signatures on completion. The PRD already stages the work as MVP1 through MVP4. There is no
existing product yet and no documented design system — the PRD is the starting artifact, and the
team wants it carried through design without redoing the product-definition work.

## User Input

> "Attached is our PRD for FieldSync, a dispatch and job-tracking app for our field technicians.
> We've already broken it into four MVP stages — MVP1 is core dispatch and job status, MVP2 adds
> signature capture, MVP3 adds technician GPS check-in, and MVP4 adds customer SMS notifications.
> Please don't redo the product strategy — just validate it against a real design/UX lens and
> take it through to something a designer can build in Figma."

## Workflow

`project-intake` classifies this as `project_type: "prd"` (a PRD document is supplied as input),
routing to **`workflows/existing-prd/`** — the pipeline that carries a supplied PRD through UX and
UI design, skipping product-definition work already done outside the system.
`project-context.design_system_status` is `none` (no existing product or design system
referenced), so `design-intelligence-analyzer` runs in **foundation-creation** mode.

Skills invoked, in execution order:

1. `project-intake` — produces `project-context`, capturing the supplied PRD content.
2. `business-analyst` — produces `business-analysis` (still required, even with a PRD supplied,
   to ground design-intelligence-analyzer and give ux-researcher business context).
3. `design-intelligence-analyzer` (mode: **foundation-creation**, parallel with step 4) —
   produces `design-intelligence-report`.
4. `technology-advisor` (conditional) — produces `technology-recommendation`.
5. `product-manager` — reconciles the supplied PRD against `business-analysis` and
   `design-intelligence-report`, normalizing it into the system's `prd` artifact shape (already
   MVP1-4 staged, so no re-staging needed). **Human approval gate.**
6. `ux-researcher` — produces `ux-research-package`.
7. `ux-architect` — produces `ux-decision-record`. **Human approval gate.**
8. `ui-designer` — produces `ui-specification` and populates the Figma Hand-Off package. **Human
   approval gate.**

## Artifacts Produced

1. **`project-context`** — `project_type: prd`; supplied PRD content captured verbatim
   (dispatch, job tracking, signature capture, GPS check-in, SMS notifications staged MVP1-4);
   `design_system_status: none`; platform: mobile-first (iOS/Android field technician app).
2. **`business-analysis`** — problem: dispatchers currently coordinate technician assignments by
   phone call and paper job sheets, causing scheduling conflicts and lost proof-of-completion
   records; goals: eliminate double-booked jobs, create a digital completion record; stakeholders:
   dispatchers, field technicians, customers, billing.
3. **`design-intelligence-report`** (mode: foundation-creation) — grounds a new mobile-first
   foundation suited to outdoor, on-the-go use: high-contrast palette for sunlight readability,
   large touch targets (56px minimum, above the standard 44px, given gloved/one-handed use),
   offline-tolerant status indicators.
4. **`technology-recommendation`** — recommends a cross-platform mobile framework (React Native)
   with offline-first local storage for job data given field connectivity gaps; paired with
   Reason/Alternative/Trade-offs.
5. **`prd`** — reconciled from the supplied PRD: Product Strategy Summary unchanged in intent,
   normalized into the system's format; prioritized features `feat-job-dispatch`,
   `feat-job-status-tracking`, `feat-signature-capture`, `feat-gps-checkin`,
   `feat-sms-notification`; MVP stages preserved as supplied — MVP 1 (dispatch + job status:
   `feat-job-dispatch`, `feat-job-status-tracking`), MVP 2 (`feat-signature-capture`), MVP 3
   (`feat-gps-checkin`), MVP 4 (`feat-sms-notification`); user stories added for each feature
   with acceptance criteria, since the supplied PRD had features but not fully-specified stories.
6. **`ux-research-package`** — synthesized persona "Field Tech Jordan" (works outdoors, often
   one-handed while carrying equipment, unreliable cell signal at job sites); pain point:
   existing paper job sheets get lost or smudged before a signature can be captured.
7. **`ux-decision-record`** — IA with `Today's Jobs`, `Job Detail`, `Completion` sections; flow
   `flow-complete-job` (arrive → update status to in-progress → complete work → capture signature
   → mark complete, works offline with sync-on-reconnect); screen inventory:
   `scr-job-list`, `scr-job-detail`, `scr-signature-capture`, `scr-checkin-map` (MVP 3); UX rules
   for offline states (queued-for-sync indicator) and confirmation (completion requires signature
   before status can be marked done).
8. **`ui-specification`** — visual direction "high-visibility, glanceable, works in bright
   sunlight"; component mapping for `scr-job-list` (List, StatusBadge) and
   `scr-signature-capture` (SignaturePad, Button); design tokens including
   `color.status.in-progress` (#D97706), `color.status.complete` (#16A34A), sized for the 56px
   minimum touch target rule; UI rules for SignaturePad (must render legibly on both light and
   dark ambient conditions, retry-if-empty validation).
9. **Figma Hand-Off package** — stages `00`-`08` populated for MVP 1 and MVP 2 scope
   (`scr-job-list`, `scr-job-detail`, `scr-signature-capture`), with stage
   `01-business-context` explicitly noting the reconciliation from the originally supplied PRD.

## Final Outputs

The product lead ends up with an approved `ui-specification` and populated Figma Hand-Off package
covering the MVP 1 and MVP 2 screens (`scr-job-list`, `scr-job-detail`, `scr-signature-capture`),
plus a reconciled `prd` that preserves their original MVP1-4 staging while adding the fully
fleshed-out user stories and acceptance criteria the source PRD lacked. Human approval gates
occurred after the reconciled `prd` (explicit sign-off that it faithfully represents the supplied
source PRD, with staging unchanged), after the `ux-decision-record` (flow and offline-behavior
sign-off), and after the `ui-specification` (final visual and hand-off sign-off).
