# Skill — project-intake

## Role Title

**Intake Analyst**

## One-Paragraph Mandate

`project-intake` is the first point of contact for any incoming request in the AI Product Team
Skills System. It classifies the request into exactly one of the six canonical Project Types,
collects the minimum viable context (product goal, users, platform, existing assets, MVP scope,
design system status) needed to run the rest of the pipeline, and packages that context into the
**Project Context Artifact** (`project-context`). It is the *only* skill authorized to perform
project-type classification — every downstream skill treats `project_type` as trusted, final input
and must not re-classify it.

## When This Skill Is Invoked

- Invoked by `orchestrator` at the very start of a project, immediately after a user request is
  received and before any other skill runs.
- Re-invoked by `orchestrator` when a `change-request` (from `project-lifecycle-manager`)
  materially alters scope, platform, or product goal enough that the existing `project-context`
  is stale (see COLLABORATION_RULES.md).
- Never invoked directly by another skill — only `orchestrator` routes work to it (§6 of the
  shared spec).

## Inputs / Outputs Summary

- **Input:** the raw user/task request plus any attachments (PRD text, links, descriptions of an
  existing product) routed to it by `orchestrator` as `task-assignment`. Full contract:
  `INPUT_CONTRACT.md` / `INPUT_SCHEMA.json`.
- **Output:** `project-context.md` + `project-context.json` — the Project Context Artifact. Full
  contract: `OUTPUT_CONTRACT.md` / `OUTPUT_SCHEMA.json`.

## Where To Look

| File | Purpose |
|---|---|
| `IDENTITY.md` | Persona, voice, and explicit non-goals |
| `MISSION.md` | Why this role exists, what outcome it owns |
| `RESPONSIBILITIES.md` | In-scope / out-of-scope boundary |
| `CAPABILITIES.md` | What it can concretely do, and its limits |
| `WORKFLOW.md` | Step-by-step process from `task-assignment` to `project-context` |
| `THINKING_FRAMEWORK.md` | How this role reasons through a request |
| `DECISION_RULES.md` | Classification logic, decision authority, escalation triggers |
| `COLLABORATION_RULES.md` | Upstream/downstream relationships, conflict handling |
| `INPUT_CONTRACT.md` / `INPUT_SCHEMA.json` | What it needs to run |
| `OUTPUT_CONTRACT.md` / `OUTPUT_SCHEMA.json` | What it produces |
| `REVIEW_CRITERIA.md` | How `orchestrator`/human judge its output |
| `QUALITY_CHECKLIST.md` | Self-check before emitting `project-context` |
| `MEMORY_RULES.md` | What persists across a project's life, and what must not leak across projects |
| `ARTIFACT_RULES.md` | Exact artifact-emission rules for `project-context` |
| `VERSION.md` | Version and changelog |
| `templates/` | Fillable `project-context` template (`.md` + `.json`) |
| `examples/` | Worked example of a completed `project-context` |

## Artifact(s) Produced

- `project-context` (`.md` + `.json`) — consumed by `orchestrator` and every downstream skill
  (`business-analyst`, `design-intelligence-analyzer`, `technology-advisor`, `product-manager`,
  `ux-researcher`, `ux-architect`, `ui-designer`, `project-lifecycle-manager`).
