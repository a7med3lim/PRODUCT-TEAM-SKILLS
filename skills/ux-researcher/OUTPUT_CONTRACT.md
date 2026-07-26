# Output Contract — ux-researcher

## Artifact
`ux-research-package` — emitted as `ux-research-package.md` (human-readable) and
`ux-research-package.json` (machine-readable), same content, per the universal Artifact Rule.

## Required fields (JSON projection)
- `artifact_type`: `"ux-research-package"`.
- `skill`: `"ux-researcher"`.
- `version`: semver string for this artifact instance.
- `project_id`: the active project's identifier.
- `created_at`: ISO 8601 timestamp.
- `status`: one of `draft`, `in_review`, `approved`, `superseded`.
- `evidence_disclosure`: a mandatory, explicit statement that this package is synthesized from
  supplied inputs and knowledge packs, not from live/primary user research, unless primary
  research data was explicitly supplied as input (in which case it names what was supplied).
- `user_needs`: array of need statements, each traceable to a `prd` or `business-analysis`
  source reference.
- `personas`: array of persona objects — `name`, `goals`, `frustrations`, `context_of_use`, and an
  `assumptions` list for any inferred (non-directly-evidenced) trait.
- `pain_points`: array of pain point objects — description, severity, affected persona(s), and
  `linked_flow` (a `prd` flow/feature name, or `null` with a reason if unlinked).
- `research_insights`: array of insight objects — statement, `confidence` (`low`/`medium`/`high`),
  `evidence_basis`, and optional `design_implication` (what this suggests for `ux-architect`).
- `prd_feedback`: array (possibly empty) of feedback items where research implies `prd` scope
  should change — each with a description and rationale, routed to `orchestrator`, never applied
  directly to the `prd`.
- `open_gaps`: array of explicitly flagged evidence gaps (e.g., "no data on user device context")
  that a human reviewer or future primary research should close.

## Quality bar
- Every `user_needs`, `pain_points`, and `research_insights` entry must be traceable to a specific
  input source or explicitly marked as an assumption/inference — no unattributed claims.
- No fabricated user quotes, statistics, or study data. If a number is stated, its source must be
  named; if no source exists, no number is invented.
- Personas must be specific enough to differentiate design decisions between them — near-duplicate
  personas must be merged.
- `confidence` ratings must be consistent with the evidence actually cited, not with how important
  the insight is.
- `.md` and `.json` projections must carry identical content, differing only in format.
- Output must validate against `OUTPUT_SCHEMA.json`.
