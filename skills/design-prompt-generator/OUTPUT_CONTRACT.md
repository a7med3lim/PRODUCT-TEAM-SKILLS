# Output Contract — design-prompt-generator

## Artifact
`design-generation-prompt` — emitted as `design-generation-prompt.md` (human-readable) and
`design-generation-prompt.json` (machine-readable), identical content, two projections, per the
universal Artifact Rule (`skills/_foundation/ARTIFACT_STANDARD.md`). Consumed by `ui-designer`
(to populate the Figma Hand-Off package's `00-ai-design-instructions` stage), external AI design
tools (via that package), and the human (for review before hand-off finalization).

## Required fields (both projections)
Tracking fields (every artifact in the system carries these, per `ARTIFACT_STANDARD.md`):
- `artifact_type`: `"design-generation-prompt"`
- `skill`: `"design-prompt-generator"`
- `version`: semver string for this artifact instance, starts at `"1.0.0"`.
- `project_id`: matches the `project_id` of the source `ui-specification`.
- `created_at`: ISO 8601 timestamp.
- `status`: one of `draft`, `in_review`, `approved`, `superseded`.

Content fields:
- `mode`: one of `"reuse-existing"`, `"new-foundation"`, `"extend-existing"` — exactly one,
  never blended.
- `mode_rationale`: plain-language statement of which input(s) (`design_system_status`, and
  `design-intelligence-report` findings if supplied) led to this mode determination.
- `source_refs`: object — `{ui_specification: {project_id, version}, design_intelligence_report:
  {project_id, version} | null, ux_decision_record: {project_id, version} | null,
  technology_recommendation: {project_id, version} | null}` — exactly which upstream artifacts
  and versions this prompt was generated from.
- `design_intent`: object — the target-agnostic summary of what the prompt instructs, structured
  by mode:
  - `reuse-existing` mode: `{reuse: [...], preserve: [...], avoid: [...]}`
  - `new-foundation` mode: `{create: [...], responsive_rules: [...], accessibility_requirements: [...]}`
  - `extend-existing` mode: `{identified_gaps: [...], extend: [...], maintain_consistency: [...], avoid_duplication: [...]}`
- `prompt_directives`: array, each with `directive` (the imperative instruction text), `category`
  (`tokens`/`components`/`layout`/`accessibility`/`responsive`/`patterns`), and `source` (the
  specific `ui_specification`/`design_intelligence_report` field this directive was derived from)
  — every entry's `source` is non-empty, per Sourcing Discipline.
- `constraints`: array of plain-language "do not" instructions specific to the selected mode (e.g.
  `"do not invent new components where an existing mapped component already covers this need"`).
- `engine_adaptations`: array, each with `engine` (string, e.g. `"figma-ai"`, `"claude"`,
  `"figma-make"`, `"mcp-generic"`) and `notes` (target-specific phrasing adjustments layered on
  top of `design_intent`/`prompt_directives` — never contradicting them). Empty array if
  `target_engines` was not supplied on input.
- `open_questions`: array of anything this skill could not resolve given the supplied input (may
  be empty, but must be present as a field).

## Quality bar
- Exactly one `mode` is selected per artifact instance — never a blend of two postures' content.
- Every `prompt_directives` entry has a non-empty `source` resolving to real content in
  `ui_specification` or (when used) `design_intelligence_report` — no invented directive.
- `design_intent`'s structure matches the selected `mode` exactly (e.g. a `reuse-existing` mode
  artifact does not carry a `create` field).
- `engine_adaptations` entries only add phrasing — they never introduce content absent from
  `design_intent`/`prompt_directives`.
- `.md` and `.json` are content-identical; `.json` validates against `OUTPUT_SCHEMA.json`.
- `open_questions` is never omitted — a reader must always be able to tell what this skill could
  not resolve given the supplied input.
