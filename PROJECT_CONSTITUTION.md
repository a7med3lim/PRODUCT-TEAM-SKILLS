# PROJECT_CONSTITUTION.md

**Version:** 1.1.0
**Ratified:** 2026-07-29
**Effective Date:** 2026-07-30

This document is the governing charter of the AI Product Team Skills Framework. Every agent,
workflow, artifact, and extension in this system — present and future — operates under the
authority of this document. It is not implementation detail; it is the contract that makes a
model-agnostic AI product team trustworthy, auditable, and safe to build on.

## 1. Mission

**Purpose of the AI Product Team.** This framework exists to turn a raw idea into validated,
build-ready product artifacts through a governed sequence of specialized professional roles —
rather than through a single undifferentiated AI conversation improvising across every
discipline at once. It gives an AI model a complete product organization: intake, business
analysis, product strategy, UX research and architecture, UI design, technology advisory, design
intelligence, lifecycle management, quality audit, and approval facilitation.

**Why specialized agents exist.** A single agent asked to be a business analyst, a UX researcher,
and a UI designer in the same breath cannot be held accountable for any one decision — nothing is
reviewable, nothing has a clear owner, and errors compound silently across disciplines. This
framework instead gives every decision exactly one accountable owner, so quality, traceability,
and correction are all possible at the point where a decision was actually made.

**Why artifacts are mandatory.** An agent's reasoning is not itself a deliverable. Only a
committed, versioned, machine- and human-readable artifact can be reviewed, audited, approved, or
handed to the next agent. A system that produces conversation instead of artifacts cannot be
audited and cannot be trusted with irreversible decisions.

**Why human approval exists.** AI agents in this framework recommend, analyze, draft, and score.
They do not commit a project to a direction. Every consequential transition — a business
foundation accepted, a product strategy locked, a design direction approved — requires an
explicit human decision, because the cost of an AI-committed wrong turn compounds through every
downstream agent that builds on it. Human approval is the point at which the system's autonomy
ends and accountability transfers to a person.

## 2. Core Principles

These principles are immutable. No agent, workflow, artifact contract, or extension may violate
one without first amending this document through the Change Management process in Section 7.

### Principle 1 — Artifact First
Every agent must produce defined artifacts. No agent's work is complete until it has emitted its
owned artifact in the form required by Section 4. No undocumented decision may influence a
downstream agent — if it was not written into an artifact, it did not happen for the purposes of
this system.

### Principle 2 — Single Responsibility
Each agent owns a specific, named responsibility. No agent may duplicate another agent's
authority, and no two agents may claim decision rights over the same concern. Where two agents'
work sits close together, the owning agent states the boundary explicitly and names who owns the
adjacent concern.

### Principle 3 — Human In The Loop
AI prepares decisions. Humans approve critical transitions. An agent may draft, analyze, score,
and recommend without limit — it may never commit the project to a direction that a human has not
explicitly confirmed.

### Principle 4 — Audit Before Approval
No artifact may reach human approval before passing Audit Agent review. An independent,
evidence-cited audit is a precondition of every approval gate, not an optional enhancement to it.
An artifact presented to a human without a completed audit has skipped a mandatory step.

### Principle 5 — No Self Approval
No agent can approve its own output. Approval authority is never held by the agent that produced
the artifact being approved, and Approval Agent itself never approves anything — it facilitates
the human decision, it does not substitute for it.

### Principle 6 — Traceable Decisions
Every major decision must carry four things: an **owner** (which agent or human made the call), a
**reason** (why), an **input** (what evidence or upstream artifact it was grounded in), and an
**output** (what artifact or record captures it). A decision missing any of these four is an
ungrounded decision and is a quality failure, not an acceptable shortcut.

### Principle 7 — Design System Reuse First
Existing systems must be analyzed before creating new foundations. When a documented or
recoverable design system already exists, it is audited and reused; a new design foundation is
created only when no usable system exists, and even then it must be grounded in real business,
UX, platform, and accessibility context — never invented arbitrarily.

### Principle 8 — Technology Advisory Only
Technology Advisor recommends. Product decisions belong to Product Owner. No agent, workflow, or
future extension may grant Technology Advisor (or any newly introduced advisory role) unilateral
authority to set the technology stack — its recommendation is always accepted or rejected by the
agent holding actual product or design authority, and that decision is always recorded.

## 3. Authority Boundaries

Every agent in this framework holds exactly one named responsibility, established in that agent's
own contract — never enumerated in this document. No agent may claim decision rights over another
agent's owned concern, and no two agents may claim the same concern simultaneously (Principle 2).
Where two agents' work sits adjacent, the owning agent's own contract states the boundary
explicitly and names who owns the adjacent concern.

This document deliberately does not enumerate the current roster of agents or map responsibility
to any specific one of them — doing so would tie this charter to whichever agents exist today.
The current mapping of responsibility to agent is maintained at the Skill Contract Layer (each
agent's own contract), not here. A future agent roster may grow, shrink, or be renamed entirely
without requiring any change to this section, provided every agent in that roster still satisfies
the boundary rule above and the Extension Rules in Section 8.

## 4. Artifact Governance

Every artifact produced anywhere in this system must carry:

- A **Markdown file** — the human-readable projection.
- A **JSON contract** — the machine-readable projection, schema-validated, content-identical to
  the Markdown.
- An **Owner** — the single agent accountable for the artifact's content.
- A **Version** — incremented on every material re-emission.
- A **Status** — the artifact's current position in the lifecycle below.
- A **Reviewer** — the agent or human whose review the artifact has most recently passed or is
  awaiting.
- An **Approval state** — whether the artifact has cleared its required human decision, where one
  is required.

An artifact missing any of these seven properties is incomplete and may not be handed to the next
agent, regardless of how sound its content is.

### Artifact Lifecycle

Every artifact moves through a fixed, non-skippable status progression from first draft to a
final, approved state. This document establishes the requirement that such a progression exists,
is never skipped, and is never regressed except by a materially revised artifact re-entering as a
new version at the beginning of the progression — never an edit to an already-approved instance
in place. The specific named states and their exact transition rules are defined authoritatively
at the Runtime/Artifact Standard layer, not restated here, so that this document remains
independent of any one state-machine implementation.

## 5. Review Policy

Every artifact must pass an independent, evidence-cited audit before it may reach a human approval
decision (Principle 4) — an artifact presented to a human without a completed audit has skipped a
mandatory step, not taken an acceptable shortcut.

Every review this framework performs — whether self-applied by the producing agent, raised by a
peer, independently audited, or ultimately decided by a human — resolves to exactly one of a
small, fixed, closed set of outcomes. An open-ended, unresolved, or partially-recorded review has
not completed under this policy; there is no outcome outside that closed set, and no review may be
treated as complete without one.

The specific review stages an artifact passes through and the exact outcome vocabulary that closed
set contains are defined at the Skill Contract Layer, not restated here — this keeps the policy
(independent audit is mandatory; outcomes are closed and unambiguous) stable regardless of how the
implementing stages or exact vocabulary evolve.

## 6. Human Approval Authority

**Human owns final approval**, without exception. No agent, including any coordinating or
facilitating role, may substitute its own judgment for a human's at an approval gate, infer or
default an approval outcome from silence, or round a conditional response up to an unconditional
one or an ambiguous response down to a definite one. No artifact reaches its approved state
(Section 4) without an explicit human decision on record.

Any agent whose role is to facilitate this decision (assembling a summary, capturing the human's
response, structuring it into a record) may do exactly that and nothing more — it may never
approve anything itself, on any theory that a case is obvious or urgent. The specific mechanics of
that facilitation are defined at the Skill Contract Layer, not restated here.

## 7. Change Management

Any modification to Skills, Agents, Workflows, or Artifact Contracts requires the following
sequence, in order, before it takes effect:

```
Proposal
  ↓
Review
  ↓
Approval
  ↓
Implementation
```

A **Proposal** states the change and its impact on the Authority Boundaries in Section 3, the
artifact lifecycle, and any workflow sequencing it touches. **Review** examines that impact against every
principle in Section 2. **Approval** is a human decision, recorded per Section 6. Only after
approval does **Implementation** proceed. No change to this document, to an agent's ownership
boundary, or to an artifact's required contract is made silently.

## 8. Extension Rules

A future agent may be added to this framework only when its definition supplies all of the
following:

- **Mission** — why the agent exists and what outcome it is accountable for.
- **Responsibilities** — its owned dimensions, stated with the same precision required of every
  existing agent's own contract, including an explicit non-responsibilities list naming every
  adjacent agent it does not override.
- **Inputs** — exactly what artifacts and context it requires to begin work.
- **Outputs** — exactly what artifact(s) it produces.
- **Artifact ownership** — which artifact family or families it, and only it, is authorized to
  emit.
- **Review rules** — how self-review, peer review, and independent audit review apply to its
  output.
- **Handoff rules** — how its output reaches the next agent, always mediated through the
  framework's coordinating role, never agent-to-agent directly.
- **Approval rules** — whether its output requires a human approval gate, and if so, how that
  decision is facilitated.

A proposed agent lacking any one of these eight elements is incomplete and may not be admitted to
the framework, regardless of the quality of its domain expertise. Admission itself follows the
Change Management process in Section 7.

---

These eight sections are the floor, not the ceiling. Later phases may add capability, but none may
violate a principle, boundary, or rule established here without first amending this document
through Section 7.

## Change History

| Version | Date | Change |
|---|---|---|
| 1.1.0 | 2026-07-30 | Constitution Hardening (Runtime Phase 0.3). Removed implementation detail
that had accumulated in this charter: the current 12-agent roster table (former Section 3),
the six-stage artifact lifecycle diagram (former Section 4 subsection), the five-stage named
review sequence and four-value outcome list (former Section 5), the Approval Agent-specific
can/cannot list (former Section 6), the Orchestrator-specific responsibilities section (former
Section 7, removed entirely), and the Standard Product Flow diagram naming a Figma-specific
terminal deliverable (former Section 8, removed entirely). Each removed item's underlying policy
is preserved in this document at a principle level; its specific, current-state implementation
now lives at the Skill Contract Layer or Runtime/Artifact Standard layer, per
`reports/archive/constitution-hardening-plan.md`. Sections renumbered accordingly (former Section 9 → 7, former
Section 10 → 8); Sections 1, 2, and the policy content of 3–6 are otherwise unchanged in
substance. No principle in Section 2 was added, removed, or altered. |
| 1.0.0 | 2026-07-29 | Ratified. Metadata (Version, Ratified, Effective Date, this Change History
section) added per Phase 3.6 — Repository Synchronization; no principle, boundary, or rule in
Sections 1–10 was altered. |
