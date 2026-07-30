# Audit Report — {{target_artifact_type}} v{{target_version}} ({{project_id}})

- **artifact_type:** audit-report
- **skill:** audit-agent
- **version:** {{version}}
- **project_id:** {{project_id}}
- **created_at:** {{created_at}}
- **status:** {{status}}

## Target
{{target_artifact_type}} v{{target_version}} produced by `{{target_skill}}`.

## Verdict
**{{PASS / CONDITIONAL_PASS / FAIL}}**

## Findings
| Criterion | Result | Evidence |
|---|---|---|
| {{criterion_source}} | {{met/not_met/partially_met}} | {{evidence}} |

## Structural Checks
- Tracking fields OK: {{true/false}}
- `.md`/`.json` parity OK: {{true/false}}
- Schema valid: {{true/false}} ({{errors, if any}})

## Traceability Checks
- {{claim}} → cites {{cited_source}} → resolved: {{true/false}}

## Boundary Flags
- {{content excerpt}} — appears to conflict with `{{conflicting_skill}}`'s
  `{{responsibilities_pointer}}`

## Scope
{{What this audit did and did not check.}}

## Open Questions
- {{Anything unverifiable given the supplied input.}}
