# Artifact Rules — technology-advisor

Specialization of the universal Artifact Rule (spec §5) to this skill's output.

## Artifact Name

`technology-recommendation` — single artifact, not numbered/repeatable. `technology-advisor`
produces at most one live `technology-recommendation` per `project_id` at a time; a re-invocation
after a material `project-context` change supersedes the prior one (`status: superseded` on the
old artifact, `status: draft` on the new).

## Projections

- `technology-recommendation.md` — human-readable, for `product-manager` and `ui-designer` (and
  any human reviewer at a downstream approval gate) to read directly.
- `technology-recommendation.json` — machine-readable, validated against `OUTPUT_SCHEMA.json`,
  for `product-manager` and `ui-designer` to consume programmatically.
- Both projections carry identical content; the `.md` is a rendering of the same fields as the
  `.json`, never a divergent narrative.

## Required Metadata Fields (JSON projection)

- `artifact_type`: always `"technology-recommendation"`.
- `skill`: always `"technology-advisor"`.
- `version`: semver of this skill's output contract at time of emission.
- `project_id`: the project this recommendation belongs to.
- `created_at`: ISO 8601 timestamp.
- `status`: one of `draft` / `in_review` / `approved` / `superseded`. `technology-advisor` always
  emits with `status: draft`; downstream skills and `orchestrator` transition status as the
  recommendation is reviewed/accepted — this skill never sets status beyond `draft` itself.

## Consumption

- Consumed by `product-manager` and `ui-designer`, routed by `orchestrator`.
- Never consumed directly by `business-analyst`, `ux-researcher`, `ux-architect`,
  `design-intelligence-analyzer`, or `project-lifecycle-manager` — if any of those need
  technology context, `orchestrator` relays it explicitly.
