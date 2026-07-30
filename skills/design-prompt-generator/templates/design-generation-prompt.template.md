# Design Generation Prompt — {{project_id}}

- **artifact_type:** design-generation-prompt
- **skill:** design-prompt-generator
- **version:** {{version}}
- **project_id:** {{project_id}}
- **created_at:** {{created_at}}
- **status:** {{status}}

## Mode
**{{reuse-existing / new-foundation / extend-existing}}**

### Rationale
{{mode_rationale — which input drove this mode selection}}

## Source References
- `ui-specification` v{{ui_specification_version}}
- `design-intelligence-report` v{{design_intelligence_report_version, or "not supplied"}}
- `ux-decision-record` v{{ux_decision_record_version, or "not supplied"}}
- `technology-recommendation` v{{technology_recommendation_version, or "not supplied"}}

## Design Intent

### (Mode 1 — Existing Design System)
- **Reuse:** {{list}}
- **Preserve:** {{list}}
- **Avoid:** {{list}}

### (Mode 2 — No Design System)
- **Create:** {{list}}
- **Responsive rules:** {{list}}
- **Accessibility requirements:** {{list}}

### (Mode 3 — Extend Existing System)
- **Identified gaps:** {{list}}
- **Extend:** {{list}}
- **Maintain consistency:** {{list}}
- **Avoid duplication:** {{list}}

_Populate only the subsection matching the selected mode above — never more than one._

## Prompt Directives
| Directive | Category | Source |
|---|---|---|
| {{directive text}} | {{tokens/components/layout/accessibility/responsive/patterns}} | {{source field}} |

## Constraints
- {{"do not" instruction, specific to the selected mode}}

## Engine Adaptations
| Engine | Notes |
|---|---|
| {{e.g. figma-ai}} | {{phrasing-only adaptation}} |

## Open Questions
- {{Anything unresolved given the supplied input.}}
