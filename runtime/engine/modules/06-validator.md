# Module 6 — Validator

| | |
|---|---|
| **Purpose** | The single gate every artifact and every task-assignment must clear before anything else in the system may treat it as real. The first stage of `../VALIDATION_PIPELINE.md`. |
| **Owns** | `reports/archive/runtime-contract-design.md` Contract 6 (Validation Contract). |
| **Inputs** | A produced artifact pair; a drafted `task-assignment`; a workflow definition; a package/skill manifest — whichever of the four validation targets is being checked. |
| **Outputs** | A validated pass, or a validation failure report naming the specific check that failed. |
| **Dependencies** | None upstream — the entry point every other module calls before proceeding. Feeds every module in the system; nothing downstream of this module ever receives unvalidated input. |
| **Failure Conditions** | See the table below — one row per validation target. |
| **Recovery Strategy** | A schema-invalid artifact is never passed downstream — returned to its producing skill as `draft` with the specific error. A malformed workflow/manifest halts before any assignment is issued — no synthetic structure is substituted. A `task-assignment` failing input-match is returned to Orchestrator for correction, not dispatched with a caveat. |
| **Boundary — never** | Judge domain quality — a schema-valid `prd` that is strategically weak still passes this module; that judgment belongs to Self Review, Audit Review, and the human. Never accept a "provisionally valid" result — validation is binary and immediate. |

## Validation Targets and Required Checks

| Target | Checks |
|---|---|
| A produced artifact pair | `.json` validates against `OUTPUT_SCHEMA.json`; `.md`/`.json` content parity; all six tracking fields present; claimed status transition legal per `../ARTIFACT_LIFECYCLE.md` |
| A drafted `task-assignment` | `inputs[]` exactly matches the target skill's `INPUT_CONTRACT.md` — no missing required input, no extraneous context |
| A workflow definition | `execution_order` references only skills in `skills_involved`; sequential numbering, no cycle; every `produces` entry named in `generated_artifacts` |
| A package/skill manifest | Parses as valid JSON; every field a loader depends on is present; every referenced path resolves to a real file |

## Related

- [`../../../reports/archive/runtime-contract-design.md`](../../../reports/archive/runtime-contract-design.md) Section 6.
- [`../VALIDATION_PIPELINE.md`](../VALIDATION_PIPELINE.md) — this module's place in the full
  four-stage pipeline.
