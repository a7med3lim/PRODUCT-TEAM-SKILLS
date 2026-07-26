# Example: TimeCard — Redesigning a Shipped Time-Tracking App

## Scenario

TimeCard is a shipped web app (version `2.3.0`, already through MVP 2) that lets hourly employees
clock in/out and submit timesheets, built with a documented design system that has drifted —
three years of incremental feature additions left the visual language dated and the clock-in flow
buried three clicks deep. Leadership wants an intentional UX/UI overhaul, not another incremental
feature, ahead of a broader company rebrand.

## User Input

> "TimeCard has been live for three years and it shows — the clock-in button is buried in a
> hamburger menu, the visual style doesn't match our new brand guidelines, and support tickets
> about 'where's the clock-in button' are constant. We want a real redesign, not another
> incremental feature: a fresh look aligned to our new brand, and a clock-in flow that takes one
> tap. We have a documented design system today, but expect a lot of it needs to change."

## Workflow

`project-intake` classifies this as `project_type: "redesign"` (existing shipped product,
intentional UX/UI overhaul requested, distinct from an incremental `feature-request`), routing to
**`workflows/redesign/`**. Because prior `ux-decision-record` and `ui-specification` artifacts
exist for this `project_id`, `project-lifecycle-manager` supplies them as the redesign's baseline.
`design_system_status` indicates a documented system exists, so `design-intelligence-analyzer`
runs in **Design System Audit** mode — and because the brand itself is changing,
`design-intelligence-analyzer` also runs an addendum pass in **Design Strategy** mode to decide
whether the platform/UI library approach is changing alongside the visual language.

Skills invoked, in execution order:

1. `project-intake` — produces `project-context`, capturing existing assets and current
   `design_system_status: documented`.
2. `business-analyst` — produces `business-analysis`, explicitly capturing the redesign's
   business motivation (brand alignment + support-ticket reduction), not assumed identical to the
   original launch goals.
3. `design-intelligence-analyzer` (modes: **audit** + **strategy** addendum, parallel with step
   4) — produces `design-intelligence-report`.
4. `technology-advisor` (conditional) — produces `technology-recommendation`.
5. `product-manager` — produces a revised `prd` scoped to the redesign, referencing prior MVP
   stages via `project-lifecycle-manager`. **Human approval gate.**
6. `ux-researcher` — produces `ux-research-package`, specifically surfacing pain points with the
   current UX.
7. `ux-architect` — produces a new `ux-decision-record`, explicitly superseding the prior one.
   **Human approval gate.**
8. `ui-designer` — produces a new `ui-specification`, superseding the prior one; re-populates the
   Figma Hand-Off package. **Human approval gate.**

## Artifacts Produced

1. **`project-context`** — `project_type: redesign`; `existing_assets`: current TimeCard app
   (v2.3.0), prior `ux-decision-record`, prior `ui-specification`; `design_system_status:
   documented` (but flagged as due for revision); goal: brand-aligned visual refresh + one-tap
   clock-in.
2. **`business-analysis`** — problem: dated visual language conflicts with the incoming company
   rebrand, and the buried clock-in flow drives a disproportionate share of support tickets;
   goals: cut clock-in-related support tickets by a target margin, align visually with the new
   brand ahead of its public launch; stakeholders: hourly employees, support team, brand/marketing.
3. **`design-intelligence-report`** (modes: audit + strategy) — audit finds the existing
   component library is structurally reusable (Button, Card, List patterns are sound) but its
   token set (colors, type scale) is tied to the outgoing brand and must be replaced; the strategy
   addendum confirms the existing web platform and component approach (React + internal component
   library) remains correct — only tokens and select component skins change, not the underlying
   library.
4. **`technology-recommendation`** — confirms no framework change is needed; recommends a token
   migration layer so old and new brand tokens can coexist during rollout; paired with
   Reason/Alternative/Trade-offs.
5. **`prd`** (revised) — Product Strategy Summary reframed around the redesign's motivation
   (brand alignment + clock-in friction reduction), referencing the original MVP 1/MVP 2 scope
   already shipped; prioritized features `feat-one-tap-clock-in`, `feat-rebrand-visual-refresh`,
   `feat-simplified-timesheet-nav`; scoped as a new "MVP 3: Redesign" stage layered onto the
   existing `mvp-plan` rather than restarting staging from zero.
6. **`ux-research-package`** — synthesized pain points from support-ticket analysis: "clock-in
   requires opening hamburger menu → Time → Clock In (3 taps)"; persona "Hourly Employee Renee"
   (clocks in/out multiple times a day, wants it in one motion from the home screen).
7. **`ux-decision-record`** (new, supersedes prior) — restructures navigation to surface Clock
   In/Out as a persistent primary action instead of a menu item (`flow-clock-in` reduced from 3
   steps to 1); screen inventory updated: `scr-home` (clock-in now the hero action, previously a
   generic dashboard), `scr-timesheet`, `scr-settings`; explicitly documents supersession of the
   prior `ux-decision-record`'s hamburger-menu-based navigation.
8. **`ui-specification`** (new, supersedes prior) — visual direction shifts to match the new brand
   (updated `color.primary`, new type scale sourced from the incoming brand guidelines);
   `scr-home` component mapping replaces the old generic dashboard layout with a large single
   ClockInButton component (new) plus existing Card/List components retained per the audit;
   design tokens fully replaced (`color.primary` #1D4ED8 new vs. prior #0EA5E9) with old tokens
   marked deprecated rather than deleted, per the migration-layer recommendation.
9. **Figma Hand-Off package** (re-populated) — stages `00`-`08` regenerated for the redesigned
   `scr-home`, `scr-timesheet`, and `scr-settings`, with stage `03-design-system-scan` showing
   both the audited-as-reusable structural components and the retired/replaced brand tokens.

## Final Outputs

Leadership ends up with an approved `ui-specification` that supersedes the original TimeCard
design, a re-populated Figma Hand-Off package covering the 3 redesigned screens
(`scr-home`, `scr-timesheet`, `scr-settings`), and an updated `mvp-plan` recording the redesign as
a new stage layered onto the already-shipped MVP 1/MVP 2 work rather than a restart. Human
approval gates occurred after the revised `prd` (explicit sign-off that the redesign scope —
brand refresh + one-tap clock-in — is understood and bounded, not scope-creeping into new
features), after the new `ux-decision-record` (sign-off on the navigation restructure and formal
supersession of the prior IA), and after the new `ui-specification` (final sign-off on the new
brand tokens and hand-off package before Figma build).
