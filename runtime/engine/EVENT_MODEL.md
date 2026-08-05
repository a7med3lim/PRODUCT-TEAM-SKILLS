# Event Model (Canonical)

**Exactly four event types. No new event names.**

## The Four Events

| Event | Fires when | Required Payload |
|---|---|---|
| `artifact_completed` | A skill returns a completed artifact pair | `artifact_type`, `skill`, `version`, `project_id`, `status` |
| `human_gate_response` | A human has responded to a pending gate | A complete `approval-decision` object (`APPROVAL_MODEL.md`'s four-value `outcome`, `approver`, `decided_at`, `conditions`/`reason` where applicable) |
| `change_request` | The human or a skill raises a scope-changing request | The change's description and which prior artifact(s) it may invalidate |
| `conflict_raised` | A skill disputes an upstream artifact | The objecting skill's name, the disputed artifact reference, and the objection |

## Canonical Source

`skills/orchestrator/INPUT_CONTRACT.md`'s `resume_signal` enum, with the `human_gate_response`
payload corrected per `reports/archive/runtime-foundation-alignment.md` Conflict 5's resolution — using
`APPROVAL_MODEL.md`'s vocabulary instead of `INPUT_CONTRACT.md`'s own stale `human_response`
sub-field.

## Invariants

- **Closed set.** An event not matching one of these four types is invalid and must not be routed
  to any module — Runtime does not guess intent from an unrecognized signal, mirroring
  `orchestrator/INPUT_CONTRACT.md`'s own precondition.
- **Already-structured payload.** The `human_gate_response` event's payload must already be a
  structured `approval-decision` — never a raw, uninterpreted human reply Runtime itself
  classifies (see `APPROVAL_MODEL.md`'s Payload Shape Requirement).

## Non-Goals

This model does not decide what a valid response *means* for the workflow (that is the Gate
Engine's job, per `GATE_MODEL.md`) — it only defines that an event of this shape, and no other
shape, may be accepted as a legitimate occurrence of that type.

## Event Flows (unabridged source: `reports/archive/runtime-architecture-blueprint.md` Section 5)

### `artifact_completed`
```
Skill returns artifact pair
   → Validator (schema, parity, tracking fields)
        fail → rejected, returned to producing skill as draft
        pass → continue
   → State Machine (is draft→in_review legal here?)
   → Execution Context Store (record new artifact, update artifacts_produced[])
   → Gate Engine (does this artifact carry approval_required or audit_required?)
        neither → dependent steps marked eligible; done
        either → gate/audit sequence begins
   → Event Router notifies Orchestrator: "these steps are now eligible" (a report, not a command)
```

### `human_gate_response`
```
Human responds at an open gate
   → Validator (is the payload a complete, structured approval-decision?)
        fail → rejected — a raw reply is never accepted as this event's payload
        pass → continue
   → Gate Engine (apply outcome per APPROVAL_MODEL.md's fixed branch logic)
   → State Machine (record the resulting legal transition)
   → Execution Context Store (update pending_approvals[], retry_counts if rejected)
   → Event Router notifies Orchestrator of the outcome and any newly-eligible steps
```

### `change_request`
```
Change request raised
   → Validator (shape check: does it name what it affects?)
   → Execution Context Store (logged; impact assessment is NOT Runtime's job)
   → Event Router hands the raw change request to Orchestrator, which performs the actual
     impact assessment and re-planning — Runtime's role ends at recording the event occurred
```

### `conflict_raised`
```
Skill disputes an upstream artifact
   → Validator (shape check: objecting skill, disputed artifact reference, objection present?)
   → Execution Context Store (added to open_conflicts[])
   → Event Router hands the conflict to Orchestrator for adjudication — Runtime never resolves
     what the conflict means, only that it happened and is tracked as open
```

**Cross-cutting rule visible in all four flows:** Runtime's role always ends at "record, validate,
report eligibility/outcome." Orchestrator's judgment always happens *after* Runtime's part of the
flow, never inside it.

## Owning Module

**Event Router** (`modules/04-event-router.md`), with every accepted event additionally recorded
by the **Execution Logger** (`modules/08-execution-logger.md`).

## Related

- [`../../reports/archive/runtime-contract-design.md`](../../reports/archive/runtime-contract-design.md) Section 3 (Event
  Contract).
- [`../../reports/archive/runtime-persistence-model.md`](../../reports/archive/runtime-persistence-model.md) Model 4 (Event
  Store).
- [`schemas/runtime-event.schema.json`](./schemas/runtime-event.schema.json).
