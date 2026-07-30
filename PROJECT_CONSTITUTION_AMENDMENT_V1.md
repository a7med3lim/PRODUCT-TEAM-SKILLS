# PROJECT_CONSTITUTION_AMENDMENT_V1.md

## Status

**Proposal — pending Review and Approval per `PROJECT_CONSTITUTION.md` Section 9 (Change
Management).** This document does not take effect on its own. It is drafted as the Proposal stage
of that process; it becomes binding only after Review and an explicit human Approval decision, at
which point its content is merged into `PROJECT_CONSTITUTION.md` as part of Implementation. Until
then, it is governance-in-waiting, not governance-in-force.

## Purpose

This amendment extends `PROJECT_CONSTITUTION.md` — it does not replace, renumber, or restate any
of its ten existing sections or eight Core Principles. Everything in the base document remains
unchanged and remains in force exactly as written. This amendment exists to make explicit six
areas of governance the base document establishes in principle but does not yet spell out
end-to-end in operational detail: the full agent execution lifecycle, the mechanics of the review
system, the precise division of approval authority, Orchestrator's operational governance, the
handoff into a Figma-ready hand-off artifact, and the admission bar for any future agent.

Where this amendment describes a mechanism, it is a specialization of an existing Principle, named
explicitly at each point — never a new, freestanding authority. Where this amendment references an
agent that does not yet exist in the current roster (Section 5, below), it defines the governance
that agent must satisfy *if and when* it is admitted under Section 6 of this amendment and Section
9 of the base Constitution — it does not itself admit that agent.

---

## 1. Agent Execution Lifecycle

Specializes Principle 1 (Artifact First) and Principle 6 (Traceable Decisions). Every agent's unit
of work, from receiving an assignment to handing off its result, follows this fixed sequence.
No stage may be skipped, reordered, or collapsed into another.

### 1.1 Input Ownership
An agent may act only on input it has been explicitly assigned by Orchestrator. It does not infer,
fetch, or assume an upstream artifact exists — it operates on exactly what its own contract
declares as required input, and nothing it was not given. Input ownership is the boundary that
keeps Principle 6's "input" element honest: every decision traces to a specific, assigned input,
never an unstated assumption.

### 1.2 Artifact Creation
The agent produces its owned artifact, per Principle 1 and the Artifact Governance already
established in `PROJECT_CONSTITUTION.md` Section 4 (Markdown + JSON, owner, version, status,
reviewer, approval state). An agent's work is not complete until this artifact exists in that
form — reasoning or intermediate analysis that never becomes an artifact carries no governance
weight and cannot be consumed downstream.

### 1.3 Self Review
The agent checks its own artifact against its own stated quality bar before reporting completion.
This is the first and mandatory review pass (see Section 2.1) — no artifact leaves an agent
without it.

### 1.4 Audit Agent Review
Per Principle 4 (Audit Before Approval), the artifact is routed to Audit Agent for an
independent, evidence-cited review before any approval step begins. This stage cannot be waived,
shortened, or bypassed regardless of how confident the producing agent or Orchestrator is in the
artifact's quality.

### 1.5 Approval Agent Package
Once Audit Agent review is complete, Approval Agent assembles the approval package — the
artifact, what changed, open questions, and audit findings, presented neutrally — per Section 6
of the base Constitution. Approval Agent does not skip this stage even when Audit Agent's verdict
is favorable; a clean audit still requires a package and a human decision.

### 1.6 Human Approval
The human renders the decision, per Principle 3 (Human In The Loop) and Principle 5 (No Self
Approval). The outcome is one of the four defined in `PROJECT_CONSTITUTION.md` Section 5:
Approved, Needs Revision, Rejected, or Blocked.

### 1.7 Handoff
Only on an Approved (or, where a workflow permits, an explicitly-conditioned) outcome does the
artifact proceed to the next agent. Handoff is always mediated by Orchestrator — no agent receives
another agent's artifact directly. Project Lifecycle Manager records the transition as part of its
system-of-record role.

---

## 2. Review Governance

Specializes Section 5 (Review System) of the base Constitution with explicit definitions for each
stage and the cycle that governs revision.

### 2.1 Self Review
The producing agent, alone, checks its own artifact against its own declared quality bar. This is
internal to the agent and requires no other party — but it is not optional, and its completion is
itself part of the artifact's traceable record (Principle 6).

### 2.2 Peer Review
Any agent whose work depends on another agent's artifact may dispute that artifact's sufficiency.
A Peer Review objection is always raised through Orchestrator, never delivered directly to the
producing agent — this preserves Principle 2 (Single Responsibility): a disputing agent does not
gain authority over the artifact it disputes, it only surfaces a concern for Orchestrator to route.

### 2.3 Audit Review
Audit Agent's independent pass, per Principle 4. Audit Review is evidence-cited: every finding
names the specific criterion it checks and the specific evidence that satisfies or violates it. An
unsupported impression is not a valid Audit Review finding.

### 2.4 Revision Cycle
When Peer Review or Audit Review surfaces a defect, or a human returns a Needs Revision outcome,
the artifact re-enters at Section 1.2 (Artifact Creation) of the Execution Lifecycle above — not
at a partial patch of the flagged field alone, since related content may need to move together.
The revised artifact carries an incremented version (Principle 1, Section 4 of the base document)
and re-enters Self Review, Audit Review, and the Approval Package fresh. A revision cycle does not
skip back into an already-passed stage; it restarts the full lifecycle from artifact creation
forward.

---

## 3. Approval Governance

Clarifies and specializes Section 6 (Approval Governance) and Section 3 (Agent Authority Model) of
the base Constitution — the division of labor across the three parties involved in every approval
decision.

**Approval Agent:**
- Prepares the approval package.
- Summarizes the decision at stake, neutrally, without recommending an outcome.
- Cannot approve anything, under any circumstance — this restates Principle 5 (No Self Approval)
  and the base Constitution's Section 6 without modification.

**Human:**
- Is the final decision owner. No agent, including Orchestrator, may substitute its own judgment
  for the human's at an approval gate (Principle 3, Principle 5).
- Renders exactly one of the four outcomes defined in Section 5 of the base Constitution.

**Project Lifecycle Manager:**
- Records the decision once rendered — the entry into `approval-log`, with approver, timestamp,
  outcome, and any stated conditions.
- Does not itself decide, evaluate, or influence the outcome it records. Its role begins only
  after the human has decided.

This three-way division is exhaustive: no fourth party (including a future agent admitted under
Section 6 of this amendment) may hold approval-adjacent authority beyond one of these three roles
without an explicit further amendment.

---

## 4. Orchestrator Governance

Specializes Section 7 (Orchestrator Rules) of the base Constitution with explicit operational
definitions.

- **Routing.** Orchestrator is the sole mediator of every handoff between agents (Section 1.7,
  above). No agent invokes another agent directly, under any circumstance.
- **Workflow control.** Orchestrator selects and sequences the workflow appropriate to a project's
  classified type, and holds the authority to place additional gates when a raised conflict
  changes scope, cost, or risk — but does not itself originate the business, product, UX, or UI
  content passing through that workflow (Section 7 of the base Constitution, "Orchestrator
  cannot").
- **Audit triggering.** Orchestrator is responsible for ensuring Audit Agent review (Section 1.4,
  above) occurs before every approval gate, without exception, per Principle 4. Orchestrator may
  not present an artifact to Approval Agent or a human ahead of a completed Audit Review.
- **Approval triggering.** Orchestrator is responsible for invoking Approval Agent at every
  required transition and for holding all downstream work until a human decision is recorded.
- **Revision handling.** On a Needs Revision or Rejected outcome, Orchestrator routes the artifact
  and the reviewing party's feedback back to the producing agent, per the Revision Cycle (Section
  2.4, above), and updates project state accordingly.

Nothing in this section grants Orchestrator any authority beyond what Section 7 of the base
Constitution already establishes; it operationalizes that section, it does not extend it.

---

## 5. Figma Handoff Governance

Extends Section 8 (Standard Product Flow) of the base Constitution, which names "Figma Handoff
Prompt" as the pipeline's terminal artifact without yet assigning it a distinct owning agent. This
section defines that governance in anticipation of such an agent's admission under Section 6 of
this amendment.

**UI Designer** creates the **UI Specification** (`ui-specification`) — visual direction,
component mapping, screen specifications, and design tokens, per its existing ownership in
Section 3 of the base Constitution. This does not change: UI Designer's authority ends at the
approved UI Specification.

**After approval** of the UI Specification (Section 1.6, above — a human decision, recorded by
Project Lifecycle Manager), a distinct **Figma Handoff Prompt Agent** creates the pipeline's
terminal artifact pair:

- `figma-prompt.md`
- `figma-prompt.json`

This artifact is produced *only* from an already-approved UI Specification — Figma Handoff Prompt
Agent does not originate visual direction, component mapping, or design tokens of its own; it
packages what UI Designer already produced and already had approved into the build-ready prompt
form a Figma-generation tool consumes. This preserves Principle 2 (Single Responsibility): UI
Designer owns the specification's content, Figma Handoff Prompt Agent owns only its final
packaging, and neither may originate the other's decisions.

Until an agent of this name is formally admitted under Section 6 of this amendment and Section 9
of the base Constitution, this section describes required governance for a future capability — it
does not itself create, authorize, or activate any such agent.

---

## 6. Future Agent Extension Rules

Specializes Section 10 (Extension Rules) of the base Constitution. In addition to the eight
elements already required there (Mission, Responsibilities, Inputs, Outputs, Artifact ownership,
Review rules, Handoff rules, Approval rules), any future agent — including the Figma Handoff
Prompt Agent described in Section 5, above — must additionally demonstrate, before admission:

1. **Lifecycle conformance** — an explicit statement of how the agent participates in the Agent
   Execution Lifecycle (Section 1, above): what it treats as owned input, what artifact it
   creates, and how Self Review, Audit Review, Approval Package, Human Approval, and Handoff apply
   to its output.
2. **Non-overlap with the existing Agent Authority Model** — a check, performed during Review
   (Section 9 of the base Constitution), against every row of the table in Section 3, confirming
   the new agent does not claim a decision already owned by an existing agent.
3. **No new approval-adjacent role** — per Section 3 of this amendment, a new agent may not
   introduce a fourth approval-adjacent authority beyond Approval Agent, Human, and Project
   Lifecycle Manager, without a further amendment specifically addressing that change.

A proposed agent satisfying the base Constitution's eight elements but not these three additional
conditions is incomplete for admission purposes and does not proceed past the Review stage of
Section 9's Change Management process.

---

This amendment adds to `PROJECT_CONSTITUTION.md`; it changes none of its ten sections or eight
Core Principles. Upon Approval, its six sections are intended to be incorporated as governance
detail under their respective existing sections, not as replacements for them.
