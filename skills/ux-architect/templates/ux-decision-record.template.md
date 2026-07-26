# UX Decision Record — {{project_name}}

- **Artifact type:** ux-decision-record
- **Skill:** ux-architect
- **Version:** {{version}}
- **Project ID:** {{project_id}}
- **Created:** {{created_at}}
- **Status:** {{status}}

## Information Architecture

| Node ID | Label | Parent | Screens |
|---|---|---|---|
| {{ia_node_id}} | {{ia_node_label}} | {{ia_parent_id_or_root}} | {{screen_ids}} |

## User Flows

### {{flow_id}} — {{flow_name}}

- **Trigger:** {{trigger}}
- **Traces to:** PRD features {{prd_feature_ids}}; research findings {{research_finding_refs}}

| Step | Screen | Action | Decision Point? | Branches |
|---|---|---|---|---|
| {{step_id}} | {{screen_id}} | {{action}} | {{yes_no}} | {{condition}} → {{next_step_id}} |

- **Exit conditions:** {{type}} — {{description}}

## Navigation

**Primary ({{nav_type}}):**

| Label | Screen | State conditions |
|---|---|---|
| {{label}} | {{screen_id}} | {{state_conditions}} |

**Secondary (context: {{context}}):** {{secondary_items}}

Reuses existing pattern verbatim: {{true_false}}

## Screen Inventory

| ID | Name | Purpose | Flows |
|---|---|---|---|
| {{screen_id}} | {{screen_name}} | {{purpose}} | {{user_flow_ids}} |

## UX Rules

**Error handling:** {{rule}}
**Empty states:** {{rule}}
**Loading states:** {{rule}}
**Validation:** {{rule}}
**Confirmation & undo:** {{rule}}
**Permission-gated states:** {{rule}}
