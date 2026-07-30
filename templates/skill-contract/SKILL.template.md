# SKILL: {{Role Title}}

## Role title
{{Role Title}} — {{one-line description of the specialty}}.

## Mandate
{{One paragraph: what this skill turns raw/upstream input into, and what it deliberately does
not do — the second half matters as much as the first.}}

## When this skill is invoked
`orchestrator` invokes `{{skill-name}}` {{when — after which upstream skill, for which project
types, and any re-invocation triggers}}.

## What it produces
One artifact {{pair/set}}: `{{primary-artifact-name}}.md` + `{{primary-artifact-name}}.json`.
Consumed by `{{downstream-skill(s)}}`.

## How to use this skill file set
Read in this order for full context:
1. `IDENTITY.md` — who this role is and is not.
2. `MISSION.md` — why the role exists.
3. `RESPONSIBILITIES.md` — in-scope / out-of-scope boundary.
4. `CAPABILITIES.md` — what it can actually produce.
5. `WORKFLOW.md` — step-by-step process.
6. `THINKING_FRAMEWORK.md` — how it reasons.
7. `DECISION_RULES.md` — authority boundaries and escalation.
8. `COLLABORATION_RULES.md` — upstream/downstream relationships.
9. `INPUT_CONTRACT.md` / `INPUT_SCHEMA.json` — what it consumes.
10. `OUTPUT_CONTRACT.md` / `OUTPUT_SCHEMA.json` — what it emits.
11. `REVIEW_CRITERIA.md` / `QUALITY_CHECKLIST.md` — how output is judged.
12. `MEMORY_RULES.md` — what persists across the project lifecycle.
13. `ARTIFACT_RULES.md` — artifact packaging rules.
14. `VERSION.md` — version and changelog.

Templates and worked examples live in `templates/` and `examples/`.
