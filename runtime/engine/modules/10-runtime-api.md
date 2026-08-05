# Module 10 — Runtime API

**The one genuinely new specification this phase contributes.** Every other module reconciles
already-approved design into a named page; this module formalizes what
`reports/archive/runtime-architecture-blueprint.md` Sections 7–8 (Skill Adapter Boundary, Orchestrator Integration
Boundary) already described in prose, as a named, technology-agnostic **operation set** — what
Runtime exposes, never how it is called. No protocol (REST/RPC/function-call/message-queue), no
serialization format beyond "the same `.md`+`.json`/JSON shapes every other module already uses,"
and no language is specified anywhere below.

| | |
|---|---|
| **Purpose** | The single external surface through which Orchestrator, the Adapter Layer (on a skill's behalf), and a future CLI/host application interact with Runtime. Nothing outside Runtime calls any of the nine modules above directly — every interaction crosses this surface. |
| **Owns** | No contract of its own — this module is purely a surface over Contracts 1–6, exposing their combined behavior as named operations. |
| **Inputs** | Calls from Orchestrator (proposed actions), the Adapter Layer (artifact pairs, on a skill's behalf), and a future CLI (`ai-team status`/`continue` style queries — see `../../cli/CLI_REFERENCE.md`). |
| **Outputs** | PASS/FAIL verdicts (from the Validation Pipeline), current-state query results (from the Execution Context Store), and event acknowledgments (from the Event Router). |
| **Dependencies** | Every other module — this is the composition surface, not a ninth peer contract. |
| **Failure Conditions** | A caller invokes an operation this module doesn't expose; a caller attempts to bypass this surface and address an internal module directly (a boundary violation to detect and refuse, not merely discourage). |
| **Recovery Strategy** | An unrecognized operation is refused with the valid operation list, never guessed at. A detected direct-module-access attempt is refused and logged by the Execution Logger as a boundary-violation event — this module exists specifically so no caller has a legitimate path around it. |
| **Boundary — never** | Add a capability not already present in Contracts 1–6 — this module exposes existing behavior, it does not extend it. Never skip the Validation Pipeline (`../VALIDATION_PIPELINE.md`) for any operation, regardless of caller. |

## Operation Set (technology-agnostic — names and shapes, not a calling convention)

| Operation | Caller | Consumes | Produces | Routes to |
|---|---|---|---|---|
| `submit_artifact` | Adapter Layer (on a skill's behalf) | An artifact pair | PASS (with new `lifecycle_status`) or FAIL (validation errors) | Validator → State Machine → Artifact Lifecycle Manager → Execution Context Store → Gate Engine → Event Router |
| `submit_assignment` | Orchestrator | A drafted `task-assignment` | PASS or FAIL (input-mismatch errors) | Validator → Policy Engine |
| `submit_event` | Adapter Layer / Orchestrator | One of the four canonical events (`../EVENT_MODEL.md`) | Routing acknowledgment, or FAIL (invalid event shape) | Validator → Event Router → (State Machine / Gate Engine / Execution Context Store, per event type) |
| `query_state` | Orchestrator, a future CLI | A `project_id` | The current Runtime State record (`../RUNTIME_STATE.md`) | Execution Context Store (read-only) |
| `query_gate_status` | Orchestrator, a future CLI | An artifact reference | The Gate Record for that artifact, if any | Gate Engine (read-only) |
| `query_history` | A future CLI, Recovery Manager (for replay) | A `project_id`, optional event-type filter | An ordered Event Store slice | Execution Logger (read-only) |
| `check_policy` | Any module, prior to proposing an action | A proposed action description | PASS or FAIL (predicate + principle cited) | Policy Engine |

**Every operation above is a specific, named instance of the Validation Pipeline
(`../VALIDATION_PIPELINE.md`)** — `submit_*` operations enter at Validator; `query_*` operations
are read-only and bypass the write side of the pipeline entirely (a read is never a proposed
action, so it needs no Policy/Gate check), consistent with `reports/archive/runtime-architecture-blueprint.md`'s
storage-boundary distinction between execution-state *writes* (Runtime's exclusive authority) and
*reads* (available to any module or caller that needs "where is this project run right now").

## Relationship to the CLI (Phases 0.5–0.6)

`runtime/cli/CLI_REFERENCE.md`'s `ai-team status`/`ai-team continue` commands are the first
described *callers* of this module's `query_state`/`query_gate_status` operations — those CLI
commands already describe reading `runtime-state.json`/`project.manifest.json` and reporting
state; this module is what a future implementation would actually call to do that reading, rather
than the CLI re-deriving state on its own. No CLI document is redesigned by this observation — see
`../../cli/CLI_REFERENCE.md`'s own updated cross-reference.

## Related

- [`../../../reports/archive/runtime-architecture-blueprint.md`](../../../reports/archive/runtime-architecture-blueprint.md)
  Sections 7–8, the informal source this module formalizes.
- [`../VALIDATION_PIPELINE.md`](../VALIDATION_PIPELINE.md) — every operation's underlying pipeline.
- [`../../cli/CLI_REFERENCE.md`](../../cli/CLI_REFERENCE.md) — the CLI commands this module's
  query operations would serve.
