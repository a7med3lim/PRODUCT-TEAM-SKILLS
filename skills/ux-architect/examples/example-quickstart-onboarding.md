# UX Decision Record — QuickStart Onboarding App

- **Artifact type:** ux-decision-record
- **Skill:** ux-architect
- **Version:** 0.1.0
- **Project ID:** proj-quickstart-001
- **Created:** 2026-07-20T10:00:00Z
- **Status:** in_review

Source inputs: `prd` (MVP 1 scope: guided onboarding + first-value checklist), `ux-research-package`
(persona "Busy Operator Priya", pain point PP-1 "abandons setup if it takes more than 3 screens"),
`design-intelligence-report` (mode: foundation-creation — approved token/component foundation).

## Information Architecture

| Node ID | Label | Parent | Screens |
|---|---|---|---|
| ia-root | App | — (root) | — |
| ia-onboarding | Onboarding | ia-root | scr-welcome, scr-account-setup, scr-first-checklist |
| ia-home | Home | ia-root | scr-dashboard |

## User Flows

### flow-onboarding — First-Run Onboarding

- **Trigger:** user opens the app for the first time after install/signup.
- **Traces to:** PRD feature `feat-guided-onboarding` (MVP 1); research finding `insight-3` (setup
  abandons past 3 screens — see ux-research-package).

| Step | Screen | Action | Decision Point? | Branches |
|---|---|---|---|---|
| step-1 | scr-welcome | View value proposition, tap Continue | no | — |
| step-2 | scr-account-setup | Enter workspace name + invite (optional) | yes | has_team=true → step-3a; has_team=false → step-3b |
| step-3a | scr-account-setup | Send invite, tap Continue | no | — |
| step-3b | scr-account-setup | Skip invite, tap Continue | no | — |
| step-4 | scr-first-checklist | Complete first checklist item | no | — |

- **Exit conditions:** success — user reaches `scr-dashboard` with ≥1 checklist item done;
  abandon — user closes app before step-4 (tracked, not blocked).

Design constraint applied directly from research: the flow is capped at 3 screens
(scr-welcome, scr-account-setup, scr-first-checklist) before reaching Home, per PP-1.

## Navigation

**Primary (tab-bar):**

| Label | Screen | State conditions |
|---|---|---|
| Home | scr-dashboard | authenticated |
| Checklist | scr-first-checklist | authenticated |

**Secondary:** none at MVP 1.

Reuses existing pattern verbatim: false (no prior design system; tab-bar chosen per
design-intelligence-report foundation-creation strategy for mobile-first SaaS).

## Screen Inventory

| ID | Name | Purpose | Flows |
|---|---|---|---|
| scr-welcome | Welcome | Communicate value prop, start onboarding | flow-onboarding |
| scr-account-setup | Account Setup | Capture workspace name, optional team invite | flow-onboarding |
| scr-first-checklist | First Checklist | Drive first-value action | flow-onboarding |
| scr-dashboard | Dashboard | Ongoing home base after onboarding | flow-onboarding |

## UX Rules

- **Error handling:** rule-err-1 (context: scr-account-setup) — invalid workspace name shows
  inline error under the field, does not block navigation away from the screen.
- **Empty states:** rule-empty-1 (context: scr-dashboard) — before any checklist item is done,
  dashboard shows the checklist as the primary panel, not a generic empty state.
- **Loading states:** rule-load-1 (context: global) — any action >400ms shows an inline spinner
  on the triggering control, never a full-screen blocker during onboarding.
- **Validation:** rule-val-1 (context: scr-account-setup) — workspace name required, 2-40 chars;
  invite email optional but validated as email format if provided.
- **Confirmation & undo:** none required at MVP 1 (no destructive actions in this flow).
- **Permission-gated states:** none at MVP 1 (single-role onboarding).
