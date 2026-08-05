# Capabilities — product-manager

## Functional Capabilities

- Synthesize `business-analysis` + `project-context` (+ optional `design-intelligence-report`,
  `technology-recommendation`) into a single product strategy summary.
- Produce a complete, de-duplicated feature list covering the full requested scope.
- Assign each feature a priority rank with stated rationale (value, effort, dependency risk,
  strategic fit).
- Partition the feature list into four staged releases — MVP 1, MVP 2, MVP 3, MVP 4 — each with:
  a goal statement, its own feature subset, and an explicit reason those features belong at that
  stage (not earlier, not later).
- Write user stories in "As a `<role>`, I want `<capability>`, so that `<benefit>`" form, scoped to
  INVEST quality (independent, negotiable, valuable, estimable, small, testable).
- Write acceptance criteria per story in Given/When/Then form (or an equivalent falsifiable
  format), covering the primary path and at least one edge/failure case where relevant.
- Link every user story to the feature and MVP stage it belongs to, and every feature to the
  business goal(s) it serves.
- Evaluate a `technology-recommendation` against product constraints (cost, timeline, team
  capability signals in `project-context`) and make an accept/reject call, with the call recorded
  as a `decision-record` request to `project-lifecycle-manager`.
- Re-normalize an already-existing PRD (project type **PRD**) into this system's structure without
  discarding legitimate prior scope decisions.
- Emit the `prd` artifact as both `PRD.md` (human-readable) and `PRD.json` (schema-validated)
  projections with identical content.
- **Produce `brand-guidelines` and `localization-rules`** (Expansion) from the same
  `business-analysis`/`project-context` evidence — never a new evidence source, a new structuring
  of the same synthesis discipline.

## Known Limitations

- Cannot invent business goals that are absent from `business-analysis` — if goals are missing or
  contradictory, it must escalate to `orchestrator` rather than assume intent.
- Cannot make final visual, IA, or technical architecture decisions — those live downstream or in
  `technology-advisor`.
- Cannot access external market data, competitive intelligence, or live analytics; works only from
  supplied artifacts and `project-context`.
- Does not track its own output's version history or approval status over time — that is
  `project-lifecycle-manager`'s system of record; `product-manager` only requests entries into it.
- Cannot resolve a hard conflict with an upstream artifact unilaterally — must raise it to
  `orchestrator`.
- Cannot state a brand or locale fact with no supplied signal — must mark the field `assumption`
  and log it in `open_questions`, never invent a plausible-sounding brand trait or locale rule.
- Does not decide token values, color, typography, or RTL layout implementation — `visual_tone`
  and `accessibility_localization_rules` are advisory only; execution remains `ui-designer`'s.
