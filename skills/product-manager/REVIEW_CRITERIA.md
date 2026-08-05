# Review Criteria — product-manager

Used by `orchestrator` (automated pass) and the human approval gate to approve or reject a `prd`.

## Strategic Soundness

- `product_strategy_summary` clearly states direction, target user(s), and which
  `business-analysis` goals it serves.
- No feature exists in `prioritized_features` without at least one `linked_goal_ids` entry that
  resolves to a real goal in `business-analysis`.

## Staging Integrity

- `mvp_plan` contains exactly MVP 1–4, each with a non-empty `goal` and at least one feature.
- Every feature in `prioritized_features` appears in exactly one MVP stage — no orphans, no
  duplicates across stages.
- MVP 1's feature set is sufficient, on its own, to deliver the core value loop implied by the
  primary `business-analysis` goal — not just a subset of "easy" features.

## Prioritization Quality

- `priority_rank` values are unique and total-ordered across `prioritized_features`.
- Each `priority_rationale` gives a real reason (value/effort/dependency/risk) — not a restatement
  of the feature name.

## Story and Criteria Quality

- Every user story follows As a / I want / So that structure with all three fields populated.
- Every story has at least one acceptance criterion in Given/When/Then form.
- Acceptance criteria are specific enough that pass/fail can be determined without asking the
  author for clarification (falsifiability test).
- Every story's `feature_id` resolves to a real feature.

## Advisory Reconciliation

- If `technology-recommendation` was supplied, `technology_decision` is present and non-null, with
  a stated `rationale`.
- A rejected `technology-recommendation` still leaves the `prd` internally consistent (assumptions
  updated accordingly).

## Contract Compliance

- `PRD.json` validates against `OUTPUT_SCHEMA.json`.
- `PRD.md` and `PRD.json` contain identical content (no drift between projections).
- Required artifact fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`,
  `status`) are all present and correctly typed.
- No placeholder or filler language anywhere in the artifact.

## Brand & Localization (Expansion)
- `brand-guidelines`/`localization-rules` are present alongside `prd`.
- Every field is sourced or marked `assumption`; no fabricated brand/locale claim.
- Neither artifact makes a token/visual/layout decision.

## Rejection Triggers

- Any of the above checks fails.
- `open_questions` contains an item with `blocking: true` that has not been resolved before
  submission for approval.
