# Module 7 — Artifact Lifecycle Manager

| | |
|---|---|
| **Purpose** | Apply the State Machine's general transition rules specifically to artifact instances, and maintain the one record type that tracks "what artifact, what version, what status, right now." Named explicitly for the first time in this phase — see `../README.md`'s reconciliation table for why this is not a new rule, only a newly-dedicated page for an already-implied application of Contract 1. |
| **Owns** | `reports/archive/runtime-persistence-model.md` Model 2 (Artifact Runtime Record). |
| **Inputs** | A Validator-passed artifact pair; the artifact's registry entry (`owner_skill`, `consumers`, governance flags); a State Machine-confirmed transition (which itself reflects the most recent `audit-report`/`approval-decision`, per `../GATE_MODEL.md`'s postcondition). |
| **Outputs** | An Artifact Runtime Record: `artifact_record_id`, `artifact_type`, `skill`, `version`, `lifecycle_status` (the four-value enum), `audit_status`, `approval_status`, `content_reference` (a location, never the content). |
| **Dependencies** | Validator (`06`) for the incoming pair; State Machine (`01`) for transition legality. Feeds Execution Context Store (`artifacts_produced[]`) and Execution Logger. **Not** a direct dependency on Gate Engine (`03`) — Gate Engine's decisions reach this module only via a State Machine-confirmed transition, never a direct edge, so the two modules do not form a cycle: Gate Engine reads this module's `lifecycle_status` (a one-directional read via Execution Context Store), and this module receives gate outcomes only after State Machine has already validated them as legal transitions. |
| **Failure Conditions** | A registry-declared `owner_skill` mismatch (the artifact claims a producer the registry doesn't list — a Policy Engine failure, Principle 2); an artifact name not among the 31 canonical registry entries; two `approved` non-`superseded` instances of the same family in one project. |
| **Recovery Strategy** | An ownership mismatch is refused at the Policy Engine before this module ever records it. An unrecognized artifact name is refused by the Validator upstream. A duplicate-`approved` attempt is refused by the State Machine — the existing `approved` instance is untouched, and the new instance must either supersede it explicitly or be rejected. |
| **Boundary — never** | Store artifact *content* — this module holds a `content_reference` (a location the Workspace/Output Layer materializes to) and nothing else. Never decide domain quality. Never edit a prior version's record — a revision is always a new record. |

## Field Reference

See [`../PERSISTENCE.md`](../PERSISTENCE.md)'s Model 2 mapping and
[`../schemas/artifact-runtime-record.schema.json`](../schemas/artifact-runtime-record.schema.json)
for the complete field list.

## Related

- [`../ARTIFACT_LIFECYCLE.md`](../ARTIFACT_LIFECYCLE.md) — the four-state lifecycle this module
  applies.
- [`01-state-machine.md`](./01-state-machine.md) — the general contract this module specializes.
- [`../../../reports/archive/runtime-persistence-model.md`](../../../reports/archive/runtime-persistence-model.md) Model 2, the
  complete unabridged source.
