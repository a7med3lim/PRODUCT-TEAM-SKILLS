# Approval Decision — {{gate_name}} ({{project_id}})

- **artifact_type:** approval-decision
- **skill:** approval-agent
- **version:** {{version}}
- **project_id:** {{project_id}}
- **created_at:** {{created_at}}
- **status:** {{status}}

## Gate
{{gate_name}} — for {{target_artifact_type}} v{{target_version}} produced by `{{target_skill}}`.

## Outcome
**{{approved / approved_with_conditions / rejected / deferred}}**

## Approver
{{approver}} — decided at {{decided_at}}

## Conditions
- {{condition text, if approved_with_conditions}}

## Reason
{{reason text, if rejected or deferred}}

## Raw Response (verbatim)
> {{raw_human_response}}
