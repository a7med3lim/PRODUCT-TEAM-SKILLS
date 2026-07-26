# Workflow Plan — proj-8842

- **artifact_type:** workflow-plan
- **skill:** orchestrator
- **version:** 1
- **project_id:** proj-8842
- **created_at:** 2026-07-25T14:02:00Z
- **status:** approved
- **project_type:** Feature Request

## Rationale

Request: "We have a live SaaS dashboard product with an established Figma design system. Add a
new bulk-export feature to the reports section." `project-context` confirms `project_type:
"Feature Request"` with an existing, documented design system. `business-analyst` runs at reduced
scope (feature-level rationale, not full company analysis). `design-intelligence-analyzer` runs in
**audit mode** (not foundation-creation) because a design system already exists and
`ui-designer` must reuse it verbatim. `technology-advisor` is skipped: the existing product's
stack is already established and `project-context` gives no signal it's in question.
`design-intelligence-analyzer` and `business-analyst` run in parallel — neither depends on the
other's output, both need only `project-context`.

## Steps

| step_id | skill | required_inputs | produces | condition | parallel_group | gate_after |
|---|---|---|---|---|---|---|
| s1 | project-intake | request | project-context | required | | false |
| s2 | business-analyst | project-context | business-analysis | required | group-a | false |
| s3 | design-intelligence-analyzer | project-context | design-intelligence-report | required | group-a | false |
| s4 | product-manager | business-analysis, project-context, design-intelligence-report | prd | required | | true |
| s5 | ux-researcher | prd, business-analysis | ux-research-package | required | | false |
| s6 | ux-architect | prd, ux-research-package, design-intelligence-report | ux-decision-record | required | | true |
| s7 | ui-designer | ux-decision-record, design-intelligence-report | ui-specification | required | | true |

## Notes

- `technology-advisor` (step condition: `conditional: existing stack established, no technology
  question raised`) was evaluated and excluded from this plan; if `ui-designer` later surfaces a
  technology question, a `decision-record-<n>` will record adding it mid-flight.
- `project-lifecycle-manager` is triggered at every step boundary and gate throughout, per
  `WORKFLOW.md`.
- `design-intelligence-report.mode == "audit"` for this plan: `ui-designer` must reuse the
  existing system verbatim (see `COLLABORATION_RULES.md`).
