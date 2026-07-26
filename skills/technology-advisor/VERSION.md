# Version — technology-advisor

## Current Version

`0.1.0` (Phase 2 initial release)

## Changelog

- **0.1.0** — Phase 2 initial release. Defines full skill intelligence: identity, mission,
  responsibilities, capabilities, workflow, thinking framework, decision rules, collaboration
  rules, input/output contracts and schemas, review criteria, quality checklist, memory rules,
  and artifact rules for `technology-advisor`. Establishes the advisory-only stance (no decision
  authority over the actual stack) and the four-axis analysis model (Platform, Product Type,
  Scale, Team Needs) producing Framework/UI Library/Architecture recommendations, each with
  Recommendation/Reason/Alternative/Trade-offs. Ships `templates/` and `examples/` for the
  `technology-recommendation` artifact.

## Semver Policy

- **Major** — any breaking change to the `technology-recommendation` contract (e.g., removing a
  required field, changing the four-part recommendation structure, renaming the artifact).
- **Minor** — additive, backward-compatible changes (e.g., a new optional field, an added
  analysis nuance) that do not break existing consumers.
- **Patch** — wording, clarity, or non-contract documentation fixes with no schema or behavior
  change.
