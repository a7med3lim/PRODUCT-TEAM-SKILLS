# Module 4 — Event Router

| | |
|---|---|
| **Purpose** | Route the four canonical events to the modules that must act on them, and report outcomes/eligibility back to Orchestrator — a report, never a command. Makes explicit what was previously implicit `resume_signal` dispatch logic in `orchestrator/WORKFLOW.md`. |
| **Owns** | `reports/archive/runtime-contract-design.md` Contract 3 (Event Contract). |
| **Inputs** | One of the four canonical events (`artifact_completed`, `human_gate_response`, `change_request`, `conflict_raised`), already passed the Validator's shape check. |
| **Outputs** | For `artifact_completed`/`human_gate_response`: newly-eligible step notifications to Orchestrator. For `change_request`/`conflict_raised`: the raw event, handed to Orchestrator for its own judgment (impact assessment, adjudication) — Runtime's role ends at recording the event occurred. |
| **Dependencies** | Validator (`06`) for shape legality. Feeds State Machine, Gate Engine, Execution Context Store (per event type, see `../EVENT_MODEL.md`'s four flows) and always the Execution Logger (`08`). |
| **Failure Conditions** | An event doesn't match one of the four canonical types; a `human_gate_response` payload is a raw human reply rather than a structured `approval-decision`. |
| **Recovery Strategy** | Refuse routing outright — an unrecognized event type or malformed payload is never guessed at or coerced into one of the four shapes. Reported back to whichever caller submitted it as invalid, never silently dropped. |
| **Boundary — never** | Decide what a valid response *means* for the workflow (that is the Gate Engine's job for `human_gate_response`, Orchestrator's job for `change_request`/`conflict_raised`). Never invent a fifth event type. Never interpret a raw human reply into a structured outcome — that is `approval-agent`'s job, upstream of this module. |

## The Four Events and Their Flows

See [`../EVENT_MODEL.md`](../EVENT_MODEL.md) for the complete event table and all four detailed
flow diagrams.

## Related

- [`../../../reports/archive/runtime-contract-design.md`](../../../reports/archive/runtime-contract-design.md) Section 3.
- [`../../../reports/archive/runtime-persistence-model.md`](../../../reports/archive/runtime-persistence-model.md) Model 4 (Event
  Store) — recorded by the Execution Logger (`08`), not this module directly.
