# Module 3 — Gate Engine

| | |
|---|---|
| **Purpose** | Govern exactly which artifacts require independent audit and/or human approval before proceeding, and make it impossible for a workflow step depending on a gated artifact to be assigned while that gate is open. Absorbs the prior `runtime-components.md` "Approval Manager" component. |
| **Owns** | `reports/archive/runtime-contract-design.md` Contract 2 (Gate Contract); `reports/archive/runtime-persistence-model.md` Model 3 (Gate Record). |
| **Inputs** | An artifact reaching `in_review` (from the Artifact Lifecycle Manager); a `human_gate_response` event (from the Event Router); the active workflow's per-workflow gate table (`architecture/workflow-map.md`, read-only). |
| **Outputs** | A Gate Record (`gate_id`, `gate_type`, `current_state`) per `../GATE_MODEL.md`; on clearance, the `in_review → approved` transition request handed to the State Machine (`01`). |
| **Dependencies** | Artifact Lifecycle Manager (`07`) for artifact status; Policy Engine (`05`) for gate-type-relevant predicates (e.g. Principle 5, self-approval check); Event Router (`04`) for `human_gate_response`. Feeds State Machine and Execution Context Store. |
| **Failure Conditions** | A human decision is required but never arrives (stalls indefinitely — this is expected, not an error); the workflow has no defined gate at the current step but an approval was nonetheless requested; conflicting approvals recorded for the same artifact version; a rejection at the same gate for the same reason occurs more than once. |
| **Recovery Strategy** | On a stall, hold the project at `blocked_on_gate` (Runtime State) indefinitely — never time out and auto-proceed. On a gate mismatch, defer to `architecture/workflow-map.md`'s table as authoritative and refuse the erroneous request. On conflicting approvals, keep the artifact at `in_review` and surface both decisions to the human. On a repeated same-reason rejection, hand off to the Recovery Manager (`09`) for escalation rather than a third automated re-assignment loop. |
| **Boundary — never** | Infer, default, or time out to an approval outcome, under any condition. Never judge domain quality (a `prd`'s strategic soundness) — only whether the *event* around the artifact is legal. Never open a gate for a human on a failed audit verdict. |

## The Five Gates and Three Gate Types

See [`../GATE_MODEL.md`](../GATE_MODEL.md) for the complete gate list, gate-type distinction, and
fixed-order gate stages.

## Related

- [`../../../reports/archive/runtime-contract-design.md`](../../../reports/archive/runtime-contract-design.md) Section 2.
- [`../../../reports/archive/runtime-persistence-model.md`](../../../reports/archive/runtime-persistence-model.md) Model 3.
- [`../APPROVAL_MODEL.md`](../APPROVAL_MODEL.md) — the four-value outcome vocabulary this module
  branches on.
