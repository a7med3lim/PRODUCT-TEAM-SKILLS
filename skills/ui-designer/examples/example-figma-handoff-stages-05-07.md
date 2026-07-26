# Figma Hand-Off Package — Worked Stage Excerpts (QuickStart Onboarding App)

Illustrates what `ui-designer` writes into the repo-root shared
`templates/figma-hand-off/05-screen-specifications/` and
`templates/figma-hand-off/07-design-token-rules/` stages once
`example-quickstart-ui-spec` reaches `status: approved`. This is a demonstration of content
shape only — it does not modify the actual repo-root folders.

## Stage 05 — screen-specifications

One file per screen, generated directly from `ui-specification.screen_specs`:

```
05-screen-specifications/
  scr-welcome.md
  scr-account-setup.md
  scr-first-checklist.md
  scr-dashboard.md
```

Example content for `scr-account-setup.md`:

```markdown
# Screen: Account Setup (scr-account-setup)

Layout: centered single-column form, max-width 480px

Content blocks:
1. Workspace-name field
2. Optional invite field
3. Continue button

Components:
- Input — config: workspace_name, required
- Input — config: invite_email, optional
- Button — config: variant=primary

Default state: empty form, Continue disabled until workspace_name valid

Belongs to flow: flow-onboarding (step-2, step-3a, step-3b)
```

## Stage 07 — design-token-rules

One file per token category, generated directly from `ui-specification.design_tokens`:

```
07-design-token-rules/
  color.md
  spacing.md
  typography.md
```

Example content for `color.md`:

```markdown
# Design Tokens: Color

| Token | Value | Source |
|---|---|---|
| color.primary | #2563EB | design-intelligence-report.foundation_creation_payload.tokens.color.primary |
| color.error | #DC2626 | design-intelligence-report.foundation_creation_payload.tokens.color.error |

Build rule: apply these as Figma Variables under a `color` collection, not raw hex fills on
individual layers, so downstream token updates propagate.
```

Every stage file traces back to a specific field in the approved `ui-specification.json` — no
stage content is authored independently of that artifact.
