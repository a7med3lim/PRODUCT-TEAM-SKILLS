# Output Contract — prompt-engineer

## Artifact
`ai-prompt-engineering-package` — emitted as `.md` + `.json`, same content, per the universal
Artifact Rule. One bundled artifact covering all thirteen named sections, following the same
single-artifact/multiple-section pattern established by `design-intelligence-report`,
`existing-project-analysis`, and `design-system-specification`.

## Required fields (JSON projection)
- Tracking fields: `artifact_type` (`"ai-prompt-engineering-package"`), `skill`
  (`"prompt-engineer"`), `version`, `project_id`, `created_at`, `status`.
- `source_feature_ref`: the `prd` feature id, or (Phase 0.4 direct entry) a synthesized id
  referencing `feature_description`, this package engineers prompts for. Required, non-null —
  this skill never emits without a named source, regardless of which of the two scope sources
  (`prd` or `feature_description`) supplied it.
- `target_model_context`: object `{provider, model, api (nullable)}` from
  `technology_recommendation`; `null` with a reason if not supplied.
- `system_prompt`, `developer_prompt`, `user_prompt`: each `{content, rationale, source}`.
- `prompt_chains`: array of `{chain_name, steps (array of prompt refs), purpose}`.
- `evaluation_prompt`: `{content, evaluation_criteria (array), source}`.
- `tool_calling_prompt`: object or `null` — `{tools (array), invocation_rules}` — `null` if the
  feature's accepted architecture doesn't use tool calling.
- `structured_output_prompt`: object or `null` — `{output_schema_description, format}`.
- `prompt_templates`: array of `{template_name, template_content, variables (array)}`.
- `prompt_library_entry`: `{entry_name, description, reuse_scope}` — scoped to this project only
  (see `MEMORY_RULES.md`).
- `few_shot_examples`: array of `{input, expected_output, source}`.
- `role_prompts`: array of `{role_name, prompt_content, source}`.
- `prompt_optimization` (Phase 0.4): `{baseline_version, iterations (array of {change, rationale,
  outcome}), final_recommendation}`. `iterations: []` and `final_recommendation: "no optimization
  pass requested"` on a first pass — this field is never fabricated to appear iterative when this
  invocation is the initial engineering pass, not a refinement of a prior package.
- `agent_prompt_definition` (Phase 0.4): object or `null` — `{agent_role, goal, available_tools,
  planning_prompt, termination_conditions, source}`. `null` unless the scope source (`prd` feature
  or `feature_description`) actually describes a multi-step autonomous agent, not a single-turn
  capability — never populated with generic agent boilerplate.
- `prompt_testing`: `{test_design, results (array, empty if no live run supplied), source}`.
- `prompt_quality_report`: `{summary, passed (array), known_limitations (array)}`.
- `open_questions`: array.

## Quality bar
- `source_feature_ref` always resolves to a real `prd` feature, or a real `feature_description`,
  naming an LLM/AI capability — never fabricated.
- `agent_prompt_definition` is `null` unless an agentic requirement is actually stated in the
  scope source; `prompt_optimization.iterations` is empty on a first pass — neither is invented to
  appear more complete than the invocation actually warrants.
- `few_shot_examples`/`role_prompts` cite a `source` (brand voice, UX copy constraint) or are
  explicitly marked with an `assumption` note when no such input was supplied.
- `prompt_testing.results` is empty (not fabricated) when no `live_evaluation_results` was
  supplied — `prompt_testing.test_design` still describes what should be tested.
- **This artifact never contains, references as its own, or is confused with any of
  `design-prompt-generator`'s four artifacts** — no field here ever describes a design/Figma/code-
  generation-tool instruction for constructing this product.
- `.md`/`.json` are content-identical; `.json` validates against `OUTPUT_SCHEMA.json`.
