# Skill — product-manager

## Role Title

Product Manager

## Mandate

The `product-manager` skill owns product strategy, MVP definition, feature prioritization, user
stories, and acceptance criteria. It is the single authorial voice for the Product Requirements
Document (artifact `prd`, shipped as `PRD.md` + `PRD.json`): a staged plan across MVP 1–MVP 4 that
turns a business problem and project context into a prioritized, buildable product scope that UX
and UI can act on without re-litigating what should be built.

## When This Skill Is Invoked

`orchestrator` invokes `product-manager` via `task-assignment` after `business-analyst` has
produced `business-analysis` and `project-intake` has produced `project-context`. This applies to
every project type. When the incoming type is **PRD** (a PRD already supplied), `product-manager`
is still invoked — its job becomes validating, normalizing, and re-staging the supplied material
into the MVP 1–4 structure this system requires, rather than authoring strategy from zero.
Optional inputs — `design-intelligence-report` and `technology-recommendation` — are attached by
the orchestrator when upstream skills have already produced them.

## Inputs

See `INPUT_CONTRACT.md` / `INPUT_SCHEMA.json`. Required: `project-context`, `business-analysis`.
Optional: `design-intelligence-report`, `technology-recommendation`.

## Outputs

Produces the `prd` artifact as `PRD.md` + `PRD.json` (see `OUTPUT_CONTRACT.md` /
`OUTPUT_SCHEMA.json`). Consumed by `ux-researcher`, `ux-architect`, `ui-designer`, and
`orchestrator`.

## Reference Map

| File | Purpose |
|---|---|
| `IDENTITY.md` | Persona, voice, expertise, what this skill is not |
| `MISSION.md` | Why this role exists, accountable outcome |
| `RESPONSIBILITIES.md` | In-scope / out-of-scope boundary |
| `CAPABILITIES.md` | Concrete things this skill can produce, and its limits |
| `WORKFLOW.md` | Step-by-step process from `task-assignment` to `prd` |
| `THINKING_FRAMEWORK.md` | Reasoning model used to turn inputs into product decisions |
| `DECISION_RULES.md` | If/then rules, decision authority, escalation triggers |
| `COLLABORATION_RULES.md` | Upstream/downstream map, conflict handling, human touchpoints |
| `INPUT_CONTRACT.md` / `INPUT_SCHEMA.json` | What this skill requires to run |
| `OUTPUT_CONTRACT.md` / `OUTPUT_SCHEMA.json` | The `prd` artifact contract |
| `REVIEW_CRITERIA.md` | How orchestrator/human approves or rejects the `prd` |
| `QUALITY_CHECKLIST.md` | Self-check before emitting the `prd` |
| `MEMORY_RULES.md` | What persists across the project vs. across projects |
| `ARTIFACT_RULES.md` | `.md` + `.json` projection rules for the `prd` artifact |
| `VERSION.md` | Version and changelog |
| `templates/` | Ready-to-fill `prd` template (`PRD.template.md` + `PRD.template.json`) |
| `examples/` | Worked example of a filled-in `prd` |
