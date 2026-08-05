# AI Prompt Engineering Package — {{project_id}} / {{source_feature_ref}}

**Status:** {{status}} · **Version:** {{version}} · **Target model:** {{target_model_context}}

## System Prompt
{{system_prompt.content}}
_Rationale: {{system_prompt.rationale}}_

## Developer Prompt
{{developer_prompt.content}}

## User Prompt
{{user_prompt.content}}

## Prompt Chains
{{#each prompt_chains}}
- **{{chain_name}}** — {{purpose}} (steps: {{steps}})
{{/each}}

## Evaluation Prompt
{{evaluation_prompt.content}}
Criteria: {{evaluation_prompt.evaluation_criteria}}

## Tool Calling Prompt
{{tool_calling_prompt}}

## Structured Output Prompt
{{structured_output_prompt}}

## Prompt Templates
{{#each prompt_templates}}
- **{{template_name}}** — variables: {{variables}}
{{/each}}

## Prompt Library Entry
{{prompt_library_entry.entry_name}} — {{prompt_library_entry.description}}

## Few-Shot Examples
{{#each few_shot_examples}}
- Input: {{input}} → Output: {{expected_output}}
{{/each}}

## Role Prompts
{{#each role_prompts}}
- **{{role_name}}** — {{prompt_content}}
{{/each}}

## Prompt Testing
{{prompt_testing.test_design}}
Results: {{prompt_testing.results}}

## Prompt Quality Report
{{prompt_quality_report.summary}}
Passed: {{prompt_quality_report.passed}}
Known limitations: {{prompt_quality_report.known_limitations}}

## Open Questions
{{#each open_questions}}
- {{this}}
{{/each}}
