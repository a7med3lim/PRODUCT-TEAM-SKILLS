# Design System Specification — {{project_id}}

**Status:** {{status}} · **Version:** {{version}} · **Mandate:** {{mandate_source}}

## Token Architecture
Tiers: {{token_architecture.tiers}}
Naming convention: {{token_architecture.naming_convention}}
Multi-brand: {{token_architecture.multi_brand}}
Multi-theme: {{token_architecture.multi_theme}}
Multi-platform: {{token_architecture.multi_platform}}

## Component Architecture
Composition patterns: {{component_architecture.composition_patterns}}
Variant/state model: {{component_architecture.variant_state_model}}
Naming convention: {{component_architecture.naming_convention}}
Versioning policy: {{component_architecture.versioning_policy}}

## Variable Architecture
Platforms: {{variable_architecture.platforms}}
Exposure model: {{variable_architecture.variable_exposure_model}}

## Implementation Mapping
Style Dictionary: {{implementation_mapping.style_dictionary_mapping}}
Storybook: {{implementation_mapping.storybook_mapping}}
Figma Variables: {{implementation_mapping.figma_variables_mapping}}
Technology context: {{implementation_mapping.technology_context}}

## Engineering Guide
{{#each engineering_guide}}
- **{{step}}** — {{description}}
{{/each}}

## Migration Guide
Migration needed: {{migration_guide.migration_needed}}
From: {{migration_guide.from_state}} → To: {{migration_guide.to_state}}
Steps: {{migration_guide.steps}}
Risks: {{migration_guide.risks}}

## Governance Policy
Contribution: {{governance_policy.contribution_policy}}
Versioning: {{governance_policy.versioning_policy}}
Deprecation: {{governance_policy.deprecation_policy}}

## Open Questions
{{#each open_questions}}
- {{this}}
{{/each}}
