# Output Contract — project-intake

## Artifact

`project-context` — emitted as `project-context.md` (human-readable) + `project-context.json`
(machine-readable), content-identical, per the universal Artifact Rule (spec §5).

## Required Fields (JSON projection)

### Artifact metadata (required on every artifact, per spec §5)

- `artifact_type` — constant `"project-context"`.
- `skill` — constant `"project-intake"`.
- `version` — integer, starts at `1`, incremented on each re-invocation that supersedes a prior
  `project-context` for the same `project_id`.
- `project_id` — string identifier assigned by `orchestrator`.
- `created_at` — ISO 8601 timestamp.
- `status` — one of `draft`, `in_review`, `approved`, `superseded`.

### Content fields

- `project_type` — one of the eight canonical values: `"idea"`, `"prd"`, `"existing_product"`,
  `"existing_design_system"`, `"feature_request"`, `"redesign"`, `"design_system_only"` (Phase
  0.4 — no existing product, no product idea, the request is scoped entirely to building or
  improving a design system), `"prompt_engineering_request"` (Phase 0.4 — the request is scoped
  entirely to engineering/optimizing AI prompts, with no accompanying product-development request)
  (or `"unknown"` only in the degenerate case described in `INPUT_CONTRACT.md`).
- `requested_scope` — optional; only meaningful when `project_type` is `"existing_product"` or
  `"existing_design_system"` (Phase 0.4). One of `"product_audit"`, `"product_enhancement"`,
  `"migration"`, `"design_system_extraction"`, `"documentation_recovery"`, `"full_evolution"`,
  `"ai_workflow_improvement"` — narrows how much of the `existing-product` workflow actually runs
  after `existing-project-analyzer` (see `orchestrator/DECISION_RULES.md`'s Existing Project
  Decision Point). Omitted is treated as `"full_evolution"`, preserving pre-Phase-0.4 behavior
  for any caller that doesn't supply it.
- `classification` — object with `confidence` (`"high"` / `"medium"` / `"low"`) and `rationale`
  (short paragraph explaining the classification, referencing the specific signals used).
- `product_goal` — string (or `"unknown"` with a note) describing what the product/feature is
  meant to achieve.
- `target_users` — array of short strings describing user roles/segments (or a single `"unknown"`
  entry with a note).
- `platforms` — array of strings from a controlled vocabulary (`"web"`, `"ios"`, `"android"`,
  `"desktop"`, `"api"`, `"cross-platform"`, `"unknown"`).
- `existing_assets` — array of objects, each describing a referenced asset (type, description,
  and reference text/link if supplied); empty array if none.
- `mvp_scope_notes` — string capturing the requester's stated MVP boundary as raw signal (not a
  prioritized feature list — that is `product-manager`'s output).
- `design_system_status` — one of `"none"`, `"informal"`, `"documented"`, `"unknown"`.
- `raw_request_excerpt` — string, a faithful excerpt or summary of the original request tied to
  the extracted fields, so downstream skills can trace provenance.
- `open_questions` — array of strings; empty array if there are none.
- `notes` — optional free-text field for anything material that doesn't fit the structured
  fields.

## Quality Bar

- No field is fabricated: unknowns are marked `"unknown"` (or an empty array/explanatory note),
  never guessed and presented as fact.
- `project_type` and `classification.rationale` are mutually consistent and reference concrete
  evidence from `raw_request_excerpt`.
- The `.md` and `.json` projections carry identical information — the `.md` is a readable
  rendering of the same fields, not a superset or subset.
- All six required context dimensions (Product Goal, Users, Platform, Existing Assets, MVP Scope,
  Design System Status) are present as fields, even when their value is `"unknown"`.
- Valid against `OUTPUT_SCHEMA.json`.
