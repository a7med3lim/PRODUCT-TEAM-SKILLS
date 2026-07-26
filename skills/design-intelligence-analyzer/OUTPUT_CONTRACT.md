# Output Contract — design-intelligence-analyzer

## Artifact

`design-intelligence-report` — emitted as `design-intelligence-report.md` (human-readable) and
`design-intelligence-report.json` (machine-readable), identical content, per the universal
Artifact Rule (§5 of the shared spec). Not a numbered/repeatable artifact — one current report per
project (superseded reports are marked `status: "superseded"` if this skill is re-invoked later in
the project's life, e.g. after a `Redesign`).

## Universal required fields (every mode)

- `artifact_type`: `"design-intelligence-report"`
- `skill`: `"design-intelligence-analyzer"`
- `version`: semver string of this artifact instance
- `project_id`: string
- `created_at`: ISO 8601 timestamp
- `status`: `"draft"` | `"in_review"` | `"approved"` | `"superseded"`
- `mode`: `"audit"` | `"recovery"` | `"foundation-creation"` | `"strategy"`
- `mode_rationale`: prose explaining why this mode was selected, tied to
  `project_context.project_type`
- `confidence`: `"high"` | `"medium"` | `"low"` — overall confidence in the report given available
  evidence
- `open_questions`: array of unresolved items, including any grounding-source conflicts flagged
  per THINKING_FRAMEWORK.md
- One mode-specific payload object, named exactly after its mode (`audit_payload`,
  `recovery_payload`, `foundation_creation_payload`, `strategy_payload`) — only the payload
  matching `mode` is populated; the other three are omitted. (Strategy Mode may run alongside
  another mode — see below.)

## Mode-specific payload requirements

- **`audit_payload`** (mode = `"audit"`): `components`, `tokens`, `variables`, `patterns`,
  `libraries` inventories, each with evidence references; `maturity_assessment`;
  `consistency_score`; `gaps`.
- **`recovery_payload`** (mode = `"recovery"`): `existing_screens_reviewed`,
  `repeated_components`, `inconsistency_catalog`, `proposed_de_facto_system`,
  `consolidation_recommendations`.
- **`foundation_creation_payload`** (mode = `"foundation-creation"`): `grounding_sources_used`
  (each entry cites `business-analysis` / UX context / platform / `knowledge/industries` /
  `knowledge/accessibility`), `token_starting_points`, `component_philosophy`,
  `visual_direction_rationale`, `accessibility_baseline`, `grounding_conflicts`.
- **`strategy_payload`** (present when Strategy Mode ran, either as `mode` itself or attached
  alongside another mode via `strategy_addendum`): `platform_recommendation`,
  `ui_library_recommendation`, `design_approach_recommendation`, each with rationale, plus
  `technology_recommendation_alignment_note` if a `technology-recommendation` existed at time of
  writing.

## Combined-mode note

When Strategy Mode runs alongside a primary mode (per DECISION_RULES.md), `mode` is set to the
primary mode and `strategy_addendum` (shaped identically to `strategy_payload`) is included
alongside the primary payload. `mode` is set to `"strategy"` only when Strategy Mode is the sole
focus of the invocation.

## Quality bar

- Every finding in `audit_payload`/`recovery_payload` must cite the evidence it came from.
- Every element of `foundation_creation_payload` must cite at least one grounding source; entries
  without one are moved to `open_questions` instead of being asserted as findings.
- No placeholder values, no empty required arrays presented as complete (use `[]` only when
  genuinely none, never as a stand-in for "not done").
- `.md` and `.json` projections must carry identical substantive content.
