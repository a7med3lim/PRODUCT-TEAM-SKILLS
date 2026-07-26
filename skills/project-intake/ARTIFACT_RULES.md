# Artifact Rules — project-intake

Specialization of the universal Artifact Rule (spec §5) to this skill's output.

- `project-intake` produces exactly one artifact type: **`project-context`**.
- Every emission ships as a pair: `project-context.md` (human-readable, for `orchestrator`/human
  review) and `project-context.json` (machine-readable, validated against `OUTPUT_SCHEMA.json`,
  for every downstream skill to consume programmatically). The two must be content-identical.
- `project-context` is **not** a numbered/repeatable artifact like `change-request-<n>` — there is
  one current `project-context` per `project_id` at any time. When re-intake produces a new one,
  the prior artifact's `status` is set to `superseded` (recorded via `project-lifecycle-manager`)
  and the new one's `version` is incremented (e.g., `1` → `2`); the artifact name itself does not
  change.
- Every `project-context.json` carries the required artifact metadata fields:
  `artifact_type` (`"project-context"`), `skill` (`"project-intake"`), `version`, `project_id`,
  `created_at`, `status` (`draft` / `in_review` / `approved` / `superseded`).
- `project-intake` sets `status` itself based on classification confidence and completeness
  (`draft` or `in_review`); it does not set `status: "approved"` — that transition is made by
  `orchestrator` (or a human, via `orchestrator`) after review per `REVIEW_CRITERIA.md`.
- `project-context` is the single upstream artifact every other skill in the pipeline depends on
  either directly (`business-analyst`, `design-intelligence-analyzer`, `technology-advisor`,
  `product-manager`) or transitively (`ux-researcher`, `ux-architect`, `ui-designer`, via `prd`).
  Its exact field names (per `OUTPUT_SCHEMA.json`) must remain stable — any breaking change to the
  schema is a major version bump (see `VERSION.md`) and must be coordinated through
  `orchestrator`.
