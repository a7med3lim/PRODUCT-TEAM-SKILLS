# Artifact Rules — ui-designer

Specialization of the universal Artifact Rule (§5 of the shared spec) to this skill's output.

## Artifact Names

- `ui-specification` — single artifact family (not numbered/repeatable). One current
  specification per project at a time; supersession, not numbering, tracks history.
- **Figma Hand-Off package** — the repo-root shared structure at `templates/figma-hand-off/00-
  ai-design-instructions/` through `08-figma-build-instructions/`. `ui-designer` is the only
  skill that populates it, once `ui-specification` reaches `status: approved` and (for stage `00`
  — see below) once `design-prompt-generator` has produced `design-generation-prompt` from that
  approved specification. The package is not a `.md`+`.json` pair like other artifacts — it is
  nine numbered stage folders, each holding the content proper to that stage (see `WORKFLOW.md`
  and `OUTPUT_CONTRACT.md` for the per-stage content mapping). Populating it is additive: it never
  deletes or restructures the folder itself. **Stage `00-ai-design-instructions` is the one
  exception to "derived from `ui-specification`":** its content is populated from
  `design-generation-prompt` (owned and produced by `design-prompt-generator`) — `ui-designer`
  places that artifact's content into the stage, it does not author the mode/reuse-rules content
  itself. `ui-designer` remains the sole populator of the package as a whole; ownership of
  `ui-specification` and the package itself does not move.

## Dual Projection (ui-specification)

- `ui-specification.md` — human-readable: visual direction narrative, component mapping table,
  per-screen specs in prose+table form, design tokens as readable tables (grouped by category),
  UI rules as a bulleted per-component rule set. For human review at `orchestrator`'s approval
  gate (the third and final mandatory gate, after `prd` and `ux-decision-record`).
- `ui-specification.json` — machine-readable: exact structure per `OUTPUT_SCHEMA.json`, and the
  structured source for populating the Figma Hand-Off package.
- Both projections carry identical content — no information present in one and absent from the
  other.

## Required Tracking Fields (JSON projection)

`artifact_type` (`"ui-specification"`), `skill` (`"ui-designer"`), `version`, `project_id`,
`created_at`, `status` (`draft` / `in_review` / `approved` / `superseded`), `mode` (`"audit"` /
`"foundation-creation"`, copied from `design-intelligence-report.mode`).

## Sourcing Discipline

Every `design_tokens` entry and every `component_mapping` entry must carry a non-empty `source`
field pointing back into `design-intelligence-report` (or, for `component_mapping`, the enum
`existing-system` / `foundation-strategy`). A token or component mapping with no traceable source
is a `QUALITY_CHECKLIST.md` failure — this skill never invents visual decisions; see
`DECISION_RULES.md`.

## Versioning and Supersession

- First emission for a project: `version: "1.0.0"`, `status: "draft"`.
- On `orchestrator` routing to human approval: `status: "in_review"`.
- On approval: `status: "approved"` — this triggers Figma Hand-Off package population.
- On rework (change-request or conflict-driven revision): increment `version` per semver (see
  `VERSION.md`) — a token/component removal or renamed screen spec is a major bump; additive
  screens/tokens/rules are a minor bump; visual-copy or clarification fixes are a patch bump. Mark
  the prior approved version `status: "superseded"` only once the new version reaches `approved`,
  and re-populate the Figma Hand-Off package from the new approved version.
- Exactly one `status: "approved"` `ui-specification` exists per project at any time.

## Naming Discipline

Always reference this artifact as `ui-specification` and the hand-off deliverable as the
"Figma Hand-Off package" in cross-skill communication — never "design spec", "UI doc", or "Figma
export" — so `orchestrator` and downstream tooling can match them unambiguously against §4 of the
shared spec.
