# Example: Adding CSV Export to a Shipped Reporting Tool

## Scenario

MetricBoard is a shipped internal analytics dashboard (project `proj-metricboard-01`) with an
approved `prd`, `ux-decision-record`, and `ui-specification` already on file — MVP 1 shipped as
version `1.0.0` with real-time charts and a saved-views feature. A sales-ops stakeholder now wants
a small, discrete addition: the ability to export the currently viewed report as a CSV file. This
is a targeted change against an existing product, not a full redesign or a new product.

## User Input

> "On the MetricBoard reports screen, can we add a button to export whatever report the user is
> currently viewing as a CSV file? Sales ops keeps asking for this so they can pull numbers into
> their own spreadsheets. Should be a small add, not a big project."

## Workflow

`project-intake` classifies this as `project_type: "feature_request"` (a discrete addition against
a product that already has an approved `prd`/`ux-decision-record`/`ui-specification` for this
`project_id`), routing to **`workflows/feature-request/`** — the change-request-driven pipeline
that updates only the affected artifacts instead of re-running the full team.
`design-intelligence-analyzer` and `ux-researcher` are **not** invoked by default for this
request, since impact analysis reveals no research or design-system gap.

Skills invoked, in execution order:

1. `project-intake` — updates the existing `project-context` for `proj-metricboard-01` rather
   than starting fresh.
2. `project-lifecycle-manager` — creates `change-request-2` (this project's second change request)
   and performs impact analysis, following the pattern of its worked "Checkout Screen" example.
3. `business-analyst` — **skipped**; impact analysis determines the feature has no non-trivial
   business/risk implications requiring fresh business analysis.
4. `product-manager` — updates `prd` with the new feature, prioritized against existing MVP
   stages. **Human approval gate.**
5. `ux-architect` — updates only the affected portion of `ux-decision-record` (the reports screen
   and its new export action). **Human approval gate.**
6. `ui-designer` — updates only the affected portion of `ui-specification` (new ExportButton
   component instance on the reports screen), reusing existing components/tokens; re-populates
   only the affected Figma Hand-Off stages. **Human approval gate.**
7. `project-lifecycle-manager` — creates the new version once all approvals land.

## Artifacts Produced

1. **`project-context`** (updated) — `existing_assets` updated to note the reports screen is the
   target surface; no change to `project_type` or `design_system_status`.
2. **`change-request-2`** — Title: "Add CSV export to reports screen"; Requested by: Sales Ops
   lead (via orchestrator); Description: add an Export CSV action to the currently-viewed report
   on `scr-report-detail`, downloading the visible report's rows and columns as-is; Target
   artifacts (as understood at intake): `ui-specification`. Impact analysis: affected artifacts
   are `ux-decision-record` (new export action on the report-detail screen) and `ui-specification`
   (new ExportButton component instance, no new screen); affected skills: `ux-architect`,
   `ui-designer`; affected MVP stage: MVP 1 (`status: shipped`); estimated rework scope: small —
   one new button, no new flow branch, no new screen; recommended routing: since MVP 1 is
   `shipped`, route through `product-manager` for a scope decision, then human approval, then
   `ux-architect` and `ui-designer` for the affected-portion updates.
3. **`prd`** (updated, new minor addition) — adds `feat-csv-export` to the prioritized features
   list, linked to a new acceptance criterion: "Given a user is viewing any report, when they
   select Export CSV, then a CSV file matching the currently visible rows and columns downloads
   immediately." Slotted into the already-shipped MVP 1 stage as an approved post-ship addition
   rather than deferred to a future MVP.
4. **`ux-decision-record`** (updated, affected portion only) — `scr-report-detail` entry updated
   to add the Export CSV action to its content blocks; no change to IA, navigation, or other
   screens; UX rule added: export action is disabled (not hidden) when the report has zero rows,
   with a tooltip explaining why.
5. **`ui-specification`** (updated, affected portion only) — `scr-report-detail` component mapping
   gains a `Button` instance (variant: secondary, icon: download) reusing the existing Button
   component and existing `color.primary`/`spacing` tokens verbatim — no new components or tokens
   introduced; UI rule added for the disabled-state tooltip on zero-row reports.
6. **Figma Hand-Off package** (affected stages only) — only stage `05-screen-specifications` is
   updated for `scr-report-detail`; the other eight stages are left untouched since no other
   screen, component, or token changed.

## Final Outputs

The sales-ops stakeholder ends up with an approved, updated `ui-specification` reflecting the new
Export CSV button on `scr-report-detail`, and version `1.1.0` of MetricBoard cut by
`project-lifecycle-manager` once all three approvals land — a minor, additive bump since the
change is non-breaking and doesn't alter any existing behavior. Human approval gates occurred
after the updated `prd` (confirming the export feature is approved for addition to the
already-shipped MVP 1 stage), after the updated `ux-decision-record` (confirming the export
action's placement and disabled-state rule), and after the updated `ui-specification` (final
sign-off on the ExportButton instance before the affected Figma Hand-Off stage was re-populated).
