# Review Criteria — design-system-engineer

Criteria `orchestrator`, `audit-agent` (if routed there), or a human reviewer applies before
accepting `design-system-specification`.

## Content criteria
1. **Mandate is real.** `mandate_source` resolves to an actual Strategy/Foundation-Creation/
   Recovery output or explicit request.
2. **Every section is sourced.** No architecture claim lacks a `source`.
3. **System, not screen.** Nothing specifies a screen-level visual decision — that remains
   `ui-designer`'s.
4. **Stack not re-chosen.** `implementation_mapping` assumes an already-accepted
   `technology_recommendation`; it never recommends a different one.
5. **Honest migration scope.** `migration_guide` reflects actual evidence of an existing system
   needing migration, not fabricated thoroughness.

## Structural criteria
6. Tracking fields present and correct.
7. `.md` and `.json` are content-identical.
8. `.json` validates against `OUTPUT_SCHEMA.json`.
9. On regeneration, `version` is incremented per `ARTIFACT_RULES.md`.

## Rejection handling
If `design-system-specification` fails any criterion above, `orchestrator` returns it to
`design-system-engineer` with the specific criterion cited; it re-runs `WORKFLOW.md` from the
relevant step.
