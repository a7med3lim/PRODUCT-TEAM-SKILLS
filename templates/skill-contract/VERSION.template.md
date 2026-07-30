# Version — {{skill-name}}

Version: 0.1.0

## Changelog
- **0.1.0** (initial release) — {{One-sentence description of what this first version defines:
  the artifact name and the dimensions it covers.}}

## Semver policy
- **Patch** (`0.1.x`): wording clarifications, non-breaking documentation fixes, added examples.
- **Minor** (`0.x.0`): additive, backward-compatible changes — new optional fields in
  `OUTPUT_SCHEMA.json`/`INPUT_SCHEMA.json`, new workflow guidance that doesn't change the
  artifact contract's required shape.
- **Major** (`x.0.0`): breaking contract change — any removal/rename of a required field in
  `INPUT_SCHEMA.json` or `OUTPUT_SCHEMA.json`, a change to the artifact name, or a change to the
  owned dimensions listed in `RESPONSIBILITIES.md`. A major bump requires coordinating with every
  downstream consumer named in `COLLABORATION_RULES.md`, since they depend on this artifact's
  shape.
