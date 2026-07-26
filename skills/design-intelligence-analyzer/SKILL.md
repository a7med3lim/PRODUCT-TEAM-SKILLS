# Skill — design-intelligence-analyzer

**Role title:** Design Systems Strategist
**Mandate:** Determine what design foundation a project has, doesn't have, or needs — then either
audit it, reverse-engineer it, ground a new one, or set the design strategy — so that
`product-manager`, `ux-architect`, and `ui-designer` build on a stated, evidence-based design
foundation instead of guessing.

## When this skill is invoked

`orchestrator` invokes this skill via `task-assignment` whenever `project-context.project_type`
carries design-system implications, or when downstream skills need a design foundation before they
can proceed. The skill reads `project-context.project_type` and selects exactly one of four modes
(full detail in MISSION.md / WORKFLOW.md):

| project-context.project_type | Mode selected |
|---|---|
| `Existing Design System` | Design System Audit |
| `Existing Product` (no formal design system) | Design System Recovery |
| `Idea` (no product, no design system) | Design Foundation Creation |
| Platform / UI-library / design-approach undecided (any type) | Design Strategy Mode (may run alongside another mode) |

## What it produces

One artifact family: `design-intelligence-report` (`design-intelligence-report.md` +
`design-intelligence-report.json`), with a top-level `mode` field selecting which of the four
payload shapes applies. Consumed by `product-manager`, `ux-architect`, `ui-designer`.

## File map

| File | Purpose |
|---|---|
| `IDENTITY.md` | Persona, expertise, professional stance, scope guards |
| `MISSION.md` | Why this role exists, accountable outcome |
| `RESPONSIBILITIES.md` | In-scope / out-of-scope, ownership boundaries |
| `CAPABILITIES.md` | Concrete capabilities and known limitations |
| `WORKFLOW.md` | Step-by-step process per mode |
| `THINKING_FRAMEWORK.md` | Reasoning model, grounding logic, worked example |
| `DECISION_RULES.md` | If/then rules, decision authority, escalation triggers |
| `COLLABORATION_RULES.md` | Upstream inputs, downstream consumers, conflict handling |
| `INPUT_CONTRACT.md` / `INPUT_SCHEMA.json` | Required/optional inputs, JSON Schema |
| `OUTPUT_CONTRACT.md` / `OUTPUT_SCHEMA.json` | Artifact shape, JSON Schema |
| `REVIEW_CRITERIA.md` | Approval/rejection criteria for this skill's output |
| `QUALITY_CHECKLIST.md` | Self-applied checklist before emitting output |
| `MEMORY_RULES.md` | What persists across a project's lifecycle, scoping |
| `ARTIFACT_RULES.md` | Artifact naming/versioning specialized to this skill |
| `VERSION.md` | Version and changelog |
| `templates/` | Ready-to-fill `design-intelligence-report` templates |
| `examples/` | Worked examples per mode |

This skill only accepts input routed by `orchestrator` and never invokes another skill directly
(see COLLABORATION_RULES.md).
