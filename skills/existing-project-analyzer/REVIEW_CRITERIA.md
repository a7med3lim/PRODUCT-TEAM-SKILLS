# Review Criteria — existing-project-analyzer

Criteria `orchestrator`, `audit-agent` (if routed there), or a human reviewer applies before
accepting `existing-project-analysis`.

## Content criteria
1. **Category matches evidence.** `system_category` is supported by `project_context`/
   `existing_system_material`, not asserted beyond it.
2. **Every finding is sourced.** No entry in any of the eight sections has an empty or vague
   `source`.
3. **No invented technical/UX/UI/architecture detail.** Nothing describes the existing system in
   a way not grounded in supplied material.
4. **Finding/recommendation boundary respected.** `improvement_roadmap`/`migration_report` never
   choose a technology, design, or product decision — they sequence and scope findings only.
5. **Design-system boundary respected.** `architecture_report.design_system_observation` stays
   high-level; no detailed token/component audit claim appears.
6. **Honest gaps.** `open_questions` captures anything unresolved; `gap_analysis` never fabricates
   a `desired_state_reference`.

## Structural criteria
7. Tracking fields present and correct.
8. `.md` and `.json` are content-identical.
9. `.json` validates against `OUTPUT_SCHEMA.json`.
10. On regeneration, `version` is incremented per `ARTIFACT_RULES.md`.

## Rejection handling
If `existing-project-analysis` fails any criterion above, `orchestrator` returns it to
`existing-project-analyzer` with the specific criterion cited; it re-runs `WORKFLOW.md` from the
relevant step rather than patching only the cited issue in isolation.
