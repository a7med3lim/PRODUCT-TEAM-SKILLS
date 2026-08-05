# Output Contract — product-manager

**Scope note (Expansion — Brand & Localization Foundation):** this skill now produces three
artifacts. `prd` (Artifact 1) is unchanged. `brand-guidelines` (Artifact 2) and
`localization-rules` (Artifact 3) are new, always-attempted alongside `prd` — these are product
decisions (personality, voice, values, language/format rules), not design or UX decisions, which
is why they belong here rather than to `ui-designer`/`ux-architect`. Both degrade honestly: a
sub-field with no supporting signal in `business-analysis`/`project-context` is recorded
`assumption`/`open_question` rather than invented.

## Artifact 1 — `prd` (unchanged)

`product-manager` produces `prd`, shipped as `PRD.md` (human-readable) and
`PRD.json` (machine-readable), same content, per the universal Artifact Rule. See
`ARTIFACT_RULES.md` for the projection rules and `templates/` for ready-to-fill forms.

## Required Fields (JSON projection, see `OUTPUT_SCHEMA.json` for full types)

- `artifact_type` — constant `"prd"`.
- `skill` — constant `"product-manager"`.
- `version` — semver string for this artifact instance.
- `project_id` — the project this `prd` belongs to.
- `created_at` — ISO 8601 timestamp.
- `status` — one of `draft`, `in_review`, `approved`, `superseded`.
- `product_strategy_summary` — dense prose (3–8 sentences) stating the product's direction, the
  goals it serves (referencing `business-analysis` goal ids), and the target user(s).
- `prioritized_features` — the full feature list, each item carrying: `id`, `name`, `description`,
  `priority_rank` (integer, 1 = highest), `priority_rationale` (value/effort/dependency reasoning),
  and `linked_goal_ids` (references into `business-analysis.goals`).
- `mvp_plan` — an object with exactly four keys `mvp_1`, `mvp_2`, `mvp_3`, `mvp_4`, each an object
  with: `goal` (one-sentence statement of what this stage proves/delivers), `feature_ids`
  (references into `prioritized_features`).
- `user_stories` — array of stories, each with: `id`, `feature_id` (reference),
  `as_a`/`i_want`/`so_that` fields (the three clauses of the story), and `acceptance_criteria`
  (array of Given/When/Then criteria, each with `given`, `when`, `then` fields).
- `technology_decision` — present when `technology-recommendation` was supplied; states
  `accepted` (boolean) and `rationale`; absent/null otherwise.
- `open_questions` — array of unresolved items that could not be made concrete (e.g. an
  under-specified story, a scope item without a clear MVP home), each with `description` and
  `blocking` (boolean).
- `assumptions` — array of explicit assumptions made where input was silent.

## Quality Bar

- Every feature in `prioritized_features` must appear in exactly one MVP stage's `feature_ids`
  (no orphaned or duplicated features across stages).
- Every `linked_goal_ids` entry must reference a goal `id` that actually exists in the supplied
  `business-analysis`.
- Every user story must reference a real `feature_id` and carry at least one acceptance criterion.
- No feature, story, or criterion may use placeholder or filler language — each must be concrete
  enough to be independently understood by `ux-researcher`, `ux-architect`, or `ui-designer`
  without asking `product-manager` for clarification.
- `PRD.md` and `PRD.json` must carry identical content — the `.md` is a readable rendering of the
  same fields, not a separate narrative.

## Artifact 2 — `brand-guidelines` (new)

Emitted as `brand-guidelines.md` + `.json`, alongside `prd`. Consumed by `ui-designer` (visual
tone/voice context) and `design-prompt-generator` (`figma-design-prompt`'s
`project_overview.brand_reference`, automatically whenever available).

### Required fields (both projections)
Tracking fields: `artifact_type` (`"brand-guidelines"`), `skill` (`"product-manager"`), `version`,
`project_id`, `created_at`, `status`.

Content fields:
- `brand_personality`: array of trait words/short phrases (e.g. "confident", "approachable"),
  each with a `source` (`business-analysis` stakeholder input, `project-context`, or
  `assumption` if inferred with no direct signal).
- `brand_voice`: object — `{tone, vocabulary_notes, examples}`; `assumption: true` with a reason
  if no direct signal exists.
- `brand_values`: array of value statements, each with a `source`.
- `visual_tone`: array of descriptive cues (e.g. "minimal", "high-contrast") — advisory context
  for `ui-designer`, never a token/color/typography decision (that remains `ui-designer`'s own,
  per `RESPONSIBILITIES.md`).
- `communication_principles`: array of principles governing how the product communicates with
  users (e.g. "no jargon", "always confirm destructive actions").
- `open_questions`: array of gaps where no supplied input addressed a brand dimension.

## Artifact 3 — `localization-rules` (new)

Emitted as `localization-rules.md` + `.json`, alongside `prd`. Consumed by `ui-designer` (RTL/LTR
and formatting constraints) and `design-prompt-generator` (`figma-design-prompt`'s `localization`
field, automatically whenever available).

### Required fields (both projections)
Tracking fields: `artifact_type` (`"localization-rules"`), `skill` (`"product-manager"`),
`version`, `project_id`, `created_at`, `status`.

Content fields:
- `languages`: array of language codes this project targets, sourced from `project-context`/
  `business-analysis`; `["en"]` with an `assumption` note if no explicit target was stated.
- `rtl_ltr`: `"ltr"`, `"rtl"`, or `"both"` — derived from `languages`, never guessed independently
  of it.
- `date_time_format`, `currency_format`, `number_format`: short descriptive rules (e.g. locale
  conventions to follow), each with a `source`/`assumption` marker.
- `accessibility_localization_rules`: array — localization-specific accessibility notes (e.g.
  text-expansion allowance for translated UI, right-to-left icon mirroring), distinct from
  `ui-specification`'s general accessibility rules, which remain `ui-designer`'s own.
- `open_questions`: array of unresolved localization gaps.

## Quality Bar (Artifacts 2 and 3)
- Every field is either sourced (`business-analysis`/`project-context`) or explicitly marked an
  `assumption` — never stated as if directly evidenced when it wasn't.
- Neither artifact makes a visual design, token, or UX decision — `visual_tone` and
  `accessibility_localization_rules` are advisory constraints for `ui-designer`, never a
  substitute for `ui-specification`'s own token/accessibility rules.
- `.md`/`.json` are content-identical; each validates against `OUTPUT_SCHEMA.json`.
