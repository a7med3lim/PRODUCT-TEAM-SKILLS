# Output Contract — design-system-engineer

## Artifact
`design-system-specification` — emitted as `.md` + `.json`, same content, per the universal
Artifact Rule. One bundled artifact covering all six engineered sections (Token Architecture,
Component Architecture, Variable Architecture, Implementation Mapping, Engineering Guide,
Migration Guide) under the umbrella "Design System Specification" name, following the same
single-artifact/multiple-section pattern `design-intelligence-report` and
`existing-project-analysis` already use.

## Required fields (JSON projection)
- Tracking fields: `artifact_type` (`"design-system-specification"`), `skill`
  (`"design-system-engineer"`), `version`, `project_id`, `created_at`, `status`.
- `mandate_source`: reference to what authorized this engagement — a
  `design_intelligence_report` reference, or `"explicit_request"`.
- `token_architecture`: object `{tiers (array: primitive/semantic/component-level descriptions),
  naming_convention, multi_brand (nullable), multi_theme (nullable), multi_platform, source}`.
- `component_architecture`: object `{composition_patterns (array), variant_state_model,
  naming_convention, versioning_policy, source}`.
- `variable_architecture`: object `{platforms (array), variable_exposure_model, source}`.
- `implementation_mapping`: object `{style_dictionary_mapping, storybook_mapping,
  figma_variables_mapping, technology_context (nullable), source}`.
- `engineering_guide`: array of adoption steps, each `{step, description}`.
- `migration_guide`: object `{migration_needed (boolean), from_state, to_state, steps (array),
  risks (array), source}` — `null`-equivalent (`migration_needed: false`) when no existing system
  material implies a migration.
- `governance_policy`: object `{contribution_policy, versioning_policy, deprecation_policy}`.
- `open_questions`: array.

## Quality bar
- Every section traces to `mandate_source` and, where used, `ui_specification`/
  `existing_project_analysis`/`technology_recommendation` — never an architecture invented without
  a stated mandate.
- `implementation_mapping.technology_context` is `null` with a reason if no
  `technology_recommendation` was supplied — never a fabricated stack assumption.
- Nothing in this artifact specifies a screen's visual direction or a specific token/component
  choice for one screen — that remains `ui-designer`'s (`ui-specification`).
- `.md`/`.json` are content-identical; `.json` validates against `OUTPUT_SCHEMA.json`.
