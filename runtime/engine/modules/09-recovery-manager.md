# Module 9 — Recovery Manager

| | |
|---|---|
| **Purpose** | Own concurrency protection (locking) and rejection/retry escalation — two concerns that were previously scattered across `runtime-components.md`'s "Recovery Strategy" column and `error-handling.md`'s nine conditions, without one module named as their owner. Named explicitly for the first time in this phase. |
| **Owns** | `reports/archive/runtime-persistence-model.md` Model 5 (Lock) and Model 6 (Retry and Recovery). |
| **Inputs** | A resource-lock request (a workflow step, artifact instance, or gate about to be written to); a Gate Engine-reported rejection (audit `fail` or human `rejected`) for a specific artifact-instance/gate pair. |
| **Outputs** | A Lock Record (`resource_id`, `resource_type`, `lock_owner`, `expiration`) granted or refused; a Retry Record (`retry_count`, `failed_operation_reference`, `escalation_threshold`, `recovery_state`) updated per rejection. |
| **Dependencies** | Execution Context Store (`02`) for the resource being locked; Gate Engine (`03`) for rejection events; Execution Logger (`08`) for the failed-operation reference. Feeds Gate Engine (escalation decisions) and Execution Context Store (`retry_counts`). |
| **Failure Conditions** | Two operations attempt to lock the same resource concurrently; a lock expires without explicit release (a crashed or abandoned operation); a rejection count crosses the escalation threshold (more than one rejection for the same stated reason, per `DECISION_RULES.md`'s existing rule). |
| **Recovery Strategy** | A concurrent lock attempt is refused for the second requester, which is told what currently holds the lock. On expiration without release, the lock is reclaimed and the interrupted operation is treated as failed — its partial effects are never assumed complete; whatever it was attempting must re-enter through the Validator from the start. On crossing the escalation threshold, route to a broader human conversation rather than a third automated re-assignment loop — recorded as `escalated`, not silently retried again. |
| **Boundary — never** | Grant a lock without an expiration — every lock has a bounded lifetime, so a crashed operation cannot permanently freeze a resource. Never resume an interrupted operation mid-way on the assumption prior partial work was still valid. Never decide *how many* retries are reasonable beyond the explicit, existing threshold ("more than once" — not a number this module invents). |

## Lock Type

`exclusive` only — Runtime's concurrency concern is always "do not let two operations advance the
same thing at once," which needs no read-lock/write-lock distinction.

## Related

- [`../../../reports/archive/runtime-persistence-model.md`](../../../reports/archive/runtime-persistence-model.md) Models 5 and 6,
  the complete unabridged source.
- [`../../../reports/archive/runtime-contract-design.md`](../../../reports/archive/runtime-contract-design.md) Section 5's
  boundary note (locking mechanism deliberately left open, unchanged here).
- [`../schemas/lock-record.schema.json`](../schemas/lock-record.schema.json),
  [`../schemas/retry-record.schema.json`](../schemas/retry-record.schema.json).
