# Existing Project Analysis — {{project_id}}

**Status:** {{status}} · **Version:** {{version}} · **System category:** {{system_category}}

## Evidence Disclosure
{{evidence_disclosure}}

## Gap Analysis
{{#each gap_analysis}}
- **{{area}}** — current: {{current_state}} · desired: {{desired_state_reference}} · severity:
  {{severity}} · source: {{source}}
{{/each}}

## Technical Analysis
{{#each technical_analysis}}
- **{{component_or_system}}** — {{finding}} (risk: {{risk_level}}, source: {{source}})
{{/each}}

## UX Audit
{{#each ux_audit}}
- **{{area}}** — {{finding}} (severity: {{severity}}, source: {{source}})
{{/each}}

## UI Audit
{{#each ui_audit}}
- **{{area}}** — {{finding}} (severity: {{severity}}, source: {{source}})
{{/each}}

## Architecture Report
{{architecture_report.summary}}
- Components: {{architecture_report.components}}
- Integration points: {{architecture_report.integration_points}}
- Design system observation: {{architecture_report.design_system_observation}}

## Dependency Map
{{#each dependency_map}}
- **{{dependency_name}}** ({{type}}) — {{notes}} (risk: {{risk_level}}, source: {{source}})
{{/each}}

## Improvement Roadmap
{{#each improvement_roadmap}}
- **{{recommendation}}** (priority: {{priority}}) — {{rationale}}
{{/each}}

## Migration Report
Migration needed: {{migration_report.migration_needed}}
Scope: {{migration_report.migration_scope}}
Risks: {{migration_report.risks}}

## Open Questions
{{#each open_questions}}
- {{this}}
{{/each}}
