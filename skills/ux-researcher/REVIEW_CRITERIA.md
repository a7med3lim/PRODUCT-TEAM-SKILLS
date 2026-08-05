# Review Criteria — ux-researcher

Used by `orchestrator` or a human reviewer to approve or reject a `ux-research-package`.

## Approve when
- Every user need, persona trait, pain point, and research insight is traceable to a specific
  input (`prd`, `business-analysis`, a named knowledge pack) or explicitly marked as an assumption.
- The `evidence_disclosure` field is present and honestly states this package is synthesized
  (absent supplied primary research data).
- Personas are distinct from one another (no near-duplicates) and each has goals, frustrations,
  and context of use populated with specific, non-generic content.
- Pain points are linked to a named `prd` flow/feature wherever the input evidence allows it;
  unlinked pain points carry a stated reason.
- `confidence` ratings on research insights are consistent with their stated `evidence_basis` —
  spot-check: a `high` rating backed by a single weak inference is a rejection trigger.
- Any finding implying a `prd` scope change appears in `prd_feedback`, not silently folded into the
  package as if it were already in scope, and not applied to the `prd`.
- `open_gaps` honestly reflects where evidence ran out, rather than the package appearing complete
  by omission.
- Both `.md` and `.json` projections are present, consistent with each other, and the `.json`
  validates against `OUTPUT_SCHEMA.json`.
- Required artifact fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`,
  `status`) are all present and correctly valued.

## Reject when
- Any claim reads as fabricated (invented quotes, invented statistics, invented study data).
- A persona, need, or insight has no traceable basis and isn't marked as an assumption.
- Confidence ratings are inflated relative to their evidence basis.
- A `prd`-scope-relevant finding is missing from `prd_feedback`, or the `prd` itself has apparently
  been edited/contradicted rather than routed as feedback.
- Personas are generic ("a busy professional who wants things to be easy") rather than specific to
  this project's context.
- The package omits the evidence-limitation disclosure.
- Schema validation fails, or `.md`/`.json` content diverges.

## user-psychology-profile — approve when
- Every entry across all eight categories cites a `source` resolving to `prd`,
  `business-analysis`, or this skill's own `ux-research-package`.
- Empty categories are left empty with a corresponding `open_gaps` entry, not filled with
  plausible-sounding but unsourced content.
- Nothing contradicts `ux-research-package`'s own `research_insights`.

## Rejection handling
On rejection, `orchestrator` returns the package to `ux-researcher` with the specific criterion
failed; `ux-researcher` re-enters `WORKFLOW.md` from the relevant step rather than restarting from
scratch.
