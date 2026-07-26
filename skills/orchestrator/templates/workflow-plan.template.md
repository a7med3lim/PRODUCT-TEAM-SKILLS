# Workflow Plan — {{project_id}}

- **artifact_type:** workflow-plan
- **skill:** orchestrator
- **version:** {{version}}
- **project_id:** {{project_id}}
- **created_at:** {{created_at}}
- **status:** {{draft|in_review|approved|superseded}}
- **project_type:** {{Idea|PRD|Existing Product|Existing Design System|Feature Request|Redesign}}

## Rationale

{{One paragraph: why this sequence and these conditional branches were selected for this project
type, referencing project-context.}}

## Steps

| step_id | skill | required_inputs | produces | condition | parallel_group | gate_after |
|---|---|---|---|---|---|---|
| {{s1}} | project-intake | request | project-context | required | | false |
| {{s2}} | business-analyst | project-context | business-analysis | required | | false |
| {{s3}} | design-intelligence-analyzer | project-context, business-analysis | design-intelligence-report | {{required|conditional:<reason>}} | {{group-a}} | false |
| {{s4}} | technology-advisor | project-context, business-analysis | technology-recommendation | {{required|conditional:<reason>}} | {{group-a}} | false |
| {{s5}} | product-manager | business-analysis, project-context, design-intelligence-report?, technology-recommendation? | prd | required | | true |
| {{s6}} | ux-researcher | prd, business-analysis | ux-research-package | required | | false |
| {{s7}} | ux-architect | prd, ux-research-package, design-intelligence-report | ux-decision-record | required | | true |
| {{s8}} | ui-designer | ux-decision-record, design-intelligence-report, technology-recommendation | ui-specification | required | | true |

## Notes

- `project-lifecycle-manager` is triggered on every state transition throughout (not listed as a
  workflow step; it runs alongside, not in sequence).
- Fill `condition` for every conditional step with the specific reason (e.g.
  `conditional: no stated technology constraints in project-context`).
