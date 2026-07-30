# Design Generation Prompt — proj-077

- **artifact_type:** design-generation-prompt
- **skill:** design-prompt-generator
- **version:** 1.0.0
- **project_id:** proj-077
- **created_at:** 2026-07-30T10:00:00Z
- **status:** draft

## Mode
**reuse-existing**

### Rationale
`project_context.design_system_status` is `"documented"`; no `design-intelligence-report` was
supplied on this invocation to indicate the existing system has gaps.

## Source References
- `ui-specification` v2.1.0
- `design-intelligence-report` — not supplied
- `ux-decision-record` — not supplied
- `technology-recommendation` — not supplied

## Design Intent

- **Reuse:** Button component, Card component, Modal component (per existing mapping);
  `color.primary` token, `spacing.md` token.
- **Preserve:** Existing visual language grounded in `design-intelligence-report` (as cited in
  `ui-specification`'s own sourcing).
- **Avoid:** Unnecessary creation of new components or tokens where an existing, mapped one
  already covers the need.

## Prompt Directives

| Directive | Category | Source |
|---|---|---|
| Reuse the existing Button component; do not create a new button variant. | components | `ui_specification.component_mapping.Button` |
| Reuse the existing Card component for content grouping. | components | `ui_specification.component_mapping.Card` |
| Reuse the existing Modal component for all dialog/confirmation surfaces. | components | `ui_specification.component_mapping.Modal` |
| Use the existing `color.primary` token for all primary-action surfaces. | tokens | `ui_specification.design_tokens.color.primary` |
| Use the existing `spacing.md` token for standard content padding. | tokens | `ui_specification.design_tokens.spacing.md` |

## Constraints
- Do not introduce new design tokens where an existing, sourced token already satisfies the need.
- Do not create component variants not present in `component_mapping`.

## Engine Adaptations

| Engine | Notes |
|---|---|
| figma-ai | Reference existing Figma component instances by name where the design system is already published as a Figma library, rather than recreating them as new frames. |

## Open Questions
None.
