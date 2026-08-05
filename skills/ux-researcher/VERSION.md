# Version — ux-researcher

## Current version
`0.2.0` — UX Research Psychology Expansion.

## Changelog
- **0.2.0** — Additive expansion: this skill now always produces a second artifact,
  `user-psychology-profile`, alongside `ux-research-package`, structuring the same evidence base
  into eight psychology analyses (Mental Models, Cognitive Load, Decision-Making, Trust,
  Motivation, Emotional Journey, Behavioral Triggers, Friction). No existing `ux-research-package`
  field changed; `ux-architect` and `product-manager` consumers are unaffected.
  `design-prompt-generator` now consumes `user-psychology-profile` automatically whenever it's
  available, closing the previously disclosed "no producing skill for user psychology" gap (see
  `reports/archive/agentic-system-completeness-audit.md` and `reports/archive/design-prompt-generator-capability-expansion.md`).
  No new evidence capability was added — this remains a synthesis-from-supplied-input role, never
  live/primary research.
- **0.1.0** (Phase 2): Initial authored release of all 18 skill-intelligence files, templates, and
  examples for `ux-researcher`. Defines the full `ux-research-package` artifact (user needs,
  personas, pain points, research insights with confidence/evidence-basis, PRD feedback loop,
  open gaps) and its collaboration contract with `product-manager`, `business-analyst`,
  `ux-architect`, and `orchestrator`.

## Semver policy
- **Major**: any change that breaks the `ux-research-package` contract — removed/renamed required
  fields in `OUTPUT_SCHEMA.json`, changed artifact name, or changed the meaning of `confidence`/
  `evidence_basis` in a way that invalidates prior consumers' assumptions.
- **Minor**: backward-compatible additions — new optional fields, expanded guidance in prose
  files, additional templates/examples.
- **Patch**: corrections that don't change contract shape — wording fixes, clarified rules,
  non-breaking schema description tweaks.

This file's version tracks the skill definition itself, distinct from the `version` field stamped
on individual `ux-research-package` artifact instances (see `ARTIFACT_RULES.md`).
