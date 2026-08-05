# Runtime Persistence Model

**Mode:** Design only. No existing file was modified. No storage technology, no code, no schema
language (SQL/NoSQL/etc.) is named anywhere below — every model is stated as a set of fields and
relationships a future implementation must satisfy, not as a data-store design.

**Read for this design:** `reports/archive/runtime-architecture-blueprint.md`, `reports/archive/runtime-contract-design.md`,
`reports/archive/runtime-foundation-alignment.md`, `runtime/runtime-components.md`, `runtime/execution-lifecycle.md`,
`runtime/error-handling.md`, `artifacts/registry/artifact-registry.md`/`.json`, and the existing
`project-status`/`workflow-plan` shapes as defined in `skills/orchestrator/OUTPUT_CONTRACT.md`.

**A relationship this whole model depends on, stated once up front:** `project-status` and
`workflow-plan` are real artifacts `orchestrator` produces (per its own `OUTPUT_CONTRACT.md`) — this
document does **not** replace them. The models below are Runtime's own, independent, mechanically-
maintained shadow record of the same underlying facts. Where the two ever disagree,
`reports/archive/runtime-contract-design.md`'s Execution Context Contract already establishes the rule this
document inherits: **Runtime's own record is authoritative, and `project-status` is reconciled to
match it — never the reverse.** `project-status` remains the human-facing projection; the models
below are what Runtime actually checks against before treating any claim in that projection as true.

---

## 1. Project Execution Context Model

The runtime-owned ground truth for one project run — what `project-status` reports to a human,
Runtime verifies against this.

| Field | Purpose |
|---|---|
| **Project identity** (`project_id`) | The same identifier `orchestrator` mints and every artifact's tracking fields already carry — Runtime does not invent a second identifier space. |
| **Workflow identity** (`workflow_id`, `workflow_plan_version`) | Which `workflows/<id>/workflow.json` is active, and which version of the `workflow-plan` artifact currently governs this run (a `workflow-plan` may be re-emitted after a change request or conflict resolution, per `WORKFLOW.md` Step 8.4 — this field tracks *which* emission is current). |
| **Current execution state** | A runtime-mechanical status distinct from `project-status.phase`'s domain-facing labels (`intake`/`discovery`/`product_definition`/`ux`/`ui`/`handoff`/`complete`): one of `running`, `blocked_on_gate`, `blocked_on_conflict`, `blocked_on_missing_input`, `complete`. This is what the Gate Engine and Policy Engine actually branch on; `phase` remains the human-readable label derived from it. |
| **Active step(s)** | The `workflow_step_id`(s) currently in progress — a set, not a single value, since parallel-eligible steps (e.g. `design-intelligence-analyzer` and `technology-advisor`) may both be active at once. |
| **Execution history reference** | A pointer into the append-only Event Store (Model 4) and the artifact/gate transition trail — never an embedded copy of that history. This model holds *current* state only; everything that led here is retrieved by reference. |
| **Timestamps** | `created_at` (project run start), `updated_at` (last accepted state change) — every write to this model updates `updated_at`; nothing else in this model carries its own separate timestamp field, since the history reference is where per-event timing lives. |
| **Recovery information** | A record of any in-flight operation that had not yet been confirmed complete when the last session ended — e.g. a `task-assignment` issued but no `artifact_completed`/failure event yet received for it. This is what lets a resumed session (per `orchestrator/INPUT_CONTRACT.md`'s `project_id` resume path) know what to re-verify rather than either blindly re-trusting or blindly re-issuing the same assignment. |

**Relationship to `workflow-plan`:** this model tracks *position within* the plan (`workflow_id`,
active steps, execution state); it does not duplicate the plan's own content (`steps[]`,
`required_inputs[]`, `produces[]`, `condition`, `parallel_group`, `gate_after` — all of which
remain owned by the `workflow-plan` artifact itself, read but never copied by Runtime).

---

## 2. Artifact Runtime Record Model

**Explicit non-goal, stated first because it's the constraint that shapes every other field here:
this model never stores artifact content.** No field below holds a business fact, a decision
rationale, or any text a human would read as the artifact's substance — only metadata about the
artifact's identity and runtime-tracked status.

| Field | Purpose |
|---|---|
| **Artifact identity** (`artifact_record_id`) | A runtime-internal identifier for this tracked instance, distinct from (but always resolvable to) the artifact's own `artifact_type` + `version` + `project_id` combination. |
| **Artifact type** (`artifact_type`) | The canonical family name, matching one of the 22 entries in `artifacts/registry/artifact-registry.md`. |
| **Producer skill** (`skill`) | Which skill actually produced this instance — checked against the registry's declared `owner_skill` for this artifact type (a mismatch is a Policy Engine failure, per `reports/archive/runtime-architecture-blueprint.md` Section 6's Principle 2 predicate). |
| **Version** | The artifact's own version field, copied for lookup purposes only — never a second, independently-incrementing counter. |
| **Lifecycle status** | One of the four values from `reports/archive/runtime-contract-design.md`'s State Machine Contract: `draft` / `in_review` / `approved` / `superseded`. |
| **Audit status** | One of `not_required` (registry's `audit_required: false`), `pending`, `pass`, `conditional_pass`, `fail` — populated from the most recent `audit-report` targeting this artifact + version. |
| **Approval status** | One of `not_required` (registry's `approval_required: false`), `pending`, `approved`, `approved_with_conditions`, `rejected`, `deferred` — populated from the most recent `approval-decision` targeting this artifact + version, using the corrected four-outcome vocabulary from `reports/archive/runtime-foundation-alignment.md` Conflict 2. |
| **Ownership metadata** | The registry's declared `owner_skill` and `consumers` for this artifact type — carried here so the Policy Engine can check a proposed action's actor against declared ownership without a second registry lookup on every check. |
| **Registry reference** | A pointer to this artifact type's entry in `artifacts/registry/artifact-registry.json`, for the governance fields (`approval_required`, `audit_required`, `blocking`, `review_stage`, `approval_stage`) the Gate Engine and Policy Engine consult. |
| **Content reference** | A pointer to where the actual `.md`/`.json` pair lives in the Project Workspace (materialized by the Output Writer, per `runtime-components.md`) — a location, never the content itself. |

---

## 3. Gate Record Model

One record per artifact-instance-that-carries-a-gate-or-audit-obligation, per
`reports/archive/runtime-contract-design.md`'s Gate Contract three-type distinction.

| Field | Purpose |
|---|---|
| **Gate identity** (`gate_id`) | Runtime-internal identifier for this specific gate instance (one project's one artifact-version's gate — a new artifact version gets a new gate record, never a reused one). |
| **Related artifact** | Reference to the Artifact Runtime Record (Model 2) this gate governs. |
| **Gate type** | Exactly one of three, never blended: **`human_approval`** (registry `approval_required: true` — the five mandatory gates plus any workflow-conditional gate); **`audit_required`** (registry `audit_required: true`, `approval_required: false` — e.g. `project-delivery-package`); **`informational`** (neither flag set — no gate mechanics apply; this record type exists so the model is complete, but such artifacts never block anything). |
| **Required conditions** | The specific preconditions this gate's type demands before it can clear — for `human_approval`: an Audit Review verdict of `pass`/`conditional_pass` on record, *then* a recorded `approval-decision`; for `audit_required`: an Audit Review verdict alone; for `informational`: none. |
| **Current state** | One of `not_yet_reached`, `open_pending_audit`, `open_pending_approval`, `cleared`, `rejected_returned`, `deferred_held` — the Gate Engine's own tracked position, distinct from the artifact's `lifecycle_status` (Model 2), since a gate can be `open_pending_approval` while the artifact itself is `in_review`. |
| **Decision history reference** | A pointer into the Event Store (Model 4) for every `audit-report` and `approval-decision` event concerning this gate — never embedded here, per the append-only invariant (Section 8). |

---

## 4. Event Store Model

The single, append-only record of everything that has happened, per
`reports/archive/runtime-contract-design.md`'s Event Contract.

| Field | Purpose |
|---|---|
| **Event identity** (`event_id`) | Unique, immutable identifier — never reused, never reassigned to a corrected event (a correction is a new event, per Section 8's append-only invariant). |
| **Event type** | Exactly one of the four canonical types: `artifact_completed`, `human_gate_response`, `change_request`, `conflict_raised` — no other value is valid, per the Event Contract's closed-set invariant. |
| **Source** | Which actor or component emitted this event — a specific skill (for `artifact_completed`), `approval-agent` acting on a recorded human decision (for `human_gate_response`), the human or a skill (for `change_request`), or the objecting skill (for `conflict_raised`). |
| **Payload schema** | A reference to which of the four required shapes applies, per `reports/archive/runtime-contract-design.md`'s Event Contract table (e.g. `artifact_completed`'s payload names `artifact_type`/`skill`/`version`/`project_id`/`status`; `human_gate_response`'s payload is a complete `approval-decision` object with the four-value `outcome`). This field governs *shape*, not content — the actual payload values are the event's own data, not duplicated elsewhere. |
| **Timestamp** | When the event was accepted by the Validator — the authoritative time for ordering, distinct from any timestamp a skill's own artifact content might separately claim. |
| **Correlation with project execution** | A reference back to the Project Execution Context (Model 1) this event belongs to, and, where applicable, the specific Gate Record (Model 3) or Artifact Runtime Record (Model 2) it affects — this is what lets the execution history reference in Model 1 actually resolve to a coherent sequence rather than an unordered pile of events. |

---

## 5. Lock Model

Concurrency protection, per `reports/archive/runtime-contract-design.md`'s Execution Context Contract concurrency
invariant and `runtime-components.md`'s named failure condition ("two components attempt to
advance the same step concurrently").

| Field | Purpose |
|---|---|
| **Resource identity** (`resource_id`) | What is being protected — a specific workflow step, a specific artifact instance, or a specific gate. |
| **Resource type** | One of `step`, `artifact`, `gate` — the lock's scope must be named explicitly; a lock never implicitly covers more than the one resource identified. |
| **Lock owner** | Which operation currently holds the lock — recorded so a second concurrent attempt can be told *what* is blocking it, not just *that* something is. |
| **Lock type** | `exclusive` only — Runtime's concurrency concern (per Model 1's execution-state and Model 3's gate-state transitions) is always "do not let two operations advance the same thing at once," which requires no read-lock/write-lock distinction; every lock in this model is exclusive by definition. |
| **Expiration** | A bounded lifetime for every lock — no lock persists indefinitely. This exists specifically so a crashed or abandoned operation cannot permanently freeze a resource. |
| **Recovery behavior** | On expiration without an explicit release, the lock is reclaimed and the interrupted operation is treated as failed — its partial effects are never assumed complete. Whatever it was attempting must re-enter through the Validator (Model 2/6) from the start, never resume mid-way on the assumption prior partial work was still valid. |

---

## 6. Retry and Recovery Model

Per `reports/archive/runtime-contract-design.md`'s Gate Contract escalation tie-in and `DECISION_RULES.md`'s
existing rule ("a human rejects an artifact at a gate more than once for the same reason →
escalate... rather than a third automated re-assignment loop").

| Field | Purpose |
|---|---|
| **Retry counter** (`retry_count`) | Per artifact-instance, per gate — how many times this specific artifact version has been returned to its producer for revision at this specific gate, for the same underlying reason. |
| **Failed operation reference** | What actually failed — an Audit Review verdict of `fail`, or a human `rejected` outcome — linked to the specific Event Store entry that recorded it. |
| **Related artifact/gate** | References to Model 2 and Model 3 — a retry counter always belongs to exactly one artifact-instance/gate pair, never a project-wide count. |
| **Escalation threshold** | The specific number derived from `DECISION_RULES.md`'s existing wording ("rejects... **more than once** for the same reason") — a second rejection for the same stated reason crosses the threshold; it is not an open-ended tolerance. |
| **Recovery state** | One of `retrying` (below threshold, producer re-assigned), `escalated` (threshold crossed, routed to a broader human conversation per the existing rule, not a fourth automated loop), `abandoned` (the human or Orchestrator has explicitly ended this line of revision, e.g. via a `change_request` that supersedes the artifact entirely). |

---

## 7. Storage Boundary Rules

Restating `reports/archive/runtime-architecture-blueprint.md` Section 4's storage line, now mapped to the six
models above:

**Runtime owns (Models 1–6, all of them):**
- **Execution state** — Model 1 (Project Execution Context).
- **Events** — Model 4 (Event Store).
- **Locks** — Model 5 (Lock Model).
- **Transitions** — the lifecycle/gate transitions tracked across Models 2 and 3, always recorded as Model 4 events.
- **Validation results** — the pass/fail outcome of every Validator check (Contract 6), recorded as part of the `artifact_completed`/gate-related events in Model 4; not a separate seventh model, since a validation result is itself always an event.

**Runtime does NOT own:**
- **Artifact content** — remains in the Project Workspace, materialized by the Output Writer; Model 2 holds only a `content_reference`, never the content.
- **Domain decisions** — a `prd`'s strategic soundness, a `ux-decision-record`'s IA quality, and every other domain judgment remain entirely outside every model above; none of the six models has a field for "is this good."
- **Workflow definitions** — `workflows/*/workflow.json` remains the declarative source Runtime *reads* (per Model 1's `workflow_id` reference); no model above stores a copy of a workflow's `execution_order` or step definitions.
- **Skill knowledge** — no model above references a skill's `THINKING_FRAMEWORK.md`, `CAPABILITIES.md`, or any other reasoning-layer content; Runtime's models know *that* a skill produced something and *what type* it was, never *how* the skill decided what to produce.

---

## 8. Persistence Invariants

| Invariant | Rule | Which model(s) it binds |
|---|---|---|
| **State cannot be overwritten without a valid transition** | Every write to Model 1's execution state or Model 2's lifecycle/audit/approval status must correspond to a legal transition per `reports/archive/runtime-contract-design.md`'s State Machine and Gate Contracts; an out-of-sequence write is refused, not silently accepted. | Models 1, 2, 3 |
| **History is append-only** | Model 4 (Event Store) entries are never edited or deleted after acceptance. A correction to a prior event is itself a new event, referencing the one it corrects — mirroring the pattern already established for `approval-log` entries in `project-lifecycle-manager`'s own contract (a correction is appended with a `supersedes` pointer, never an in-place edit). | Model 4, and by extension every model that references it |
| **Artifacts are immutable by version** | A given `(artifact_type, project_id, version)` triple's recorded status (Model 2) never changes its history once superseded — a materially revised artifact is a new version, a new Artifact Runtime Record, and a new Gate Record where applicable; the prior version's record is retained, marked `superseded`, never deleted or overwritten. | Model 2, Model 3 |
| **Human decisions are immutable records** | Once a `human_gate_response` event (Model 4) is accepted, its `approval-decision` payload is never altered. A human changing their mind produces a *new* event and, where relevant, a new gate cycle — never a mutation of the original decision record. | Model 4, Model 3 |
| **Runtime state can be rebuilt from history** | Models 1, 2, 3, 5, and 6 are all, in principle, fully re-derivable by replaying Model 4's event sequence from the start — none of them may ever hold a fact that isn't traceable to some prior accepted event. This is what makes "runtime state disagrees with recorded history" (the failure condition named in `runtime-components.md`'s Execution Context and History Manager) a *detectable and correctable* condition rather than an unresolvable one: when in doubt, the event history is replayed and current-state models are regenerated from it, never patched by hand. | All models |

No file besides this one was created or modified. No database, storage technology, or
implementation language was chosen anywhere above — every model is a field-and-relationship
specification only, ready for a future implementation phase to select a concrete storage
mechanism against.
