# Versioning Standard v1.0

Defines the semantic versioning (semver — `MAJOR.MINOR.PATCH`) rules that apply at three distinct
levels in this system. These levels are versioned independently of one another; bumping one does
not require bumping another unless a change genuinely spans levels.

## Level 1 — Skill Contract Version

Tracked in each skill's own `VERSION.md` and `skill-manifest.json`. This is the version of the
skill's *definition* (its Markdown contract files and JSON schemas) — not of any artifact it
produces for a specific project.

- **Patch (`0.1.x` → `0.1.x+1`)** — wording clarifications, non-breaking documentation fixes,
  added examples, added cross-references to other skills. No field in `INPUT_SCHEMA.json` or
  `OUTPUT_SCHEMA.json` changes; no owned dimension in `RESPONSIBILITIES.md` changes. (Precedent:
  `business-analyst`'s 0.1.0 → 0.1.1 bump, adding `audit-agent`/`approval-agent` cross-references
  with no schema change.)
- **Minor (`0.x.0` → `0.x+1.0`)** — additive, backward-compatible changes: a new optional field in
  `INPUT_SCHEMA.json`/`OUTPUT_SCHEMA.json`, new workflow guidance that doesn't change the
  artifact's required shape, a new optional capability.
- **Major (`x.0.0` → `x+1.0.0`)** — breaking contract change: removal or rename of a required
  field in either schema, a change to the artifact's name, or a change to the owned dimensions
  listed in `RESPONSIBILITIES.md`. A major bump requires coordinating with every downstream
  consumer named in the skill's own `COLLABORATION_RULES.md`, since they depend on the artifact's
  current shape.

A skill starts at `0.1.0` on first authoring (per this repository's existing convention — all
twelve current skills started here), reserving `1.0.0` for the point the skill is considered
stable and no longer likely to need a breaking change during initial adoption.

## Level 2 — Artifact Instance Version

Tracked in each artifact's own `version` tracking field (see `ARTIFACT_STANDARD.md`). This is the
version of one specific artifact *for one specific project* — unrelated to the skill contract
version that produced it.

- Starts at `"1.0.0"` on a project's first emission of that artifact family.
- Incremented on every re-emission for the same `project_id` (e.g. following a `change-request` or
  a Peer/Audit Review loop-back).
- This repository's existing convention treats every re-emission as at least a patch-level bump in
  practice (each revision is a new draft to be re-reviewed); a skill's own `ARTIFACT_RULES.md` may
  state a finer patch/minor/major distinction for its specific artifact if materially different
  kinds of revision exist (e.g. a typo fix vs. a scope change), but the default is: any content
  change increments `version`, no exceptions for "just a small fix."
- Numbered artifacts (`change-request-<n>`, `decision-record-<n>`) do not use this semver field in
  the same way — they are immutable once finalized, and a correction is a new numbered instance,
  not a version bump of an existing one (see `ARTIFACT_STANDARD.md`).

## Level 3 — System / Package Version

Tracked in `package-manifest.json`'s `version` field and `CHANGELOG.md` — the version of the whole
repository as a distributable package. This Foundation does not change that version; the system
maintainers decide when a change (such as adding this Foundation layer) warrants a package-level
release, following whatever process `CHANGELOG.md`/`RELEASE_NOTES_*.md` already establish. Skill
Contract Version bumps (Level 1) do not automatically imply a Level 3 bump.

## Cross-Level Rule

A Level 1 major bump (breaking skill contract change) usually forces a Level 2 consideration for
any in-flight project using that skill (an artifact produced under the old contract may not
validate against the new `OUTPUT_SCHEMA.json`) — this is a migration concern the skill's own
`VERSION.md` changelog must call out explicitly when it occurs, not something this Foundation
resolves generically. A Level 1 patch/minor bump never requires any Level 2 action.

## Reporting a Version

Whenever this document, or any skill's own `VERSION.md`, states a version, it always uses the
three-part `MAJOR.MINOR.PATCH` form — never a bare number, a date-based version, or a "vNext"
placeholder. `skill-contract.schema.json`'s `version` field enforces this pattern
(`^\d+\.\d+\.\d+$`) for Level 1; artifact schemas enforce the same pattern for Level 2.
