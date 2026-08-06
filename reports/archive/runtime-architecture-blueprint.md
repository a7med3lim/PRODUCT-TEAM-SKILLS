# Runtime Architecture Blueprint

**Mode:** Design only. No code, no pseudocode, no API shapes, no storage technology named below.
No existing file was modified. This blueprint assembles the six contracts already defined in
`reports/archive/runtime-contract-design.md` into one coherent internal architecture — it does not add new rules,
it arranges the existing ones into modules, boundaries, and flows.

**Read for this design:** `reports/archive/runtime-contract-design.md`, `reports/archive/runtime-foundation-alignment.md`,
`runtime/runtime-components.md`, `runtime/execution-lifecycle.md`, `runtime/error-handling.md`.

---

## 1. Runtime Core Architecture

Runtime sits as a **mediation layer** between the Orchestrator's decisions and everything those
decisions touch — it is not a participant in the pipeline the way a skill is, and it is not the
decision-maker the way the Orchestrator is. Every action that would change project state (a
skill's artifact being accepted, a workflow step becoming eligible, a gate clearing, an event being
recorded) passes through Runtime's checks before it is treated as having actually happened. Runtime
itself proposes nothing.

```
                     ┌─────────────────────────────────────┐
                     │              Orchestrator             │
                     │   (decides: workflow, assignment      │
                     │    content, conflict resolution)       │
                     └───────────────┬─────────────────────┘
                                     │  proposes an action
                                     ▼
                     ┌─────────────────────────────────────┐
                     │                RUNTIME                 │
                     │   (validates, records, blocks, or       │
                     │    permits — never originates)          │
                     └───────────────┬─────────────────────┘
                                     │  permitted actions only
                                     ▼
                     ┌─────────────────────────────────────┐
                     │                 Skills                  │
                     │   (produce domain content: artifacts)    │
                     └─────────────────────────────────────┘
```

This shape is deliberate: it means Runtime can be reasoned about, tested, and trusted independently
of any one skill's or any one project's domain content, because it never looks at *what* an
artifact says — only whether the *event* around that artifact (produced, transitioned, gated,
approved) is legal per the six contracts.

---

## 2. Component Boundaries

Runtime's boundary with each neighboring layer is drawn once, here, and every module below
respects it without exception.

| Neighbor | What crosses the boundary into Runtime | What Runtime must never do across it |
|---|---|---|
| **Constitution** | Principle-derived predicates (read-only, never written by Runtime) | Runtime never amends a principle or invents a new one — Contract 5 (Runtime Authority) binds this |
| **Orchestrator** | Proposed actions: workflow selection, `task-assignment` drafts, conflict-resolution decisions | Runtime never selects a workflow, drafts assignment content, or adjudicates a conflict's substance — it only validates the proposal |
| **Workflow registry** (`workflows/*/workflow.json`) | The declarative shape of the active workflow (steps, gates, conditions) | Runtime never edits a workflow definition — it reads it as fixed policy data |
| **Skills** | Artifact pairs returned as completed work | Runtime never invokes a skill, never inspects a skill's reasoning, only validates what crosses back out |
| **Artifacts** | The `.md`+`.json` content a skill produces | Runtime never authors or edits artifact content — only accepts, rejects, or records its status |
| **Human** | Recorded `approval-decision` events only | Runtime never infers, defaults, or substitutes for an actual human decision |

Each boundary is one-directional in authority even where data flows both ways: Runtime reads
Constitution/Workflow policy and Orchestrator proposals, but never writes back into either.
Runtime writes only to its own state record (Section 4) and to the artifact-status/event
history — never to a skill's, the Orchestrator's, or the Constitution's own content.

---

## 3. Internal Modules

Six modules, one per contract in `reports/archive/runtime-contract-design.md`, plus the pre-existing
`runtime-components.md` components each module absorbs or wraps:

| Module | Owns (contract) | Absorbs / wraps (existing `runtime-components.md` concept) |
|---|---|---|
| **Validator** | Contract 6 (Validation) | Artifact Manager's schema/parity checking half |
| **State Machine** | Contract 1 (State Machine) | Artifact Manager's status-transition-tracking half |
| **Gate Engine** | Contract 2 (Gate) | Approval Manager |
| **Event Router** | Contract 3 (Event) | The `resume_signal` dispatch logic implicit in `orchestrator/WORKFLOW.md`, made explicit and independent |
| **Execution Context Store** | Contract 4 (Execution Context) | Execution Context + History Manager |
| **Policy Engine** | Contract 5 (Runtime Authority) | No prior named component — this is the module that did not exist anywhere in `runtime-components.md` and is the central gap this whole design series exists to close |

Two further modules exist at the boundary, carried over unchanged in responsibility from
`runtime-components.md` since neither needed rework by this design series:

| Module | Responsibility | Source |
|---|---|---|
| **Adapter Layer** | Tool-specific read/write translation (Runtime Adapter, Package Loader, Skill Loader, Workflow Loader) | `runtime-components.md` components 1–4 |
| **Workspace/Output Layer** | Materializing validated artifacts to their target location (Workspace Generator, Output Writer) | `runtime-components.md` components 6, 9 |

**Module interaction rule:** every module may call the Validator and consult the Policy Engine; no
module may bypass either on the theory that "this case is obviously fine." This is the internal
expression of Contract 6's invariant that validation is binary and immediate, with no
provisionally-valid path through any module.

---

## 4. Storage Responsibility

Runtime draws a hard line between two kinds of storage, and owns only one of them:

- **Artifact content storage** (the actual `.md`+`.json` pairs, placed in the Project Workspace
  per `docs/releases/project-workspace-model.md`'s folder mapping) — **not owned by Runtime.** This
  is materialized by the Workspace/Output Layer, but the *content* inside those files remains
  entirely the producing skill's authorship. Runtime's Validator inspects this content only to
  check structural conformance (schema, parity, tracking fields) — it never stores a second copy
  of the content for its own purposes.
- **Execution/state storage** (current workflow position, artifact status per Contract 1, pending
  gates per Contract 2, the event/history trail per Contract 4) — **owned entirely by Runtime.**
  This is the one storage responsibility Runtime holds exclusively, because it is the one thing
  no other layer is positioned to keep authoritative — a skill only knows its own output, the
  Orchestrator only knows what it decided to propose, and neither is independently verifiable
  without Runtime's own record.

**Rule:** if a future implementation ever finds itself storing artifact *content* inside a Runtime
state store, that is a boundary violation — Runtime's storage exists to answer "what state is this
project in," never "what did this artifact say."

---

## 5. Event Flow

Walking each of Contract 3's four event types through the modules above:

### `artifact_completed`
```
Skill returns artifact pair
   → Validator (Contract 6: schema, parity, tracking fields)
        → fail: rejected, returned to producing skill as draft — flow ends here
        → pass: continue
   → State Machine (Contract 1: is draft→in_review a legal transition here? record it)
   → Execution Context Store (record the new artifact, update artifacts_produced[])
   → Gate Engine (does this artifact's registry entry carry approval_required or audit_required?)
        → neither: Execution Context marks the dependent workflow steps eligible; done
        → either: gate/audit sequence begins (see Gate Contract's 7-stage sequence)
   → Event Router notifies Orchestrator: "these steps are now eligible" (a report, not a command)
```

### `human_gate_response`
```
Human responds at an open gate
   → Validator (Contract 6: is the payload a complete, structured approval-decision?)
        → fail: rejected — Runtime does not accept a raw, uninterpreted reply as this event's
          payload (per Contract 3's invariant); this event type requires approval-agent to have
          already structured the response before Runtime ever sees it
        → pass: continue
   → Gate Engine (Contract 2: apply the outcome — approved/approved_with_conditions/rejected/
     deferred — per the fixed branch logic)
   → State Machine (record the resulting legal transition: in_review→approved, in_review→draft,
     or no-op for deferred)
   → Execution Context Store (update pending_approvals[], retry_counts if rejected)
   → Event Router notifies Orchestrator of the outcome and any newly-eligible steps
```

### `change_request`
```
Change request raised
   → Validator (shape check only — does it name what it affects?)
   → Execution Context Store (logged; impact assessment is NOT Runtime's job)
   → Event Router hands the raw change request to the Orchestrator, which performs the actual
     impact assessment and re-planning per WORKFLOW.md step 8 — Runtime's role ends at recording
     that the event occurred
```

### `conflict_raised`
```
Skill disputes an upstream artifact
   → Validator (shape check: objecting skill, disputed artifact reference, objection present?)
   → Execution Context Store (added to open_conflicts[])
   → Event Router hands the conflict to the Orchestrator for adjudication (accept/reject/escalate)
     per WORKFLOW.md step 7 — Runtime never resolves what the conflict means, only that it
     happened and is now tracked as open until the Orchestrator's resolution is itself recorded
     as a further event
```

**Cross-cutting rule visible in all four flows:** Runtime's role always ends at "record, validate,
report eligibility/outcome." The Orchestrator's judgment (which step to assign next, how to
resolve a conflict, how to re-plan after a change request) always happens *after* Runtime's part of
the flow, never inside it.

---

## 6. Policy Evaluation Flow

The Policy Engine is invoked at every point another module needs to check "is this action allowed
by a rule outside my own contract's local logic" — it is the runtime home for Constitution-derived,
cross-cutting predicates that no single contract owns alone.

```
An action is proposed (e.g. "route this artifact to approval-agent" /
"mark this workflow step complete")
   ↓
Policy Engine loads the relevant predicate set:
   - Registry governance fields for the artifact in question (approval_required,
     audit_required, blocking, review_stage, approval_stage)
   - The Constitution-derived cross-cutting rules this action touches, cited by their real,
     verified principle number (per runtime-contract-design.md's corrected citations —
     Principle 2 Single Responsibility, Principle 3 Human In The Loop, Principle 4 Audit Before
     Approval, Principle 5 No Self Approval, Principle 6 Traceable Decisions)
   ↓
Policy Engine evaluates the specific predicates relevant to this action, for example:
   - "Has an Audit Review verdict been recorded for this artifact?" (Principle 4) — required
     before this artifact may be routed to a human approval gate
   - "Is the artifact's producing skill also the one being asked to approve it?" (Principle 5) —
     if so, the action is refused outright, no exception
   - "Does this artifact's owner_skill match the skill proposing this action?" (Principle 2) —
     refuses an action a skill has no standing to propose
   ↓
Result: PASS (action proceeds to the module that requested the check)
     or FAIL (action refused, with the specific predicate and principle cited — never a bare
     "no," always traceable to Principle 6's own standard: an ungrounded refusal is as much a
     violation as an ungrounded decision)
```

**Invariant:** the Policy Engine never originates a predicate. Every check it performs must trace
to either a registry governance field or a specific, correctly-numbered Constitution principle —
if a future predicate cannot be traced this way, it does not belong in the Policy Engine; it
belongs in a Change Management proposal to amend the Constitution first (per Section 9).

---

## 7. Skill Adapter Boundary

Skills interact with Runtime through exactly one surface: **the artifact pair they return, and the
`task-assignment` they receive.** Nothing else about a skill's internal reasoning, prompting, or
process crosses this boundary.

```
Orchestrator drafts task-assignment
   ↓
Runtime's Validator (Contract 6) checks: does inputs[] match the target skill's
INPUT_CONTRACT.md exactly (no missing required input, no extraneous context)?
   ↓ pass
Adapter Layer delivers the assignment to the skill (tool-specific mechanics,
per runtime-components.md components 1–4)
   ↓
[skill does its own domain work — entirely opaque to Runtime]
   ↓
Skill returns an artifact pair
   ↓
Runtime's Validator (Contract 6) checks the returned pair, per Section 5's artifact_completed flow
```

**What this boundary explicitly forbids:** Runtime never calls a skill directly (only the Adapter
Layer, on the Orchestrator's instruction, does that); Runtime never inspects a skill's
`THINKING_FRAMEWORK.md` or reasoning process at invocation time — only its declared contract
(`INPUT_CONTRACT.md`/`OUTPUT_CONTRACT.md`/`OUTPUT_SCHEMA.json`) at the boundary; and no skill may
ever address another skill directly through or around Runtime — `skills/_foundation/
HANDOFF_STANDARD.md`'s "no skill invokes another skill directly" rule is enforced at this exact
boundary by the Validator refusing any artifact-pair handoff that didn't originate from a
Runtime-validated `task-assignment` in the first place.

---

## 8. Orchestrator Integration Boundary

This is the boundary the entire runtime design series has been building toward: the precise
handoff between **Orchestrator's coordination authority** and **Runtime's enforcement authority**,
with no overlap.

```
Orchestrator's authority (proposes):
  - Which workflow template applies to this project
  - What a task-assignment's content should be
  - How to adjudicate a raised conflict (accept / reject / escalate)
  - When to trigger project-lifecycle-manager

Runtime's authority (validates and enforces, never proposes):
  - Whether the proposed workflow's gate list satisfies the Constitution's five named gates
    (the executable form of the constitution-check artifact, per
    orchestrator/OUTPUT_CONTRACT.md's already-specified-but-unexecuted shape)
  - Whether a drafted task-assignment matches its target skill's declared input contract
  - Whether an artifact's claimed status transition is legal
  - Whether a workflow step is currently eligible given recorded state
  - Whether a gate is actually clear before the next step may proceed
```

**The handoff, stated as a single rule:** *the Orchestrator may decide anything within its bounded
discretion, but nothing it decides takes effect until Runtime confirms the decision is legal.*
Orchestrator proposes a next action; Runtime either permits it (and Execution Context Store
records the new state) or refuses it (and Orchestrator must revise its proposal — Runtime never
revises on the Orchestrator's behalf). This is what closes the gap identified across this entire
design series: today, `orchestrator/WORKFLOW.md`'s Step 6.4 ("hold all downstream assignment...")
and Step 9.1 ("complete only when all required steps are approved") are self-graded by the same
actor whose job is to advance the workflow. This boundary makes both of those checks Runtime's
job instead — the Orchestrator can still *want* to proceed, but Runtime is what actually decides
whether that want becomes a real state change.

---

## Constraint Verification

| Constraint | How this blueprint satisfies it |
|---|---|
| Runtime never owns domain logic | No module above reads or reasons about artifact *content* — every module operates on structure, status, and registry metadata only |
| Runtime never generates artifacts | The Validator only accepts/rejects what a skill already produced; no module in Section 3 has an authoring responsibility |
| Runtime only enforces contracts | Every module in Section 3 maps to exactly one of the six contracts in `reports/archive/runtime-contract-design.md`; none introduces a seventh, freestanding rule |
| Preserve artifact-first architecture | Section 7's Skill Adapter Boundary makes the artifact pair the *only* surface between Runtime and a skill — nothing about a skill's process is ever consulted |
| Preserve human approval model | Section 5's `human_gate_response` flow and Section 6's Policy Engine both refuse, absolutely, any path that would infer or default an approval outcome — the Gate Contract's human-decision requirement is untouched by every module that touches it |

No file besides this one was created or modified. No implementation language, storage technology,
or API shape was specified anywhere above, per instruction.
