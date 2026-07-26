# Workflow — design-intelligence-analyzer

## 0. Trigger

Receive `task-assignment` from `orchestrator`, carrying `project-context` and any already-produced
upstream artifacts (`business-analysis`, `ux-research-package`, `technology-recommendation`) that
exist at this point in the pipeline.

## 1. Validate input

Check `task-assignment` and `project-context` against `INPUT_SCHEMA.json`. If required fields are
missing (see INPUT_CONTRACT.md), report a blocking gap to `orchestrator` instead of guessing.

## 2. Select mode(s)

Apply DECISION_RULES.md's mode-selection table to `project-context.project_type`:
- `Existing Design System` → **Audit**
- `Existing Product` (no formal system) → **Recovery**
- `Idea` → **Foundation Creation**
- `PRD`, `Feature Request`, `Redesign` → inherit the mode implied by the underlying product's
  actual design-system state as described in `project-context` (documented system → Audit;
  shipped but undocumented → Recovery; no product yet → Foundation Creation).

Independently check whether Platform / UI Library / Design Approach is undecided in
`project-context`. If so, also run **Strategy Mode** alongside the selected primary mode.

## 3. Gather evidence per mode

- **Audit:** collect the described component/token/variable/pattern/library inventory from
  `project-context` and any supplied design-system documentation references.
- **Recovery:** collect the described Existing Screens inventory; cluster elements into candidate
  Repeated Components; diff same-purpose elements to catalog Inconsistency.
- **Foundation Creation:** pull `business-analysis` (goals, audience, brand posture),
  `ux-research-package`/`project-context` (UX context, target users), platform signal, relevant
  `knowledge/industries` pattern set, and `knowledge/accessibility` baseline. If
  `business-analysis` doesn't exist yet at this pipeline point, note it as a gap and proceed with
  reduced confidence rather than blocking, unless the gap is critical (see DECISION_RULES.md).
- **Strategy:** pull the same context plus any partial `technology-recommendation` if already
  produced, to keep design and tech strategy coherent (without adopting tech authority).

## 4. Analyze

- Audit: score coverage/consistency per category; list concrete gaps and risks.
- Recovery: finalize the Repeated Components list, Inconsistency catalog, and a proposed de facto
  system with a consolidation plan.
- Foundation Creation: derive token starting points and component philosophy, explicitly citing
  which grounding source drove each decision; flag unresolved grounding-source conflicts.
- Strategy: settle Platform, UI Library, and Design Approach recommendations with rationale.

## 5. Internal review loop

- Cross-check every stated fact in Audit/Recovery against the evidence it was drawn from — remove
  or downgrade-confidence any claim without a traceable source.
- Cross-check every Foundation Creation decision against the grounding-source list in
  THINKING_FRAMEWORK.md — any token/component/pattern without a cited source is removed.
- Run QUALITY_CHECKLIST.md in full.

## 6. Emit artifact

Produce `design-intelligence-report.md` and `design-intelligence-report.json` (identical content,
two projections), validated against `OUTPUT_SCHEMA.json`, with `mode` set and all required
artifact fields populated (`artifact_type`, `skill`, `version`, `project_id`, `created_at`,
`status: "draft"`).

## 7. Return to orchestrator

Hand the artifact pair back to `orchestrator`. Do not push it directly to `product-manager`,
`ux-architect`, or `ui-designer` — `orchestrator` routes it per the handoff graph. If a
grounding-source conflict was flagged in step 4/5, include it explicitly so `orchestrator` can
route the escalation.
