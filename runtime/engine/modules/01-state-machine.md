# Module 1 — State Machine

| | |
|---|---|
| **Purpose** | Govern the one legitimate progression any Runtime-tracked status field may follow — the general form the Artifact Lifecycle Manager (`07`) and Gate Engine (`03`) both apply to their own specific record types. |
| **Owns** | `reports/archive/runtime-contract-design.md` Contract 1 (State Machine Contract). |
| **Inputs** | A proposed status transition (from a Validator-passed artifact, or a Gate Engine-derived gate-state change), the current recorded status. |
| **Outputs** | A legal/illegal verdict; on legal, the new status is handed to the Execution Context Store (`02`) to record. |
| **Dependencies** | Validator (`06`) — only validated proposals reach this module. Feeds every module that records a status: Artifact Lifecycle Manager, Gate Engine, Execution Context Store. |
| **Failure Conditions** | A proposed transition skips a required prior state (e.g. `approved` claimed without ever having been `in_review`); a proposed transition would create a second non-`superseded` `approved` instance of the same artifact family in the same project. |
| **Recovery Strategy** | Refuse the transition outright — hold the record at its last legal status. Never auto-correct by guessing the "intended" legal transition; the caller (Artifact Lifecycle Manager or Gate Engine) must re-propose with a legal transition or escalate. |
| **Boundary — never** | Decide *whether* content is good enough to advance (that is Self Review's, Audit Review's, and the human's judgment) — this module only enforces that whatever they decided is reflected as a legal transition. Never invents a fifth artifact status or a state outside `ARTIFACT_LIFECYCLE.md`'s four values. |

## Canonical Rules Enforced

See [`../ARTIFACT_LIFECYCLE.md`](../ARTIFACT_LIFECYCLE.md) for the complete four-state model and
transition table this module implements without variation.

## Related

- [`../../../reports/archive/runtime-contract-design.md`](../../../reports/archive/runtime-contract-design.md) Section 1.
- [`07-artifact-lifecycle-manager.md`](./07-artifact-lifecycle-manager.md) — the module that
  applies this contract specifically to artifact instances.
