# UI Specification — QuickStart Onboarding App

- **Artifact type:** ui-specification
- **Skill:** ui-designer
- **Version:** 0.1.0
- **Project ID:** proj-quickstart-001
- **Created:** 2026-07-21T09:00:00Z
- **Status:** in_review
- **Mode:** foundation-creation

Source inputs: `ux-decision-record` (example-quickstart-onboarding), `design-intelligence-report`
(mode: foundation-creation, approved), `technology-recommendation` (SaaS Web → React, Next.js,
shadcn/ui, Tailwind).

## Visual Direction

- **Tone:** calm, confidence-building, minimal-friction (matches PP-1: abandons setup past 3
  screens — visual design must not add perceived weight to onboarding).
- **Style references:** shadcn/ui default theme as a base, per approved Foundation Strategy.
- **Source:** design-intelligence-report.foundation_creation_payload.visual_principles

## Component Mapping

| Screen | UX Need | Components | Source | Gap? |
|---|---|---|---|---|
| scr-welcome | value-prop display + single CTA | Card, Button | foundation-strategy | false |
| scr-account-setup | form input + optional invite | Input, Label, Button, InlineAlert | foundation-strategy | false |
| scr-first-checklist | checklist progress | Checklist, ProgressBar | foundation-strategy | false |
| scr-dashboard | home summary | Card, Tabs | foundation-strategy | false |

## Screen Specifications

### scr-welcome — Welcome

- **Layout:** centered single-column, max-width 480px
- **Content blocks:** headline, subhead, illustration, primary CTA
- **Component instances:** Button (variant: primary, size: lg)
- **Default state:** static, no loading/error state on entry

### scr-account-setup — Account Setup

- **Layout:** centered single-column form, max-width 480px
- **Content blocks:** workspace-name field, optional invite field, continue button
- **Component instances:** Input (config: workspace_name, required), Input (config: invite_email,
  optional), Button (variant: primary)
- **Default state:** empty form, Continue disabled until workspace_name valid

### scr-first-checklist — First Checklist

- **Layout:** centered single-column, checklist card
- **Content blocks:** checklist title, 1 checklist item, progress indicator
- **Component instances:** ProgressBar (config: value=0/1), Checklist (config: single-item)
- **Default state:** unchecked, progress at 0%

### scr-dashboard — Dashboard

- **Layout:** app shell with tab-bar, content area
- **Content blocks:** checklist summary card (if incomplete), primary content tabs
- **Component instances:** Card (config: checklist-summary), Tabs (config: home-tabs)
- **Default state:** checklist summary shown while any checklist item is incomplete (per
  ux-decision-record rule-empty-1)

## Design Tokens

**Color**

| Name | Value | Source |
|---|---|---|
| color.primary | #2563EB | design-intelligence-report.foundation_creation_payload.tokens.color.primary |
| color.error | #DC2626 | design-intelligence-report.foundation_creation_payload.tokens.color.error |

**Spacing**

| Name | Value | Source |
|---|---|---|
| spacing.md | 16px | design-intelligence-report.foundation_creation_payload.tokens.spacing.md |

**Typography**

| Name | Value | Source |
|---|---|---|
| typography.body | Inter, 16px/24px | design-intelligence-report.foundation_creation_payload.tokens.typography.body |

## UI Rules

### Button

- **States:** default, hover, focus, active, disabled, loading
- **Responsive:** ≤480px → full-width
- **Accessibility:** visible focus ring, min 44x44px touch target (source: knowledge/accessibility
  via design-intelligence-report)

### Input

- **States:** default, focus, error, disabled
- **Responsive:** ≤480px → full-width
- **Accessibility:** associated `<label>`, error state announced via `aria-describedby` (source:
  knowledge/accessibility via design-intelligence-report)
