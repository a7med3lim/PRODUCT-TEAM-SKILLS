# Module 8 — Execution Logger

| | |
|---|---|
| **Purpose** | The single, append-only record of everything that has happened during a project run — the executable successor to `runtime-components.md`'s old "History Manager" component. Named explicitly for the first time in this phase: the Architecture Blueprint's Section 3 absorption table never explicitly re-homed History Manager into one of its six modules — this was a real gap, not a design choice, and this module closes it. |
| **Owns** | `reports/archive/runtime-persistence-model.md` Model 4 (Event Store). |
| **Inputs** | Every accepted event from the Event Router (`04`); every status transition from the Artifact Lifecycle Manager (`07`) and Gate Engine (`03`). |
| **Outputs** | An Event Store entry per accepted event: `event_id`, `event_type` (one of the four canonical types), `source`, `payload_schema` reference, `timestamp`, and a correlation reference back to the Project Execution Context. Superseded-artifact snapshots (materialized by the Workspace/Output Layer into the workspace's version-history location, per this module's direction). |
| **Dependencies** | Event Router (`04`), Artifact Lifecycle Manager (`07`), Gate Engine (`03`) as event sources. Read by Recovery Manager (`09`) for replay/reconstruction, and by the Runtime API (`10`) for history queries. |
| **Failure Conditions** | A new artifact version is written before its predecessor is archived (losing the prior version); the audit log and actual artifact history diverge (a status change happened without a corresponding log entry); an event is attempted to be edited or deleted after acceptance. |
| **Recovery Strategy** | Enforce archive-before-overwrite as a hard precondition for any version-bump. On divergence between the log and actual artifact state (as tracked by the Artifact Lifecycle Manager), treat the artifact state as authoritative and reconcile the log to match — never the reverse. An edit/delete attempt on an accepted event is always refused; a correction is always a new event referencing the one it corrects. |
| **Boundary — never** | Accept a non-append write — this module's entire value is that its record is never retroactively rewritten. Never originate an event itself — it only records events the Event Router has already validated and routed. |

## Rebuild Invariant

Every other Runtime-owned record (Runtime State, Artifact Runtime Records, Gate Records, Locks,
Retry Records) is, in principle, fully re-derivable by replaying this module's event sequence from
the start — none of them may ever hold a fact that isn't traceable to some prior accepted event
here. This is what makes "runtime state disagrees with recorded history" a detectable and
correctable condition, never an unresolvable one.

## Related

- [`../../../reports/archive/runtime-persistence-model.md`](../../../reports/archive/runtime-persistence-model.md) Model 4 and
  Section 8 (Persistence Invariants), the complete unabridged source.
- [`../../runtime-components.md`](../../runtime-components.md) component 10 (History Manager) —
  the prior, informally-specified predecessor this module formalizes.
- [`../schemas/runtime-event.schema.json`](../schemas/runtime-event.schema.json).
