# Review Criteria — design-intelligence-analyzer

Used by `orchestrator` or a human reviewer to approve/reject a `design-intelligence-report`.

## Structural criteria (any failure → reject)

- `.md` and `.json` projections both present and content-equivalent.
- `.json` validates against `OUTPUT_SCHEMA.json`.
- All universal required fields populated (`artifact_type`, `skill`, `version`, `project_id`,
  `created_at`, `status`, `mode`, `mode_rationale`, `confidence`, `open_questions`).
- Exactly the payload matching `mode` is populated (plus `strategy_addendum` if Strategy Mode ran
  alongside another mode); no unrelated mode payloads present.
- `mode` matches what DECISION_RULES.md's mode-selection table would produce from the supplied
  `project_context.project_type`.

## Content criteria — Audit mode

- Every entry in `components`/`tokens`/`variables`/`patterns`/`libraries` carries at least one
  evidence reference.
- `consistency_score` is justified by `gaps` (a high score with a long gap list is inconsistent
  and should be rejected or revised).
- No component/token/pattern claimed that isn't traceable to supplied evidence.

## Content criteria — Recovery mode

- `repeated_components` and `inconsistency_catalog` are both derived from
  `existing_screens_reviewed` — no items appear that weren't observable in supplied screens.
- `proposed_de_facto_system` is explicitly marked as inferred, not presented as a documented fact.
- `consolidation_recommendations` are concrete and actionable, not generic advice.

## Content criteria — Foundation Creation mode

- Every entry in `token_starting_points` carries a valid `grounding_source`.
- `grounding_sources_used` lists at least one entry from `business-analysis` or UX context, plus
  `knowledge/accessibility` (accessibility grounding is mandatory, never optional, in this mode).
- Any grounding-source conflict is captured in `grounding_conflicts`, with `blocking: true` set
  for anything that would violate `knowledge/accessibility` minimums.
- No token/component/pattern present without a cited source — reject if found.

## Content criteria — Strategy mode / addendum

- `platform_recommendation`, `ui_library_recommendation`, `design_approach_recommendation` each
  carry non-empty rationale.
- If `technology_recommendation` existed as input, `technology_recommendation_alignment_note` is
  present and states explicit alignment or explicit tension (not silent).

## Cross-cutting

- `confidence` is consistent with the evidence actually cited (a "high" confidence report with
  sparse evidence citations should be rejected).
- `open_questions` is non-empty whenever any finding required an inference, assumption, or
  encountered a grounding conflict — an empty `open_questions` array on a Foundation Creation
  report grounded in incomplete upstream artifacts is a red flag.
- Language is dense and specific — no marketing tone, no generic design-blog language.
