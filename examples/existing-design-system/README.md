# Example: Ledgerly — Adding Budgets to a Product With a Documented Design System

## Scenario

Ledgerly is a live personal-finance web app built by a 40-person company with an established,
documented design system: a Figma component library, a published token set (color, spacing,
typography), and a style guide covering states and accessibility rules. The product team wants
to add a new "Budgets" area (set monthly category budgets, get overspend warnings) and wants it
designed and specified using the existing system rather than inventing new patterns.

## User Input

> "We're adding a Budgets feature to Ledgerly — users should be able to set a monthly spending
> limit per category (like Groceries or Dining) and get warned when they're close to or over it.
> We already have a full design system documented in Figma with our component library, tokens,
> and style guide — here's the link. Please make sure whatever gets designed actually uses our
> existing components and tokens instead of creating new ones."

## Workflow

`project-intake` classifies this as `project_type: "existing_design_system"` with
`design_system_status: documented` (pointers to the Figma component library, token source, and
style guide supplied), routing to the same **`workflows/existing-product/`** pipeline used for
`existing-product` — the pipeline shape is identical; only the `design-intelligence-analyzer`
mode differs. Because a documented system exists, `design-intelligence-analyzer` runs in
**Design System Audit** mode — it audits the existing library/tokens/style guide for
applicability rather than recovering or inventing patterns.

Skills invoked, in execution order:

1. `project-intake` — produces `project-context`, capturing the Figma library, token source, and
   style guide pointers, `design_system_status: documented`.
2. `business-analyst` — produces `business-analysis`.
3. `design-intelligence-analyzer` (mode: **audit**, parallel with step 4) — produces
   `design-intelligence-report`.
4. `technology-advisor` (conditional) — produces `technology-recommendation`.
5. `product-manager` — produces `prd`. **Human approval gate.**
6. `ux-researcher` — produces `ux-research-package`.
7. `ux-architect` — produces `ux-decision-record`, reusing the existing navigation/IA pattern
   since the audit confirms it's sound. **Human approval gate.**
8. `ui-designer` — produces `ui-specification`, reusing the audited system verbatim; populates
   the Figma Hand-Off package. **Human approval gate.**

## Artifacts Produced

1. **`project-context`** — `project_type: existing_design_system`; `design_system_status:
   documented`; `existing_assets`: Figma library link, token source (Style Dictionary JSON), style
   guide URL; goal: add category-level budgeting with overspend warnings.
2. **`business-analysis`** — problem: users track spending but have no way to set or be warned
   against a category limit, driving churn to competitor budgeting apps; goals: increase
   weekly-active retention among budget-conscious users; stakeholders: end users, growth team.
3. **`design-intelligence-report`** (mode: audit) — audits the existing component library and
   confirms it already contains a `ProgressBar`, `Badge`, and `Card` sufficient for budget-status
   display with no gaps; confirms existing `color.warning` and `color.danger` tokens are suitable
   for near-limit and over-limit states; flags no new foundation work is needed.
4. **`technology-recommendation`** — not triggered as a fresh recommendation since
   `project-context` already carries technology context from the existing product; if invoked,
   confirms the existing stack is retained.
5. **`prd`** — Product Strategy Summary framing Budgets as a retention feature; prioritized
   features `feat-set-category-budget`, `feat-overspend-warning`, `feat-budget-summary-widget`,
   `feat-monthly-budget-reset`; MVP 1 (set budget + overspend warning banner on the category
   page), MVP 2 (budget summary widget on the main dashboard), MVP 3 (automatic monthly reset with
   rollover option), MVP 4 (budget sharing for shared household accounts).
6. **`ux-research-package`** — synthesized persona "Budget-Conscious Bianca" (checks spending
   weekly, wants a warning before she overspends, not just a report after); pain point: existing
   category view shows total spend but no target to compare against.
7. **`ux-decision-record`** — reuses the existing IA verbatim (`Accounts`, `Transactions`,
   `Categories` sections), adding `Budgets` as a new child under `Categories` since the audit
   confirmed the existing grouping is sound; flow `flow-set-budget` (category page → set limit →
   confirm); flow `flow-overspend-warning` (transaction posts → threshold check → banner shown at
   80% and 100%); screen inventory: `scr-category-budget-setup`, `scr-category-detail-with-budget`,
   `scr-dashboard-budget-widget`; UX rules reusing the existing global validation and confirmation
   patterns from the style guide.
8. **`ui-specification`** — reuses the audited system verbatim: `ProgressBar` (existing component,
   config: value=spend/limit), `Badge` (existing component, variant: warning/danger), `Card`
   (existing component) — zero new components introduced; design tokens sourced directly from the
   existing token set (`color.warning` #D97706, `color.danger` #DC2626, `spacing.md` 16px), each
   traced to the existing token source rather than newly defined; UI rules inherited from the
   style guide's existing Badge and ProgressBar entries.
9. **Figma Hand-Off package** — stages `00`-`08` populated, with stage `03-design-system-scan`
   showing the audit result (full reuse, no gaps) and stage `06-component-rules` pointing directly
   at the existing library's component definitions rather than defining new ones.

## Final Outputs

The product team ends up with an approved `ui-specification` for the Budgets feature that
introduces zero new components or tokens — everything traces back to the existing, documented
design system — plus a populated Figma Hand-Off package covering 3 screens
(`scr-category-budget-setup`, `scr-category-detail-with-budget`, `scr-dashboard-budget-widget`).
Human approval gates occurred after the `prd` (MVP staging sign-off, prioritizing the warning
banner over the dashboard widget), after the `ux-decision-record` (confirming Budgets nests
correctly under the existing Categories IA rather than becoming a new top-level section), and
after the `ui-specification` (final sign-off confirming full component/token reuse with no design
system drift).
