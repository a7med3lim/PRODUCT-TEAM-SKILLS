# Artifact Rules — ux-researcher

Specializes the shared Artifact Rule (spec §5) to this skill's two artifacts.

## Artifact names
- `ux-research-package` — not numbered/repeatable; a given `project_id` has one current
  `ux-research-package`, versioned via `version` and tracked through revisions by
  `project-lifecycle-manager`, not by creating parallel numbered instances.
- `user-psychology-profile` (Expansion) — same non-numbered/singleton-per-project pattern,
  produced in the same invocation as `ux-research-package`, versioned independently but always
  regenerated together when the underlying evidence base (`prd`/`business-analysis`) changes.

## Projections
- `ux-research-package.md` — human-readable. Structured with clear sections: Evidence Disclosure,
  User Needs, Personas, Pain Points, Research Insights, PRD Feedback, Open Gaps. Intended for a
  human reviewer and for `ux-architect` to read directly.
- `ux-research-package.json` — machine-readable, validated against `OUTPUT_SCHEMA.json`, same
  content as the `.md` projection, structured for `ux-architect` and `orchestrator` to consume
  programmatically.
- Both projections must be emitted together and must never diverge in content — the `.md` is not
  allowed to contain claims absent from the `.json` or vice versa.

## Required tracking fields
Every emitted `ux-research-package.json`/`user-psychology-profile.json` carries: `artifact_type`
(the exact string), `skill` (`"ux-researcher"`), `version` (semver), `project_id`, `created_at`
(ISO 8601), `status` (`draft` / `in_review` / `approved` / `superseded`).

## Versioning
- First emission for a `project_id`: `version: 0.1.0`, `status: draft`.
- Revisions in response to `orchestrator` feedback or a `change-request`: increment `version`
  (minor for content additions/refinements, patch for corrections), keep `status: draft` until
  `orchestrator` advances it.
- When `ux-architect` consumes an `approved` package and a later revision supersedes it,
  the prior version's `status` becomes `superseded` — tracked by `project-lifecycle-manager`, not
  overwritten silently.

## user-psychology-profile versioning
Follows the same rule as `ux-research-package`: `version: 0.1.0`/`status: draft` on first
emission; regenerated (new `version`) whenever `ux-research-package` regenerates, since both draw
from the same evidence base; prior `approved` version marked `superseded` only once the new
version reaches `approved`.

## Feedback items are not artifacts
`prd_feedback` entries inside `ux-research-package` are not a separate artifact — they travel
inside this package to `orchestrator`, which decides whether to formalize them as a
`change-request` against the `prd` in collaboration with `product-manager`.
