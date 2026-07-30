# Approval Package — {{gate_name}} ({{project_id}})

- **artifact_type:** approval-package
- **skill:** approval-agent
- **version:** {{version}}
- **project_id:** {{project_id}}
- **created_at:** {{created_at}}
- **status:** {{status}}

## Gate
{{gate_name}} — for {{target_artifact_type}} v{{target_version}} produced by `{{target_skill}}`.

## Summary
{{Neutral, fact-only summary of the artifact's content.}}

## What Changed
{{delta_from_prior, or "First version — no prior to compare."}}

## Open Questions
- {{carried through from the target artifact}}

## Independent Audit (if available)
- Verdict: {{pass/conditional_pass/fail}}
- Key findings: {{summary of audit-report findings, if supplied}}

## Your Decision
Please respond with one of:
- **approved**
- **approved_with_conditions** (state the condition)
- **rejected** (state the reason)
- **deferred** (state the reason)
