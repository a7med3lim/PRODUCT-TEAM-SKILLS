# Runtime Phase 0.3 — Runtime Contracts Design

**Mode:** Read → Analyze → Design. No existing file was modified. No code, no Python, no API
shapes appear below — every contract is stated as executable *architecture*: fields, states,
preconditions, postconditions, and invariants a future implementation must satisfy, in whatever
language or platform eventually builds it.

**Read in full for this design:** `reports/archive/runtime-foundation-alignment.md`,
`runtime/runtime-components.md` (all 10 components), `runtime/execution-lifecycle.md`,
`runtime/error-handling.md` (all 8 conditions), `PROJECT_CONSTITUTION.md`, and every file in
`skills/orchestrator/`.

**A finding that shapes every contract below:** the citation drift already identified in
`reports/archive/runtime-foundation-alignment.md` (two Foundation Standards mislabeling Constitution principle
numbers) is **more widespread than previously documented**. This read found the same defect three
more times, all in the `runtime/` layer itself:
- `runtime/error-handling.md` line ~134 and ~148: cites *"Principle 2"* for the Human-in-the-Loop
  gate rule — the correct citation is **Principle 3 (Human In The Loop)**; Principle 2 is Single
  Responsibility.
- `runtime/error-handling.md` line ~41: cites *"Principle 4"* for "every responsibility belongs to
  exactly one skill" — the correct citation is **Principle 2 (Single Responsibility)**; Principle
  4 is Audit Before Approval.
- `runtime/error-handling.md` line ~252: cites *"Principle 7"* for the no-ungrounded-decision rule
  — the correct citation is **Principle 6 (Traceable Decisions)**; Principle 7 is Design System
  Reuse First.
- `runtime/execution-lifecycle.md` line ~97: cites *"Principle 2"* for Human-in-the-Loop approval
  — same correction as above, should be **Principle 3**.

Every principle citation in the six contracts below uses the Constitution's actual Section 2
numbering, verified directly against `PROJECT_CONSTITUTION.md`'s own text rather than copied from
any `runtime/` document's citation. **Recommendation, not proposed for action here:** these four
citations should be corrected before any Policy Engine (Contract 5) is built by mechanically
extracting "Principle N" predicates from `runtime/` documents — doing so today would encode the
wrong rule under the wrong number, twice over (both the giving and receiving principle numbers are
real principles, just the wrong ones).

---

## 1. State Machine Contract

**Purpose:** Govern the one legitimate progression an artifact's `status` field may follow, and
prevent any transition outside it.

**Governing source:** `reports/archive/runtime-foundation-alignment.md` Conflict 1 — the four-value model in
`skills/_foundation/ARTIFACT_STANDARD.md`, confirmed as the only value universally implemented
across every skill's `OUTPUT_CONTRACT.md`. `PROJECT_CONSTITUTION.md` Section 4's six-stage prose
(`Draft → Review → Audit → Approval → Approved → Consumed`) is descriptive narrative about *what
happens while* an artifact is `in_review`, not additional states this contract tracks.

**States (exactly four, no others):** `draft`, `in_review`, `approved`, `superseded`.

**Legal transitions:**

| From | To | Trigger |
|---|---|---|
| *(none)* | `draft` | First emission of an artifact instance (Contract 6, Validation, must pass first) |
| `draft` | `in_review` | Producing skill's Self Review completes (per `skills/_foundation/REVIEW_STANDARD.md`) with no blocking finding |
| `in_review` | `approved` | Either (a) no gate applies to this artifact and Audit Review (where `audit_required: true`) passes, or (b) a gate applies and Contract 2 (Gate) records a human `approved`/`approved_with_conditions` outcome |
| `in_review` | `draft` | Audit verdict `fail`, or human outcome `rejected` — returned to producing skill for revision |
| `approved` | `superseded` | A new version of the same artifact family reaches `approved` |
| `in_review` | `in_review` (no-op, held) | Human outcome `deferred` — gate remains open, no state change |

**Invariants:**
- No state may be skipped in either direction (an artifact never reaches `approved` without having
  been `in_review`; it never regresses from `approved` to anything but `superseded`, and only when
  a successor exists).
- Exactly one `approved` (non-`superseded`) instance of a given artifact family may exist per
  `project_id` at any time.
- A materially revised `approved` artifact is always a **new version instance** entering at
  `draft` — never an in-place edit of the `approved` record.
- On disagreement between this contract's tracked state and any other component's belief about an
  artifact's status, this contract's record is authoritative (per `runtime-components.md`'s
  Execution Context recovery rule: "any component finding a disagreement... defers to
  `project-status` and re-derives its own state").

**Non-goals:** This contract does not decide *whether* content is good enough to advance — that
judgment belongs to Self Review, Audit Review, and the human, per their own contracts. It only
enforces that whatever they decided is reflected as a legal transition, never an illegal one.

---

## 2. Gate Contract

**Purpose:** Govern exactly which artifacts require independent audit and/or human approval before
proceeding, and make it impossible for a workflow step depending on a gated artifact to be assigned
while that gate is open.

**Governing source:** `reports/archive/runtime-foundation-alignment.md` Conflict 3 —
`skills/orchestrator/DECISION_RULES.md`'s five named mandatory gates, corroborated by
`WORKFLOW.md` and `runtime/execution-lifecycle.md` Step 6 (which independently confirms the same
five, though it mis-cites the governing principle as noted above).

**The five mandatory gates (full-pipeline workflows):** after `business-analysis`, after `prd`,
after `ux-research-package`, after `ux-decision-record`, after `ui-specification`. Partial-scope
workflows carry a subset per `architecture/workflow-map.md`'s table (`feature-request`/`ux-only` =
4, `ui-only` = 1, `figma-handoff` = 0) — this contract reads that table per-workflow rather than
hard-coding one gate count.

**Gate stages (per artifact reaching a gate), in fixed order:** Skill Execution → Self Review →
Audit Agent Review → Approval Agent Package → Human Approval Gate → Project Lifecycle Manager
Record → Next Skill Handoff. No stage may be skipped or reordered.

**Governance-derived gate types — this contract must distinguish three, not conflate them:**
1. **Human-approval gate** (`approval_required: true`, e.g. the five mandatory gates) — requires
   Contract 3's `human_gate_response` event with a recorded `approval-decision` before the
   artifact may transition to `approved`.
2. **Audited, non-gated artifact** (`audit_required: true`, `approval_required: false`, e.g.
   `project-delivery-package`) — requires a `pass`/`conditional_pass` audit verdict before final
   delivery, but never blocks on a human decision; this is a distinct case, not a lesser version of
   type 1.
3. **Non-gated, non-audited artifact** (both flags `false`, e.g. `workflow-plan`,
   `task-assignment`) — no gate contract applies at all.

**Preconditions to open a gate:** the artifact is `in_review`; an Audit Review verdict of `pass` or
`conditional_pass` is on record (a `fail` verdict returns the artifact to its producer per the
State Machine Contract — the gate is never opened for the human on a failed audit).

**Postcondition of a cleared gate:** an `approval-decision` exists, referencing the exact artifact
+ version, with one of the four Contract 3 outcome values recorded — and only then may State
Machine Contract's `in_review → approved` transition fire.

**Invariant — the one rule this contract may never relax under any condition:** no workflow step
depending on a gated artifact becomes eligible while that artifact's gate is open, regardless of
elapsed time, perceived urgency, or project type. This directly operationalizes
`PROJECT_CONSTITUTION.md` **Principle 3 (Human In The Loop)** — not Principle 2, correcting the
citation drift noted above.

**Retry/escalation tie-in:** a rejection at the same gate for the same reason, occurring more than
once, escalates per `DECISION_RULES.md`'s existing rule rather than looping a third automated
re-assignment — this contract must expose a per-artifact-per-gate rejection count for that rule to
act on (see Contract 4).

---

## 3. Event Contract

**Purpose:** Define the closed set of events that may re-enter or advance a project run, and the
required shape of each event's payload.

**Governing source:** `reports/archive/runtime-foundation-alignment.md` Conflict 5 —
`skills/orchestrator/INPUT_CONTRACT.md`'s `resume_signal` enum for event *type*, with the
`human_gate_response` payload corrected per Conflict 2's resolution rather than
`INPUT_CONTRACT.md`'s own stale `human_response` sub-field.

**Event types (exactly four, no others):**

| Event | Fires when | Required payload |
|---|---|---|
| `artifact_completed` | A skill returns a completed artifact pair to the runtime | The artifact's `artifact_type`, `skill`, `version`, `project_id`, `status` — validated by Contract 6 before this event is considered legitimately fired |
| `human_gate_response` | A human has responded to a pending gate | A complete `approval-decision` object: `outcome` (one of `approved` / `approved_with_conditions` / `rejected` / `deferred` — **never** the stale three-value `approve`/`reject`/`request_changes` set identified as a defect in the alignment review), `approver`, `decided_at`, and `conditions`/`reason` where applicable |
| `change_request` | The human or a skill raises a scope-changing request | The change's description and which prior artifact(s) it may invalidate |
| `conflict_raised` | A skill disputes an upstream artifact | The objecting skill's name, the disputed artifact reference, and the objection |

**Invariant:** an event not matching one of these four types is invalid and must not be routed to
any component — this contract does not guess intent from an unrecognized signal, mirroring
`orchestrator/INPUT_CONTRACT.md`'s own precondition ("`resume_signal` values other than the four
enumerated above are invalid; the orchestrator does not guess intent").

**Invariant:** the `human_gate_response` event's payload must already be a *structured*
`approval-decision` — never a raw, uninterpreted human reply the runtime itself classifies. Per
`WORKFLOW.md` Step 6.5, interpretation of a raw human reply is `approval-agent`'s responsibility,
not the runtime's or the Orchestrator's; this contract only accepts an already-structured decision
as the event payload.

**Non-goals:** This contract does not decide what a valid response *means* for the workflow (that
is Contract 2, Gate) — it only defines that an event of this shape, and no other shape, may be
accepted as a legitimate occurrence of that type.

---

## 4. Execution Context Contract

**Purpose:** The single, queryable record of where a project run currently stands — replacing
self-reported narration with a record every other contract can consult and trust.

**Governing source:** `runtime/runtime-components.md` component 8 (Execution Context) and
component 10 (History Manager), read together — Execution Context is the live-state view, History
Manager is its durable, versioned trail.

**Required fields (conceptual, not a schema for implementation):**
- `project_id` and `phase` (current pipeline phase).
- `artifacts_produced[]` — every artifact emitted, each with its Contract 1 state.
- `pending_assignments[]` — task-assignments issued but not yet returned.
- `pending_approvals[]` — artifacts awaiting a Contract 2 gate decision.
- `blockers[]` — anything preventing progress, each with a reason and the blocked step.
- `open_conflicts[]` — unresolved `conflict_raised` events.
- `retry_counts` — per-artifact, per-gate rejection counts, feeding Contract 2's escalation rule.

**Preconditions for any write to this contract:** the writing event has already passed Contract 3
(is a valid event type with a valid payload) and, where it claims an artifact transition, that
transition has already passed Contract 1 (is a legal state change).

**Invariant — authority direction:** this contract is always authoritative over any other
component's independent belief about project state. Per `runtime-components.md`'s own specified
recovery rule, "any component finding a disagreement between its own view and `project-status` is
specified to defer to `project-status` and re-derive its own state rather than overwrite it." This
Execution Context contract is the implementation target of that rule.

**Invariant — concurrency:** two concurrent attempts to write a transition for the same step or
artifact may not both succeed — this is `runtime-components.md`'s named Execution Context failure
condition ("Two components attempt to advance the same step concurrently"), and this contract's
locking behavior (not designed here — see Contract 5's boundary note) is what must prevent it.

**Relationship to History Manager:** every accepted write here also produces a durable record
consumed by the History Manager (component 10) for the project's audit trail. On divergence
between this contract's live state and the History Manager's trail, this contract's state is
authoritative and the trail is reconciled to match — never the reverse, per
`runtime-components.md`'s explicit statement of that rule.

---

## 5. Runtime Authority Contract

**Purpose:** The boundary contract — what Runtime may enforce, and the hard limits on what it may
never decide, expressed as a binding specification rather than descriptive prose.

**Runtime MAY:**
- Validate artifact structure, schema conformance, and status-transition legality (Contracts 1, 6).
- Block a workflow step's eligibility when a gate is open or a precondition is unmet (Contract 2).
- Accept or reject an event based on its shape (Contract 3).
- Maintain and serve the authoritative project-state record (Contract 4).
- Execute the mechanical form of the Constitution Check (compare a workflow's gate list against
  the five named gates and produce `pass`/`fail`) — this is `orchestrator/OUTPUT_CONTRACT.md`'s
  already-specified-but-not-yet-executed `constitution-check` artifact.

**Runtime MUST NEVER:**
- Originate, author, or edit any artifact's domain content. Runtime validates and blocks; it never
  writes a field a skill should have written. This operationalizes **Principle 1 (Artifact
  First)** applied to Runtime itself — if Runtime ever wrote content, "no undocumented decision may
  influence a downstream agent" would be violated by Runtime's own hand.
- Decide which workflow template applies, or what a `task-assignment`'s content should be — these
  remain Orchestrator's judgment calls (per Constitution Section 7's Orchestrator Rules, once that
  section's role-specific detail is relocated per the prior Constitution Hardening review; the
  underlying principle, **Principle 2, Single Responsibility**, stays in the Constitution
  regardless of where the implementation detail lives).
- Infer, default, or time out to an approval outcome. This binds Runtime more strictly than it
  binds `approval-agent` — Runtime is the layer best positioned to "helpfully" auto-resolve a
  stalled gate, and this contract forbids it absolutely, per **Principle 3 (Human In The Loop)**
  and **Principle 5 (No Self Approval)** together: no outcome exists until a human decision is
  actually on record, and Runtime holding the gate open is not itself a decision.
- Adjudicate a conflict's substance (accept/reject/escalate) — that remains Orchestrator's
  authority per Constitution Section 7. Runtime may detect and report a conflict (e.g. a missing
  artifact, per `error-handling.md` condition 4) but never resolve what it means.
- Judge domain quality — whether a `prd` is strategically sound, a `ux-decision-record`'s IA is
  well-formed, or a `ui-specification` is visually coherent. This is explicitly out of scope per
  every relevant skill's own `REVIEW_CRITERIA.md` and the human reviewer's judgment, never
  Runtime's.
- Invent a new principle, gate, or artifact requirement. Runtime enforces exactly what the
  Constitution (Sections 2, 4, 8) and the artifact registry's governance metadata already state —
  nothing more. **Principle 6 (Traceable Decisions)** — every enforcement action Runtime takes must
  be traceable to a specific, citable rule, never an invented one.

**Boundary note deliberately left open by this design:** *how* Locking (Contract 4's concurrency
invariant) and Retry counting (Contract 2's escalation tie-in) are actually implemented is
explicitly out of scope here — this phase specifies that these guarantees must hold, not the
mechanism that holds them. That is implementation, correctly deferred past this design phase.

---

## 6. Validation Contract

**Purpose:** The single gate every artifact and every task-assignment must clear before anything
else in the system may treat it as real.

**Governing sources:** `runtime/runtime-components.md` component 5 (Artifact Manager),
`skills/_foundation/ARTIFACT_STANDARD.md`, and `runtime/error-handling.md` conditions 2
(Invalid Manifest), 3 (Broken Workflow), and 4 (Missing Artifact).

**Validation targets and required checks:**

| Target | Checks required before acceptance |
|---|---|
| A produced artifact pair | `.json` validates against the producing skill's `OUTPUT_SCHEMA.json`; `.md` and `.json` are content-identical; all six tracking fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status`) are present and correctly valued; the claimed `status` transition is legal per Contract 1 |
| A drafted `task-assignment` | Its `inputs[]` exactly matches what the assigned skill's `INPUT_CONTRACT.md` declares as required/optional — no missing required input, no extraneous context, per `orchestrator/OUTPUT_CONTRACT.md`'s own stated quality bar for this artifact |
| A workflow definition | `execution_order` references only skills present in `skills_involved`; step numbering is sequential with no cycle; every `produces` entry names an artifact listed in `generated_artifacts` — per `error-handling.md` condition 3's definition of "broken" |
| A package/skill manifest | Parses as valid JSON; contains every field the loader depends on; every referenced path (`manifest`, `definition`) resolves to a real file — per `error-handling.md` condition 2 |

**Failure handling (postures, not mechanisms):**
- A schema-invalid artifact is never passed downstream — it is returned to its producing skill as
  `draft` with the specific validation error, never silently accepted with a noted caveat.
- A malformed workflow or manifest halts before any assignment is issued against it — no synthetic
  or guessed structure is ever substituted, per `error-handling.md`'s explicit "no automatic
  recovery is specified" posture for both conditions.
- A `task-assignment` failing input-match verification is returned to the Orchestrator for
  correction, not dispatched with a note that it might be incomplete.

**Invariant:** validation is binary and immediate — there is no "provisionally valid" state.
Something either clears every applicable check in the table above and proceeds, or it does not
proceed at all. This is what makes Contracts 1 (State Machine) and 2 (Gate) trustworthy: neither
can be correct if this contract ever lets an unverified artifact or assignment through.

---

## Cross-Contract Dependency Summary

```
Validation Contract (6)
   ↓ (only validated artifacts/assignments proceed)
State Machine Contract (1)
   ↓ (only legal transitions are recorded)
Execution Context Contract (4)
   ↓ (authoritative state feeds gate eligibility checks)
Gate Contract (2)
   ↑ (gate decisions arrive as)
Event Contract (3)

Runtime Authority Contract (5) bounds all five of the above simultaneously —
it is not a sixth step in the sequence, it is the limit every other contract
operates within.
```

No file besides this one was created or modified. This design does not propose implementation
language, storage technology, or API shape for any contract above — per instruction, it stops at
executable architecture specification.
