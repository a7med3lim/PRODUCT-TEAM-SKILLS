# Output Contract — product-manager

## Artifact

`product-manager` produces exactly one artifact: `prd`, shipped as `PRD.md` (human-readable) and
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
