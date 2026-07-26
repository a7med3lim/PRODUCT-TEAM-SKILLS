# Review Criteria — technology-advisor

Used by `orchestrator` (and any human reviewer at a downstream approval gate) to judge whether
`technology-recommendation` is fit to hand off to `product-manager` and `ui-designer`.

## Structural Criteria

- [ ] Artifact metadata is complete: `artifact_type`, `skill`, `version`, `project_id`,
      `created_at`, `status`.
- [ ] All four analysis axes (Platform, Product Type, Scale, Team Needs) are present, each with a
      `signal` (or explicit `unknown`) and a `confidence`.
- [ ] `product_type` matches `project-context` verbatim — not re-derived or altered.
- [ ] Exactly three recommendation items are present: `framework`, `ui_library`, `architecture`.
- [ ] Every recommendation item has all four parts populated: Recommendation, Reason,
      Alternative, Trade-offs.
- [ ] `.md` and `.json` projections match in content.
- [ ] `.json` validates against `OUTPUT_SCHEMA.json`.

## Content Quality Criteria

- [ ] Each Reason ties explicitly to at least one analysis axis, not generic justification.
- [ ] Each Alternative is a real, named, credible option — not a strawman.
- [ ] Each Trade-offs statement names a genuine cost or risk, not a token caveat.
- [ ] Confidence ratings are consistent with the underlying signal quality (no false certainty on
      thin input).
- [ ] Platform-specific needs are respected (e.g., POS/embedded recommendations address
      touch/offline explicitly, not treated as a generic web app).
- [ ] Language is advisory throughout — no directive phrasing that implies this skill has
      decision authority.
- [ ] No placeholder text, no unresolved TODOs, no empty required fields.

## Rejection Conditions

`orchestrator` should reject and loop back to `technology-advisor` if:

- Any recommendation item is missing one or more of the four required parts.
- The recommendation contradicts a hard platform constraint stated in `project-context` (e.g.,
  recommending a heavyweight SPA architecture for an offline-required POS terminal).
- Confidence ratings are uniformly "high" despite `project-context` carrying clearly thin or
  missing signal on one or more axes.
