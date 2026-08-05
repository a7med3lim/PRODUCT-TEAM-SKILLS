# Runtime Modules

Ten modules, in the order they participate in a run. See `../README.md`'s reconciliation table
for how these map onto the six contracts `reports/archive/runtime-contract-design.md` already defines plus four
newly-named modules this phase completes.

| # | Module | Owns | Contract/Model |
|---|---|---|---|
| 1 | [State Machine](./01-state-machine.md) | Legal artifact status transitions, in general | Contract 1 |
| 2 | [Execution Context Store](./02-execution-context-store.md) | The single authoritative project-run state record | Contract 4, Persistence Model 1 |
| 3 | [Gate Engine](./03-gate-engine.md) | The five mandatory gates and gate-type distinction | Contract 2, Persistence Model 3 |
| 4 | [Event Router](./04-event-router.md) | The four canonical events, routing and reporting | Contract 3 |
| 5 | [Policy Engine](./05-policy-engine.md) | Constitution/registry/manifest-derived predicates | Contract 5 |
| 6 | [Validator](./06-validator.md) | Structural conformance of every artifact and assignment | Contract 6 |
| 7 | [Artifact Lifecycle Manager](./07-artifact-lifecycle-manager.md) | State Machine applied specifically to artifacts | Persistence Model 2 |
| 8 | [Execution Logger](./08-execution-logger.md) | The append-only event/audit trail | Persistence Model 4 |
| 9 | [Recovery Manager](./09-recovery-manager.md) | Locking and retry/escalation | Persistence Models 5–6 |
| 10 | [Runtime API](./10-runtime-api.md) | The external, technology-agnostic operation surface | New — formalizes Blueprint Sections 7–8 |

## Module Interaction Rule (unchanged from the Blueprint)

Every module may call the Validator and consult the Policy Engine; no module may bypass either on
the theory that "this case is obviously fine." This is the internal expression of the Validation
Contract's invariant that validation is binary and immediate, with no provisionally-valid path
through any module.

## Page Format

Each module page below states, in the same order as `runtime/runtime-components.md`'s existing 10
components (so a reader familiar with that document finds this one immediately legible): Purpose,
Owns, Inputs, Outputs, Dependencies, Failure Conditions, Recovery Strategy, Boundary (what this
module must never do).
