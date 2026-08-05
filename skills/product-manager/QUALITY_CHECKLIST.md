# Quality Checklist — product-manager

Self-applied before emitting the `prd`. Every box must be checkable "yes" before submission to
`orchestrator`.

## Strategy

- [ ] `product_strategy_summary` names the target user(s) and the goal(s) it serves.
- [ ] Every goal in `business-analysis` is either reflected in the strategy or explicitly noted as
      deferred with a reason.

## Features

- [ ] `prioritized_features` covers the full requested scope with no gaps against
      `business-analysis` opportunities.
- [ ] No two features are functional duplicates.
- [ ] Every feature has a non-empty `linked_goal_ids` resolving to real goal ids.
- [ ] `priority_rank` values are unique and every `priority_rationale` states real reasoning.

## MVP Staging

- [ ] `mvp_plan` has exactly four stages: `mvp_1`, `mvp_2`, `mvp_3`, `mvp_4`.
- [ ] Each stage has a one-sentence `goal` and at least one feature.
- [ ] Every feature appears in exactly one stage.
- [ ] MVP 1 alone can deliver the core value loop, not just the easiest features.

## User Stories & Acceptance Criteria

- [ ] Every in-scope feature has at least one linked user story.
- [ ] Every story has `as_a`, `i_want`, `so_that` populated with concrete, non-generic language.
- [ ] Every story has at least one Given/When/Then acceptance criterion.
- [ ] Acceptance criteria are falsifiable — a reviewer can determine pass/fail without asking for
      clarification.

## Advisory Input

- [ ] If `technology-recommendation` was supplied, `technology_decision` is populated with
      `accepted` and `rationale`.
- [ ] A rejected recommendation has a corresponding assumption recorded.
- [ ] Any relevant `design-intelligence-report` constraint is reflected in scope/staging where it
      applies.

## Contract & Hygiene

- [ ] `PRD.json` validates against `OUTPUT_SCHEMA.json`.
- [ ] `PRD.md` content matches `PRD.json` content field-for-field.
- [ ] `artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status` are all present.
- [ ] No placeholder language ("TBD", "TODO", "placeholder") anywhere in either projection.
- [ ] Every cross-reference to another skill or artifact uses the exact canonical name (§2/§4 of
      the shared spec — e.g. `business-analysis`, `ux-research-package`, `ux-decision-record`,
      `ui-specification`).
- [ ] `open_questions` contains no unresolved `blocking: true` item.

## Brand & Localization (Expansion)
- [ ] `brand-guidelines` and `localization-rules` are both emitted alongside `prd` (never skipped).
- [ ] Every field is sourced or explicitly marked `assumption`.
- [ ] Neither artifact states a token value, color, typography, or layout rule (advisory only).
- [ ] Both `.json` projections validate against `OUTPUT_SCHEMA.json`'s respective `$def`.
