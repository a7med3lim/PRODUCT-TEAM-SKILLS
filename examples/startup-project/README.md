# Example: ApproveFlow — Greenfield Expense-Approval SaaS

## Scenario

A two-person startup wants to build a lightweight expense-approval tool for small teams (5-30
people) who currently approve reimbursements over Slack threads and spreadsheets. No product,
PRD, design system, or codebase exists yet — this is a pure idea.

## User Input

> "We want to build a simple SaaS tool called ApproveFlow. Small teams currently approve expense
> reimbursements by messaging a manager on Slack and tracking it in a spreadsheet, which is messy
> and easy to lose track of. We want a small web app where an employee submits an expense with a
> receipt photo, their manager gets notified and approves or rejects it with one click, and
> finance can export approved expenses at the end of the month. We have no existing product, no
> PRD, and no design system — just this idea. Target platform is web, and we don't have a
> preference on tech stack yet."

## Workflow

`project-intake` classifies this as `project_type: "idea"`, routing to **`workflows/new-product/`**.
Because no design system or foundation exists, `design-intelligence-analyzer` runs in **Design
Foundation Creation** mode, grounded in `business-analysis`, the UX context, the web platform,
and `knowledge/industries`/`knowledge/accessibility` — never inventing tokens or components
arbitrarily.

Skills invoked, in execution order:

1. `project-intake` — produces `project-context` (`project_type: idea`, platform: web,
   `design_system_status: none`, `existing_assets: none`).
2. `business-analyst` — produces `business-analysis`.
3. `design-intelligence-analyzer` (mode: **foundation-creation**, parallel with step 4) —
   produces `design-intelligence-report`.
4. `technology-advisor` (technology context missing from `project-context`) — produces
   `technology-recommendation`.
5. `product-manager` — produces `prd` (MVP 1-4 staged). **Human approval gate.**
6. `ux-researcher` — produces `ux-research-package`.
7. `ux-architect` — produces `ux-decision-record`. **Human approval gate.**
8. `ui-designer` — produces `ui-specification`, applying the approved Foundation Strategy;
   populates the Figma Hand-Off package. **Human approval gate.**

## Artifacts Produced

1. **`project-context`** — `project_type: idea`; product goal: replace ad hoc Slack/spreadsheet
   expense approval with a dedicated small-team tool; target users: employees, managers, finance;
   platform: web; `existing_assets: none`; `design_system_status: none`.
2. **`business-analysis`** — problem: reimbursement requests get lost across Slack threads and
   spreadsheets, causing delayed payouts and end-of-month reconciliation errors; goals: cut
   average approval turnaround time, give finance a single exportable source of truth;
   stakeholders: employees, approving managers, finance/bookkeeping; risk: teams already
   mid-migration off spreadsheets may resist a second tool unless onboarding is near-instant.
3. **`design-intelligence-report`** (mode: foundation-creation) — visual principles grounded in
   the business context (fast, low-friction, trustworthy-with-money tone) and web platform
   conventions; token foundation: `color.primary` #2563EB, `color.success` #16A34A,
   `color.error` #DC2626, `spacing.md` 16px, `typography.body` Inter 16px/24px; every token cites
   its grounding source (business tone, platform convention, or `knowledge/accessibility`
   contrast requirement) rather than being invented ad hoc.
4. **`technology-recommendation`** — Recommendation: React + Next.js + shadcn/ui + Tailwind CSS.
   Reason: fast to ship a small-team web SaaS, strong component/token alignment with the
   foundation-creation tokens above. Alternative: Vue + Nuxt + a comparable component kit.
   Trade-offs: React/Next.js has a larger hiring pool but a marginally heavier initial setup than
   a minimal Vue starter.
5. **`prd`** — Product Strategy Summary: reduce reimbursement turnaround from days to under 24
   hours. Prioritized features: `feat-expense-submission`, `feat-one-click-approval`,
   `feat-receipt-photo-upload`, `feat-finance-export`, `feat-approval-notifications`. MVP 1
   (submit expense + receipt upload + one-click manager approval/rejection), MVP 2 (email/push
   approval notifications), MVP 3 (finance monthly export), MVP 4 (multi-approver / spend-limit
   rules). User stories with Given/When/Then acceptance criteria for each MVP 1 feature.
6. **`ux-research-package`** — persona "Approving Manager Dana" (approves expenses between
   meetings on her phone, needs the decision in one tap); persona "Employee Sam" (submits
   expenses right after a purchase, wants to snap a receipt photo and move on); pain point:
   current Slack-thread approvals get buried and forgotten; insight (confidence: medium, basis:
   inferred from business-analysis, not primary research): one-click approval from a
   notification is likely to outperform requiring managers to open a separate dashboard.
7. **`ux-decision-record`** — IA: `Submit Expense`, `Approvals Queue`, `Finance Export`; flow
   `flow-submit-and-approve` (submit → notify manager → approve/reject → notify employee) capped
   at 2 screens for submission per the low-friction goal; screen inventory:
   `scr-submit-expense`, `scr-approvals-queue`, `scr-finance-export`; UX rules for empty states
   (`Approvals Queue` shows a "nothing pending" state, not a blank table) and error handling
   (failed receipt upload retries inline, does not lose entered amount/description).
8. **`ui-specification`** — component mapping sourced entirely from the foundation strategy:
   Card + Button for `scr-submit-expense`, Table + Badge (status: pending/approved/rejected) for
   `scr-approvals-queue`; design tokens traced back to `design-intelligence-report` (no invented
   values); UI rules specifying the approve/reject buttons meet the 44x44px minimum touch target
   for one-tap mobile-web approval.
9. **Figma Hand-Off package** — stages `00`-`08` populated; stage `07-design-token-rules`
   contains the color/spacing/typography tokens as Figma Variables; stage
   `05-screen-specifications` covers all three MVP 1 screens.

## Final Outputs

The founders end up with an approved `ui-specification` covering the three MVP 1 screens
(`Submit Expense`, `Approvals Queue`, `Finance Export`), a populated Figma Hand-Off package ready
to build in Figma, and an `mvp-plan` staging notifications, exports, and multi-approver rules
into MVP 2-4 so the team can ship the core submit-and-approve loop first. Human approval gates
occurred after the `prd` (confirming MVP 1 scope is truly minimal), after the
`ux-decision-record` (confirming the 2-screen submission cap), and after the `ui-specification`
(final sign-off on the foundation-creation token set before Figma build).
