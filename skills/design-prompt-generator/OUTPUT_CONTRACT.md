# Output Contract — design-prompt-generator

**Scope note (Expansion — Design Prompt Generator as a First-Class Capability):** this revision
expands this skill's output from one artifact (`design-generation-prompt`) to four, additively.
`design-generation-prompt` is unchanged in shape and is the artifact that satisfies this
capability's vendor-agnostic "design prompt" requirement — it is not renamed, superseded, or
duplicated. Three new artifacts are added: `figma-design-prompt` (a conditional, Figma-specific
derivative — never a second source of design intent), `implementation-context` (technical/
component context for code-generation tools), and `component-generation-guide` (a structured,
per-component breakdown for AI UI generators). All four remain governed by the same mandate this
skill has always had: transform already-approved artifacts into AI-consumable prompts. This skill
never designs UI, never changes UX, and never changes the PRD — see `RESPONSIBILITIES.md`.

## Artifact 1 — `design-generation-prompt` (unchanged)

Emitted as `design-generation-prompt.md` + `.json`, per the universal Artifact Rule
(`skills/_foundation/ARTIFACT_STANDARD.md`). Consumed by `ui-designer` (to populate the Figma
Hand-Off package's `00-ai-design-instructions` stage), any external AI design tool (via that
package or directly), and the human (for review before hand-off finalization). This is the
vendor-agnostic core — every other artifact this skill produces is a *derivative* of this one,
never an independent source of design intent.

### Required fields (both projections)
Tracking fields: `artifact_type` (`"design-generation-prompt"`), `skill`
(`"design-prompt-generator"`), `version`, `project_id`, `created_at`, `status`.

Content fields (unchanged from the original contract):
- `mode`: one of `"reuse-existing"`, `"new-foundation"`, `"extend-existing"`.
- `mode_rationale`, `source_refs`, `design_intent` (mode-shaped), `prompt_directives[]`,
  `constraints[]`, `engine_adaptations[]`, `open_questions[]` — see this skill's
  `ARTIFACT_RULES.md` for the full field-by-field definition, unchanged by this expansion.

## Artifact 2 — `figma-design-prompt` (new, conditional)

Emitted **only** when `target_engines` includes `"figma-ai"` or the invoking `task-assignment`
otherwise names Figma as a target — never emitted unconditionally, so this capability never
becomes vendor-specific by default. Emitted as `figma-design-prompt.md` + `.json`. Consumed by
Figma AI / Figma MCP workflows and `ui-designer` (as an optional supplement to the Figma Hand-Off
package, never a replacement for it).

**This artifact never contains a directive absent from `design-generation-prompt`.** It is a
Figma-specific *rendering* of that artifact's `design_intent`/`prompt_directives`, using Figma's
own vocabulary (variables, auto-layout, component properties) — the same non-duplication
discipline `engine_adaptations` already enforces, now surfaced as its own file when a project
specifically needs one.

### Required fields (both projections)
Tracking fields: `artifact_type` (`"figma-design-prompt"`), `skill`
(`"design-prompt-generator"`), `version`, `project_id`, `created_at`, `status`.

Content fields:
- `source_ref`: `{artifact_type: "design-generation-prompt", project_id, version}` — the exact
  instance this file renders. Required, non-null.
- `project_overview`: object — `{business_goal, target_users, brand_reference}`, each with a
  `source_ref` into `business-analysis`/`prd` (`business_goal`), `ux-research-package`
  (`target_users`), and, when supplied, an optional brand artifact (`brand_reference` — see
  `INPUT_CONTRACT.md`; `null` with a reason if no brand input was supplied, never invented).
- `experience_context`: object — `{user_journey, flows, navigation}`, each sourced from
  `ux-decision-record` (flows, navigation) and, when supplied, an optional user-psychology/journey
  artifact (`user_journey`; `null` with a reason if not supplied).
- `screens_and_components`: array, each `{screen_name, components[], component_hierarchy,
  source_ref}` — sourced from `ui-specification`'s screen specs and component mapping.
- `design_tokens`: object — `{color, typography, spacing, icons}`, each an array of token
  references (not values invented here) sourced from `ui-specification`'s `design_tokens`.
- `states_and_variants`: array, sourced from `ui-specification`'s component mapping.
- `interactions_and_motion`: array, sourced from `ui-specification`/`ux-decision-record`'s UX
  Rules; `null` entries permitted where the source doesn't specify motion.
- `accessibility`: array, sourced from `ui-specification`'s accessibility rules and, when
  supplied, `knowledge/accessibility` references.
- `localization`: object — `{rtl_ltr, locale_rules}`, sourced from `project-context.platforms`
  and, when supplied, an optional localization artifact; `absent_by_design: true` with a reason if
  no localization input exists for this project.
- `responsive_and_platform`: object — sourced from `ui-specification`'s responsive rules and
  `project-context.platforms`.
- `constraints`: array — carried forward verbatim from `design-generation-prompt.constraints`.
- `acceptance_criteria`: array — sourced from `prd`'s acceptance criteria for the screens/features
  covered, `null` entries permitted where no criteria were supplied for a given screen.
- `open_questions`: array, may include everything `design-generation-prompt.open_questions`
  already listed plus any Figma-rendering-specific gap.

## Artifact 3 — `implementation-context` (new)

Emitted whenever `target_engines` includes any code-generation-capable target (e.g. `"cursor"`,
`"v0"`, `"bolt"`, `"lovable"`) — optional otherwise. Emitted as `implementation-context.md` +
`.json`. Consumed by external AI coding tools and `ui-designer`/`technology-advisor` for review.

### Required fields (both projections)
Tracking fields as above, with `artifact_type: "implementation-context"`.

Content fields:
- `source_ref`: reference to the governing `design-generation-prompt` instance.
- `technology_context`: object — carried from `technology-recommendation` when supplied
  (framework, UI library, architecture notes); `absent_by_design: true` with a reason if no
  `technology-recommendation` exists for this project (this skill never originates a technology
  choice — see `RESPONSIBILITIES.md`).
- `component_technical_notes`: array, each tied to a `ui-specification` component, describing
  structural/technical constraints already stated in `ui-specification` or
  `technology-recommendation` (never invented technical detail).
- `state_management_notes`: array, sourced only from explicit `ui-specification`/
  `ux-decision-record` UX Rules content (loading/empty/error states) — never a framework-specific
  state-management opinion this skill has no authority to originate.
- `constraints`: carried forward from `design-generation-prompt.constraints`.
- `open_questions`: as above.

## Artifact 4 — `component-generation-guide` (new)

Optional; emitted when the invoking `task-assignment` requests component-level AI generation
support (e.g. for tools that generate one component at a time). Emitted as
`component-generation-guide.md` + `.json`. Consumed by external AI UI generators and `ui-designer`.

### Required fields (both projections)
Tracking fields as above, with `artifact_type: "component-generation-guide"`.

Content fields:
- `source_ref`: reference to the governing `design-generation-prompt` instance.
- `components`: array, each `{component_name, variants[], states[], props_or_slots,
  interaction_rules, source_ref}` — every field sourced from `ui-specification`'s component
  mapping; a component with no stated variant/state in the source carries an empty array, never
  an invented one.
- `hierarchy_notes`: plain-language statement of parent/child component relationships, sourced
  from `ui-specification`'s component hierarchy where stated.
- `open_questions`: as above.

## Quality Bar (all four artifacts)

- **No artifact in this contract ever introduces design intent absent from
  `design-generation-prompt`.** Artifacts 2–4 are structured renderings/derivatives of Artifact 1,
  never independent sources of truth — this is the direct extension of the existing Sourcing
  Discipline rule to the expanded output set.
- Every field must resolve to real content in a named, approved upstream artifact, or be marked
  `absent_by_design`/`null` with a stated reason — never invented, regardless of how plausible a
  value would be (e.g. a brand color never gets a default hex value if no brand artifact exists).
- Artifacts 2–4 are conditional, not universal — none is produced unless the invoking
  `task-assignment` names a corresponding target engine or explicit request; a project needing
  only `design-generation-prompt` produces only that one artifact, preserving vendor neutrality by
  default.
- `.md` and `.json` are content-identical for every artifact; each `.json` validates against
  `OUTPUT_SCHEMA.json`.
- `open_questions` is never omitted from any of the four artifacts.
