# Project Delivery Package — {{project_id}}

- **artifact_type:** project-delivery-package
- **skill:** project-delivery-generator
- **version:** {{version}}
- **project_id:** {{project_id}}
- **created_at:** {{created_at}}
- **status:** {{status}}

## Delivery Scope
- **Triggering workflow:** {{triggering_workflow}}
- **MVP stage:** {{mvp_stage_ref, or "not scoped to a single stage"}}

## Executive Summary
{{one statement per line, each with its source_ref}}
- {{statement text}} — _source: {{artifact_type}} v{{version}}, field {{field}}_

## Approved Requirements
{{pulled from prd, each entry with source_ref}}

## UX Documentation
{{pulled from ux-research-package + ux-decision-record, each entry with source_ref}}
{{or: "Absent by design — {{reason}}"}}

## UI Specification
{{pulled from ui-specification, each entry with source_ref}}
{{or: "Absent by design — {{reason}}"}}

## Design Prompt
{{pulled from design-generation-prompt, each entry with source_ref}}
{{or: "Absent by design — {{reason}}"}}

## Figma Handoff
{{reference/pointer to the figma-hand-off-package location}}
{{or: "Absent by design — {{reason}}"}}

## Decisions History
| Decision Record | Summary | Source |
|---|---|---|
| {{decision-record-<n>}} | {{summary}} | {{source_ref}} |

## Approval History
| Gate | Outcome | Approver | Timestamp | Source |
|---|---|---|---|---|
| {{artifact}} | {{outcome}} | {{approver}} | {{timestamp}} | {{source_ref}} |

## Version Manifest
| Source Artifact | Version | Status |
|---|---|---|
| {{artifact_type}} | {{version}} | {{status}} |

## Completeness
| Section | State | Reason (if absent) |
|---|---|---|
| Executive Summary | {{present/absent_by_design}} | {{reason}} |
| Approved Requirements | {{present/absent_by_design}} | {{reason}} |
| UX Documentation | {{present/absent_by_design}} | {{reason}} |
| UI Specification | {{present/absent_by_design}} | {{reason}} |
| Design Prompt | {{present/absent_by_design}} | {{reason}} |
| Figma Handoff | {{present/absent_by_design}} | {{reason}} |
| Decisions History | {{present/absent_by_design}} | {{reason}} |
| Approval History | {{present/absent_by_design}} | {{reason}} |

## Open Questions
- {{Anything unresolved given the supplied input.}}
