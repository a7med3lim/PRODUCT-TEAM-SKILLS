# Artifact Rules — design-prompt-generator

Specializes the universal Artifact Rule (`skills/_foundation/ARTIFACT_STANDARD.md`) to this
skill's four artifacts (one always-produced, three conditional — see `OUTPUT_CONTRACT.md`).

## Artifact 1 — `design-generation-prompt` (always produced)
- Shipped as a pair: `design-generation-prompt.md` (human-readable, for `ui-designer`/human
  review) and `design-generation-prompt.json` (machine-readable, validated against
  `OUTPUT_SCHEMA.json`).
- Both projections carry identical content — the `.md` is a readable rendering of the same fields
  defined in `OUTPUT_SCHEMA.json`, not a separate narrative.
- Non-numbered (singleton-per-project): exactly one current `design-generation-prompt` per project
  at a time; supersession, not numbering, tracks history — same pattern as `ui-specification`.

## Artifacts 2–4 — conditional derivatives
- `figma-design-prompt`, `implementation-context`, `component-generation-guide` — each shipped as
  a `.md`+`.json` pair on the same terms as Artifact 1 (content-identical projections, validated
  against their `$defs` entry in `OUTPUT_SCHEMA.json`), and each non-numbered/singleton-per-project
  on the same supersession model.
- Produced only when `INPUT_CONTRACT.md`'s Preconditions are met for that artifact
  (`target_engines`/`component_generation_requested`) — never unconditionally, per
  `OUTPUT_CONTRACT.md`'s Quality Bar.
- Each carries a required `source_ref` field pointing at the exact `design-generation-prompt`
  instance (`project_id` + `version`) it renders. A conditional artifact is never emitted without a
  resolvable `source_ref` — there is no such thing as a `figma-design-prompt`,
  `implementation-context`, or `component-generation-guide` that does not derive from a specific,
  already-emitted `design-generation-prompt`.

## Required tracking fields (JSON projection)
Every emission of every one of the four artifacts carries: `artifact_type` (the exact string named
above), `skill` (`"design-prompt-generator"`), `version` (semver, starting `"1.0.0"`), `project_id`
(matches the source `ui-specification`'s `project_id`), `created_at` (ISO 8601), `status`
(`draft`/`in_review`/`approved`/`superseded`).

## Sourcing Discipline
Every `prompt_directives` entry must carry a non-empty `source` field pointing back into
`ui_specification` (or, when used, `design_intelligence_report`) — the same discipline
`skills/ui-designer/ARTIFACT_RULES.md` already applies to `design_tokens`/`component_mapping`
sourcing. A directive with no traceable source is a `QUALITY_CHECKLIST.md` failure — this skill
never invents an execution instruction; see `DECISION_RULES.md`.

## Versioning and Supersession
- First emission for a project: `version: "1.0.0"`, `status: "draft"`.
- On `orchestrator` routing to review (as part of, or ahead of, the Figma Hand-Off package's own
  review): `status: "in_review"`.
- On acceptance: `status: "approved"`.
- On regeneration (source `ui-specification` revised via `change-request`, or a corrected source
  mapping following a producer dispute): increment `version` per semver (see `VERSION.md`) — a
  `mode` change or a directive removal is a major bump; additive directives/engine adaptations are
  a minor bump; phrasing-only corrections are a patch bump. Mark the prior `approved` version
  `status: "superseded"` only once the new version reaches `approved`.
- Exactly one `status: "approved"` `design-generation-prompt` exists per project at any time.
- Each conditional artifact (`figma-design-prompt`, `implementation-context`,
  `component-generation-guide`) versions independently on the same rule, but any regeneration of
  `design-generation-prompt` invalidates every conditional artifact whose `source_ref` still points
  at the superseded version — those must be regenerated (or marked `superseded`) before being
  handed off again, so no conditional artifact is ever left rendering a stale source.

## Handoff
- This skill always emits every artifact pair back to `orchestrator`; it never writes directly into
  `ui-designer`'s working context or an external design tool.
- `orchestrator` is responsible for routing `design-generation-prompt` to `ui-designer`, which
  places its content into the Figma Hand-Off package's `00-ai-design-instructions` stage — this
  does not change `ui-designer`'s existing ownership of that package, per
  `docs/reports/design-prompt-generator-impact-report.md`'s Section 2 ownership-conflict resolution.
- `orchestrator` routes `figma-design-prompt` to Figma AI/MCP workflows (and to `ui-designer` as an
  optional supplement, never a replacement), `implementation-context` to the requested external
  AI coding tool, and `component-generation-guide` to the requested external AI UI generator — see
  `COLLABORATION_RULES.md`.

## Naming Discipline
Always reference each artifact by its exact registered name — `design-generation-prompt`,
`figma-design-prompt`, `implementation-context`, or `component-generation-guide` — never "AI
prompt," "Figma prompt," or "design brief" — so `orchestrator` and downstream tooling can match
each one unambiguously against the artifact registry.
