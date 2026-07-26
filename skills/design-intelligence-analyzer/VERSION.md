# Version — design-intelligence-analyzer

**Version:** 0.1.0

## Changelog

- **0.1.0** (Phase 2 initial release) — First full implementation of the skill: four-mode design
  intelligence engine (Audit, Recovery, Foundation Creation, Strategy), `design-intelligence-report`
  artifact contract and schema, grounding-source discipline for Foundation Creation, collaboration
  and decision rules aligned to the shared Phase 2 spec.

## Semver policy

- **Major (x.0.0):** breaking change to the `design-intelligence-report` contract or
  `OUTPUT_SCHEMA.json` (e.g., renaming/removing a required field, changing `mode` enum values,
  changing a payload's required shape) — any change that would break an existing downstream
  consumer's parsing.
- **Minor (0.x.0):** backward-compatible additions (e.g., a new optional field, a new
  `open_questions.kind` value) or expanded capability within an existing mode.
- **Patch (0.0.x):** wording/prose fixes in the `.md` files, non-structural clarifications, no
  change to schema or contract semantics.
