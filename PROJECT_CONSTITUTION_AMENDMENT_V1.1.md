# PROJECT_CONSTITUTION_AMENDMENT_V1.1.md

## Status

**Proposal — pending Review and Approval per `PROJECT_CONSTITUTION.md` Section 9 (Change
Management).** `PROJECT_CONSTITUTION_AMENDMENT_V1.md` ("V1") is treated here as the approved
governance baseline this document builds on. V1.1 does not re-open, restate, or duplicate any of
V1's six sections — it adds five further sections, and amends one specific point within V1 (its
Section 5), by explicit reference rather than by editing V1's file. Neither `PROJECT_CONSTITUTION.md`
nor `PROJECT_CONSTITUTION_AMENDMENT_V1.md` is modified by this document. Until this proposal is
reviewed and approved, it is governance-in-waiting, not governance-in-force — identically to how
V1 described its own pre-approval status.

## Purpose

This amendment adds five further pieces of governance approved for inclusion in this framework:
mandatory human approval gates named explicitly per domain artifact, a fine-grained artifact
lifecycle state machine, a rename of the future hand-off agent introduced in V1 (for tool
neutrality), a formal definition of the human roles the base Constitution and V1 already refer to
without enumerating, and a mandatory artifact for every approval gate's outcome. Everything in
`PROJECT_CONSTITUTION.md` and `PROJECT_CONSTITUTION_AMENDMENT_V1.md` remains unchanged and in
force exactly as written.

---

## 1. Mandatory Human Approval Gates

Specializes Principle 3 (Human In The Loop) and Principle 4 (Audit Before Approval), and
supersedes the gate count implied by `PROJECT_CONSTITUTION.md` Section 8's Standard Product Flow
diagram (which already shows an Audit/Approval pair after every domain agent — this section makes
the artifact-level requirement explicit and exhaustive, closing a gap previously identified
between that diagram and the framework's actual gate count).

Human approval is **mandatory** after every one of the following major domain artifacts:

1. **Business Analysis / BRD** (Business Analyst's output).
2. **Product Management / PRD** (Product Manager's output).
3. **UX Research Package** (UX Researcher's output).
4. **UX Architecture Decision Record** (UX Architect's output).
5. **UI Specification** (UI Designer's output).
6. **Design Handoff** (Design Handoff Agent's output — see Section 3, below — **when required**;
   conditional on the workflow calling for a packaged hand-off rather than terminating at an
   approved UI Specification).

**No downstream agent may consume the artifact before its approval is recorded.** This restates
Principle 3 and Principle 5 in artifact-specific terms: an agent that begins work using an input
artifact still in `approval_pending` (Section 2, below) or any pre-approval state has violated
this section, regardless of whether the eventual human decision turns out to be Approved.

This section does not add new agents or new artifacts — it enumerates, exhaustively, which of the
existing domain artifacts each carry a mandatory gate, closing any ambiguity about whether a gate
applies to a given artifact family.

---

## 2. Artifact Lifecycle State Machine

Specializes and refines `PROJECT_CONSTITUTION.md` Section 4's six-stage Artifact Lifecycle
(`Draft → Review → Audit → Approval → Approved → Consumed`) into the following official states,
used for orchestration, audit-trail, and process tracking:

```
created
  ↓
draft
  ↓
self_reviewed
  ↓
audit_pending
  ↓
audit_passed  /  audit_failed
  ↓                  ↓
approval_pending   revision_required
  ↓                  ↑ (loops back to draft)
approved  /  rejected
  ↓
consumed
```

### 2.1 State Definitions
- **`created`** — the artifact's tracking record has been instantiated by its owning agent; content
  is not yet populated.
- **`draft`** — the agent has produced initial content, per Section 1.2 (Artifact Creation) of V1.
- **`self_reviewed`** — the agent has completed Self Review (V1 Section 2.1) against its own
  quality bar.
- **`audit_pending`** — the artifact has been routed to Audit Agent and awaits its independent
  review (V1 Section 1.4).
- **`audit_passed`** — Audit Agent's verdict permits the artifact to proceed toward a human
  decision (covers both an unconditional pass and a conditional pass, per Audit Agent's own
  contract).
- **`audit_failed`** — Audit Agent's verdict names at least one unmet criterion; the artifact
  cannot proceed to `approval_pending`.
- **`approval_pending`** — Approval Agent has assembled the approval package (V1 Section 1.5) and
  awaits a human decision.
- **`approved`** — the human has rendered an Approved (or explicitly-conditioned) decision, per
  Section 5 of the base Constitution.
- **`revision_required`** — either Audit Agent returned `audit_failed`, or the human returned a
  Needs Revision decision at `approval_pending`. In both cases the artifact must be reworked.
- **`rejected`** — the human has declined the artifact's direction at `approval_pending`, per
  Section 5 of the base Constitution. This is distinct from `revision_required`: a rejection
  means the producing agent must re-approach the underlying work, not patch the existing draft.
- **`consumed`** — a downstream agent has actually begun using the approved artifact as input.
  This is distinct from `approved`: `approved` means the artifact is cleared for consumption;
  `consumed` confirms it was in fact consumed, which is what Section 1's "no downstream agent may
  consume before approval" rule (above) checks against.

### 2.2 Transition Rules
- Every state above transitions **forward only**, along the path shown, with exactly two defined
  exceptions:
  1. `audit_failed` transitions to `revision_required`, which then loops back to `draft` — not
     forward to `approval_pending`.
  2. A human decision of Needs Revision at `approval_pending` transitions to `revision_required`,
     which likewise loops back to `draft`.
- **`rejected` does not automatically loop back.** Per V1 Section 2.4 (Revision Cycle), a
  rejection means the producing agent must re-approach the work; restarting requires a fresh
  `task-assignment` from Orchestrator, not an automatic re-entry at `draft`.
- **No state may be skipped.** An artifact cannot move from `draft` to `approval_pending` without
  passing through `self_reviewed`, `audit_pending`, and `audit_passed` in order.
- **A revision re-enters at `draft`, carrying an incremented version** (per Principle 1 and V1
  Section 2.4) — it does not resume at `self_reviewed` or any later state, since content that
  changed to address one finding may affect fields a prior review already passed.
- **`consumed` is terminal for that artifact version.** A materially revised artifact is a new
  version, which re-enters this state machine at `created`, per the base Constitution's rule that
  an artifact "never regresses from `Approved` back to `Draft`" — the same non-regression rule
  applies to every state in this finer-grained machine.

### 2.3 Relationship to the Base Constitution's `status` Field
`PROJECT_CONSTITUTION.md` Section 4 and every existing agent's artifact schema use a four-value
`status` field (`draft` / `in_review` / `approved` / `superseded`). This section's ten states are
a **process-tracking refinement** used by Orchestrator and Project Lifecycle Manager for
finer-grained routing and audit-trail purposes — they do not replace or require a schema change to
the four-value field already persisted on every artifact. The mapping is:

| This section's states | Base Constitution `status` value |
|---|---|
| `created`, `draft`, `self_reviewed` | `draft` |
| `audit_pending`, `audit_failed`, `revision_required`, `approval_pending` | `in_review` |
| `approved`, `consumed` | `approved` |
| (a newer version exists) | `superseded` |

Bringing every existing artifact schema's `status` enum into direct alignment with this
finer-grained machine — should that ever be desired — is a schema change under Section 9 of the
base Constitution, and is explicitly out of scope for this amendment.

---

## 3. Rename: Future Hand-Off Agent Governance

**Amends V1 Section 5 by explicit reference.** V1 Section 5 named a future, not-yet-admitted agent
"Figma Handoff Prompt Agent," producing `figma-prompt.md` / `figma-prompt.json`. That name and
those artifact names are superseded, effective upon this amendment's approval, as follows. V1's
file text is not edited; this section is the authoritative correction going forward.

**Reason for the rename.** The framework is model-agnostic and tool-agnostic by design (see the
base Constitution's Mission and its "Model Agnostic" framing throughout). Naming the future
hand-off agent after one specific external tool (Figma) contradicts that design commitment. The
agent is renamed:

> **"Figma Handoff Prompt Agent"** → **"Design Handoff Agent"**

**Artifacts produced** (superseding `figma-prompt.md`/`.json`):
- `design-handoff.md`
- `design-handoff.json`

**Required content.** The artifact carries a `target_tool` field, which may name Figma or any
other supported downstream design tool:

```
target_tool:
  - figma
  - other supported tools
```

This field makes the artifact's tool-specific packaging explicit and swappable, rather than
assuming Figma as the only destination.

**Authority, unchanged from V1.** Design Handoff Agent does not create design decisions. It
packages an already-approved UI Specification into the tool-targeted hand-off form — exactly the
boundary V1 Section 5 established for the (now-renamed) agent: UI Designer owns the specification's
content; Design Handoff Agent owns only its final, tool-targeted packaging. Every other governance
statement in V1 Section 5 (produced only from an already-approved `ui-specification`; does not
originate visual direction, component mapping, or tokens; not yet admitted as an agent; subject to
V1 Section 6 and base Constitution Section 9 before admission) applies identically under the new
name.

---

## 4. Human Roles Definition

`PROJECT_CONSTITUTION.md` refers to "Human" (Sections 3, 5, 6, 7) and to "Product Owner" (Principle
8) without formally defining either as a distinct role. This section supplies that definition,
without altering any existing principle's meaning.

- **Business Owner** — owns business objectives. Accountable for the substance of decisions at the
  Business Analysis / BRD gate (Section 1, above): accepting the problem framing, business goals,
  and risk posture Business Analyst has surfaced.
- **Product Owner** — owns product decisions. This is the role Principle 8 already refers to when
  it states "product decisions belong to Product Owner" — accountable for the PRD gate, and for
  accepting or rejecting Technology Advisor's recommendations per Principle 8.
- **Reviewer** — reviews quality and completeness. A human role distinct from Audit Agent: where
  Audit Agent runs an automated, criterion-cited pass (V1 Section 2.3), a Reviewer is a human
  subject-matter participant who may be consulted before or alongside a gate, without themselves
  holding approval authority.
- **Approver** — owns final approval decisions. This is the role every prior reference to "Human"
  in the base Constitution and in V1 denotes when it says a human "renders the decision" or "owns
  final approval" — the Approver is who Approval Agent's package is ultimately addressed to, and
  whose recorded decision Project Lifecycle Manager logs.

These four roles may be held by the same person or by different people on a given project; this
section defines the roles and their accountabilities, not a staffing requirement. Where this
amendment or the base Constitution says "Human" or "the human" without further qualification, it
refers to whichever of these four roles is accountable for the gate or decision in question — most
often the Approver, per Section 1's gate list above.

---

## 5. Approval Decision Artifact

Specializes V1 Section 3 (Approval Governance), which already establishes that Project Lifecycle
Manager "records the decision once rendered." This section makes that record a mandatory,
schema-bound artifact rather than an implicit log entry.

**Every approval gate listed in Section 1, above, must create:**
- `approval-decision.md`
- `approval-decision.json`

**Required fields:**

| Field | Description |
|---|---|
| `artifact_id` | Identifies exactly which artifact and version this decision concerns. |
| `decision` | One of the four outcomes defined in `PROJECT_CONSTITUTION.md` Section 5: Approved, Needs Revision, Rejected, Blocked. |
| `approver` | The human (Approver role, Section 4 above) who rendered the decision. |
| `timestamp` | When the decision was rendered. |
| `comments` | The Approver's own stated reasoning, verbatim where practical. |
| `conditions` | Any conditions attached to an Approved decision — required whenever `decision` implies a conditional approval, empty otherwise. |
| `next_action` | What happens as a result: proceed to the next agent, return for revision, or hold. |

This artifact is produced by Approval Agent (per its existing authority to "collect the human's
feedback and structure it into a decision record," V1 Section 3) and is the artifact Project
Lifecycle Manager consumes to populate `approval-log`, per the base Constitution's existing
system-of-record role for that agent (Section 3 of the base Constitution). No approval gate is
considered closed until this artifact exists for it — an unrecorded verbal or implicit approval
does not satisfy Section 1's mandatory-gate requirement, above.

---

This amendment adds to `PROJECT_CONSTITUTION.md` and `PROJECT_CONSTITUTION_AMENDMENT_V1.md`; it
changes no principle, section, or prior amendment content except where Section 3, above, explicitly
supersedes V1 Section 5's agent name and artifact names by reference. All other principles remain
unchanged.
