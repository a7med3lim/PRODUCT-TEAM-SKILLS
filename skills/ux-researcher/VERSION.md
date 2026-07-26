# Version — ux-researcher

## Current version
`0.1.0` — Phase 2 initial release.

## Changelog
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
