# Output Contract — existing-project-analyzer

## Artifact
`existing-project-analysis` — emitted as `existing-project-analysis.md` (human-readable) and
`.json` (machine-readable), same content, per the universal Artifact Rule. One bundled artifact
covering all eight analysis sections, following the same single-artifact/multiple-section pattern
`design-intelligence-report` already established, rather than eight separate artifact families.

## Required fields (JSON projection)
- Tracking fields: `artifact_type` (`"existing-project-analysis"`), `skill`
  (`"existing-project-analyzer"`), `version`, `project_id`, `created_at`, `status`
  (`draft`/`in_review`/`approved`/`superseded`).
- `system_category`: one of `"saas"`, `"website"`, `"mobile-app"`, `"design-system"`, `"codebase"`,
  `"ai-workflow"` (Phase 0.4 — the existing system's request is centered on an already-shipped
  AI/LLM feature, e.g. a chatbot or AI-assisted search, needing improvement), `"mixed"`.
- `evidence_disclosure`: mandatory statement naming exactly what material this analysis was
  performed against (no live crawling/execution capability — see `CAPABILITIES.md`).
- `gap_analysis`: array of `{area, current_state, desired_state_reference (nullable), severity
  (low/medium/high), source}`.
- `technical_analysis`: array of `{component_or_system, finding, risk_level (low/medium/high),
  source}`.
- `ux_audit`: array of `{area, finding, severity (low/medium/high), source}`.
- `ui_audit`: array of `{area, finding, severity (low/medium/high), source}`.
- `architecture_report`: object `{summary, components (array), integration_points (array),
  design_system_observation (nullable, high-level only), source}`.
- `dependency_map`: array of `{dependency_name, type, notes, risk_level (low/medium/high),
  source}`.
- `improvement_roadmap`: array of `{recommendation, priority (low/medium/high), rationale,
  depends_on (array of other roadmap item references)}` — advisory sequencing, not a commitment.
- `migration_report`: object `{migration_needed (boolean), migration_scope, risks (array), source}`.
- `open_questions`: array of unresolved analysis gaps.

## Quality bar
- Every finding across every section cites a `source` resolving to supplied
  `existing_system_material` (or, where used, `business_analysis`/`design_intelligence_report`) —
  never an unattributed claim about a system this skill cannot see directly.
- `gap_analysis` never invents a `desired_state_reference` — it is `null` with a stated reason if
  no goal artifact was supplied yet.
- `architecture_report.design_system_observation` stays high-level (existence/condition only) —
  any token/component-level claim belongs to `design-intelligence-analyzer`, not here.
- `improvement_roadmap`/`migration_report` state findings and sequencing only — never a
  technology choice (that's `technology-advisor`'s) or a design decision (that's `ux-architect`'s/
  `ui-designer`'s).
- `.md` and `.json` projections are content-identical; `.json` validates against
  `OUTPUT_SCHEMA.json`.
