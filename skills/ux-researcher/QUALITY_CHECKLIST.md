# Quality Checklist — ux-researcher

Self-applied by `ux-researcher` before emitting `ux-research-package`.

## Inputs
- [ ] `prd` was validated and is present in the package's traceability (referenced by feature/goal
      where used).
- [ ] `business-analysis` was used if supplied; if absent, its absence is noted and confidence
      adjusted accordingly.
- [ ] Any knowledge packs consulted (industry, accessibility) are named in the relevant
      `evidence_basis` fields.

## User needs
- [ ] Each need statement is traceable to a specific `prd` feature/goal or `business-analysis`
      stakeholder/opportunity.
- [ ] No duplicate or near-duplicate need statements remain unmerged.

## Personas
- [ ] 2–5 personas constructed, each with `name`, `goals`, `frustrations`, `context_of_use`.
- [ ] No two personas are near-duplicates of each other.
- [ ] Inferred (non-directly-evidenced) traits are listed under each persona's `assumptions`.

## Pain points
- [ ] Each pain point states severity and affected persona(s).
- [ ] Each pain point is linked to a named `prd` flow/feature, or carries `linked_flow: null` with
      a stated reason.

## Research insights
- [ ] Each insight carries `confidence` and `evidence_basis`.
- [ ] No `confidence: high` rating rests on a single weak or uncorroborated inference.
- [ ] No fabricated quotes, statistics, or study data anywhere in the package.

## PRD feedback and gaps
- [ ] Any finding implying `prd` scope should change is captured in `prd_feedback`, not applied to
      the `prd` and not silently omitted.
- [ ] `open_gaps` lists evidence gaps a human reviewer or future primary research should address.
- [ ] `evidence_disclosure` field is present and accurately describes the synthesized nature of
      this package (or names supplied primary research data, if any).

## Artifact mechanics
- [ ] `artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status` are all populated.
- [ ] `.md` and `.json` projections contain identical content.
- [ ] `.json` validates against `OUTPUT_SCHEMA.json`.
- [ ] No placeholder language, invented certainty, or unattributed claims remain anywhere in the
      package.

## user-psychology-profile (Expansion)
- [ ] Every entry across all eight categories carries a non-empty `source`.
- [ ] Any category with no supporting evidence is an empty array, logged in `open_gaps` — never
      populated with an unsourced entry.
- [ ] Nothing in `user-psychology-profile` contradicts `ux-research-package`'s `research_insights`.
- [ ] `.md`/`.json` are content-identical and validate against `OUTPUT_SCHEMA.json`'s
      `user_psychology_profile` `$def`.
