# Runtime Map

How `runtime/engine/`'s specification enforces the skill/workflow/artifact rules
`SKILL_MAP.md`, `WORKFLOW_MAP.md`, and `ARTIFACT_FLOW.md` describe. Full detail:
`runtime/engine/`. **Nothing here is executable** — consistent with every other document under
`runtime/`, this is a specification, not a shipped tool (Phase 1.2, added to close audit Finding
F7 — this page and its cross-references did not exist before this phase).

## Where Runtime Sits

```
Orchestrator (decides: workflow, assignment content, conflict resolution)
   -> Runtime (validates, records, blocks, or permits -- never originates)
   -> Skills (produce artifacts)
```

Runtime is a mediation layer, not a participant in the pipeline the way a skill is, and not the
decision-maker the way `orchestrator` is. See `runtime/engine/ARCHITECTURE.md` for the full
diagram this condenses.

## The Ten Modules (one-line each)

| # | Module | Enforces |
|---|---|---|
| 1 | State Machine | The four-value artifact lifecycle (`SKILL_MAP.md`'s Core Chain relies on this being legal) |
| 2 | Execution Context Store | The single authoritative "where is this project run right now" record |
| 3 | Gate Engine | The five mandatory gates `WORKFLOW_MAP.md`'s workflow table names |
| 4 | Event Router | The four canonical events that re-enter a project run |
| 5 | Policy Engine | Constitution/registry/manifest-derived predicates (e.g. no self-approval) |
| 6 | Validator | Structural conformance of every artifact and `task-assignment` |
| 7 | Artifact Lifecycle Manager | State Machine applied specifically to artifacts (`ARTIFACT_FLOW.md`'s per-artifact tracking) |
| 8 | Execution Logger | The append-only event/audit trail |
| 9 | Recovery Manager | Locking and rejection/retry escalation |
| 10 | Runtime API | The external operation surface (`submit_artifact`, `query_state`, etc.) |

Full detail on each: `runtime/engine/modules/`.

## The Six Contracts (canonical models, cross-referenced against the other three maps)

| Contract/Model | What it fixes | Cross-reference |
|---|---|---|
| Artifact lifecycle | 4 states: `draft`/`in_review`/`approved`/`superseded` | `ARTIFACT_FLOW.md`'s "Seven-Stage Lifecycle" section describes the review process around this same 4-state model |
| Gate model | 5 mandatory gates, 3 gate types | `WORKFLOW_MAP.md`'s per-workflow gate counts (5/5/5/5/4/4/1/0/0/0/0) are exactly this model applied per workflow |
| Approval model | 4 outcomes: `approved`/`approved_with_conditions`/`rejected`/`deferred` | `approval-agent`'s vocabulary, referenced throughout `SKILL_MAP.md`'s Cross-cutting Skills table |
| Event model | 4 events: `artifact_completed`/`human_gate_response`/`change_request`/`conflict_raised` | The mechanical re-entry points behind `SKILL_MAP.md`'s "Invocation Rule" (`Skill -> Orchestrator -> Next Skill`) |
| Validation pipeline | `Validator -> Policy -> Gate -> Execution` | Every module above and every artifact in `ARTIFACT_FLOW.md` passes through this before being treated as real |
| Persistence models | 6 models, each owned by exactly one module | `runtime/engine/PERSISTENCE.md`; connects to the CLI's existing generated files (`runtime-state.json` = Model 1) |

## Relationship to Orchestrator (the single governing rule)

*The Orchestrator may decide anything within its bounded discretion, but nothing it decides takes
effect until Runtime confirms the decision is legal.* See `skills/orchestrator/RESPONSIBILITIES.md`'s
"Relationship to Runtime" section (added Phase 1.2) for the skill-side statement of this same
rule, and `runtime/engine/ARCHITECTURE.md`'s "Orchestrator Integration Boundary" for the Runtime-side
statement.

## Runtime Governance (Phase 1.3)

How the ten modules and six contracts above are allowed to change over time — never a change to
what they already are. `runtime-governance/` defines change classification (Patch/Minor/Major),
the seven-stage change lifecycle, backward compatibility and migration rules, versioning across
five independent levels, and the registry (`RUNTIME_REGISTRY.md`) this Runtime Map's own module/
contract tables are kept in sync with. See `runtime-governance/README.md`'s Ownership section for
who may propose, approve, or reject a Runtime change — never Runtime itself, never a skill, always
a human.

## Related Documentation

- [`runtime/engine/README.md`](../../runtime/engine/README.md) — the full Runtime Engine
  specification this page condenses.
- [`runtime-governance/README.md`](../../runtime-governance/README.md) — how the specification
  above is governed and changed safely.
- [`runtime/engine/ARCHITECTURE.md`](../../runtime/engine/ARCHITECTURE.md) — the mediation-layer
  diagram and component boundaries in complete detail.
- [`SKILL_MAP.md`](./SKILL_MAP.md), [`WORKFLOW_MAP.md`](./WORKFLOW_MAP.md),
  [`ARTIFACT_FLOW.md`](./ARTIFACT_FLOW.md) — the three maps Runtime's modules enforce.
- [`phase-1.1-runtime-integration-audit.md`](../../reports/phase-1/phase-1.1-runtime-integration-audit.md) —
  the audit that found this page (and its cross-references) missing (Finding F7).
