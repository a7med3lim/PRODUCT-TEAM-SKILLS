# Runtime Transformation Plan

**Mode:** Analysis only. No existing file was modified to produce this plan. This document is
the sole output requested.

**Goal:** Transform the current prompt-driven workflow system (rules followed by an LLM's
in-context reasoning) into a runtime-enforced agentic system (rules mechanically checked by
executable logic that can refuse to proceed), without changing what the system is for or who
decides what.

---

## 1. Constitution Audit

`PROJECT_CONSTITUTION.md` (v1.0.0, 313 lines, 10 sections) was read in full for this plan. Summary
of what it actually establishes:

- **Section 1 (Mission)** states the framework's purpose in role-and-artifact terms only: turning
  "a raw idea into validated, build-ready product artifacts" via specialized roles, mandatory
  artifacts, and human approval. No product, industry, or domain is named.
- **Section 2 (8 Core Principles)** — Artifact First, Single Responsibility, Human In The Loop,
  Audit Before Approval, No Self Approval, Traceable Decisions, Design System Reuse First,
  Technology Advisory Only — are all structural rules about *how any agent must behave*, not
  rules about *what kind of product* is being built.
- **Section 3 (Agent Authority Model)** names roles generically (Orchestrator, Project Intake,
  Business Analyst, Product Manager, UX Researcher, UX Architect, UI Designer, Technology Advisor,
  Design Intelligence Analyzer, Project Lifecycle Manager, Audit Agent, Approval Agent) — every
  "Owns"/"Does Not Own" cell is a responsibility boundary, never a domain-specific instruction.
- **Section 4 (Artifact Governance)** defines the seven required properties of any artifact
  (Markdown, JSON, Owner, Version, Status, Reviewer, Approval state) and the fixed lifecycle
  `Draft → Review → Audit → Approval → Approved → Consumed` — generic to any artifact type.
- **Sections 5–7 (Review System, Approval Governance, Orchestrator Rules)** define the five-stage
  review sequence, the four valid outcomes, and Orchestrator's can/cannot list — all abstract
  process rules.
- **Section 8 (Standard Product Flow)** diagrams the canonical pipeline (Business Analyst → Audit
  → Approval → Product Manager → Audit → Approval → UX Researcher → Audit → Approval → UX
  Architect → Audit → Approval → UI Designer → Audit → Approval → Figma Handoff Prompt) — this is
  the one section closest to "product-specific," but it describes a *process* every product
  passes through, not any particular product's requirements.
- **Sections 9–10 (Change Management, Extension Rules)** are meta-rules about how the framework
  itself may change — again process, not product.

### 2. Verification — Framework-Level and Product-Agnostic

**Confirmed.** Zero references to any specific product, industry vertical, feature, technology
stack, or business domain appear anywhere in the Constitution's 10 sections. Every principle,
boundary, and rule is expressed in terms of *roles*, *artifacts*, *review stages*, and *approval
authority* — concepts that apply identically whether the product being built is a SaaS tool, a
mobile game, or an internal enterprise system. This property is exactly what makes a runtime
enforcement layer buildable at all: a runtime that mechanically checks "does this artifact have
all seven required properties" or "has Audit run before Approval was requested" needs no
knowledge of the product domain to do its job. The Constitution is already the right shape to sit
underneath a generic runtime — no Constitution change is required or proposed by this plan.

---

## 3. Orchestrator Architecture Audit

`skills/orchestrator/WORKFLOW.md` (254 lines) and `DECISION_RULES.md` (134 lines) specify a
10-step loop — Constitution Check → Receive → Classify → Plan → Assign → Receive/Monitor → Gate →
Resolve Conflict → Change Request → Complete — that already matches Constitution Section 7's
Orchestrator Rules faithfully: it never originates domain content, it sequences via
`task-assignment` only, and Step 6 already implements the full Audit → Approval Package → Human
Hold → Decision sequence Section 5/6 require.

**The gap is not in what is specified — it is in what enforces it.** Every one of these 254 lines
is prose an LLM is trusted to follow during a single, long, in-context session. There is no
independent process, state store, or validator that can refuse an action the orchestrator's own
prose forbids. Concretely:

- Step 4.1 ("assign a step only when required upstream artifacts exist at the necessary status")
  is a rule the *orchestrator itself* must remember to apply — no component checks it independently.
- Step 6.4 ("hold all downstream assignment... until the human responds") depends entirely on the
  LLM correctly modeling "holding" across turns — there is no lock, flag, or blocking state a
  downstream step could mechanically consult.
- Step 9.1 ("complete only when all required steps are approved") is evaluated by the orchestrator
  re-deriving this from its own narrated memory, not from a queryable source of truth.

This is a known, disclosed gap: `runtime/README.md` states outright that "no runtime code exists
yet; nothing here is executable," and every one of `runtime/runtime-components.md`'s 10 proposed
components (Runtime Adapter, Package Loader, Skill Loader, Workflow Loader, **Artifact Manager**,
Workspace Generator, **Approval Manager**, **Execution Context**, Output Writer, History Manager)
already has a fully worked Purpose/Inputs/Outputs/Dependencies/Failure-Conditions/Recovery-Strategy
specification — but zero of them exist as code, and **`skills/orchestrator/WORKFLOW.md` does not
reference any of them**. The runtime specification and the orchestrator's own process description
were written independently and have never been connected.

---

## 4. Missing Runtime Primitives

Given the above, "missing" is more precise than "nothing exists" — most of what's missing is the
**binding** between an already-specified concept and an actual mechanical implementation. The
primitives, in the order a transformation should build them:

| # | Primitive | Current state | What's actually missing |
|---|---|---|---|
| 1 | **Artifact Validator** | Conceptually specified as "Artifact Manager" in `runtime-components.md` §5 | An executable check that a produced `.md`+`.json` pair validates against the skill's real `OUTPUT_SCHEMA.json` *before* any downstream skill can be assigned it — today this is a self-review instruction, not an independent gate |
| 2 | **Status/State Ledger** | Conceptually specified as "Execution Context" in `runtime-components.md` §8, and as `project-status` the artifact | A queryable, single source of truth for "what status is artifact X actually at right now" that isn't just the orchestrator's own narrated memory — something a skill or the runtime itself can *read* rather than trust the orchestrator to have remembered correctly |
| 3 | **Gate Enforcement Hook** | Conceptually specified as "Approval Manager" in `runtime-components.md` §7 | A hard stop: a mechanism that makes it *impossible* (not merely against the rules) to assign the next step in a workflow while a gate's artifact is not `approved` — the difference between "the orchestrator is instructed to hold" and "the orchestrator cannot proceed even if it tries" |
| 4 | **Precondition Checker (skill-side)** | Not specified anywhere yet, in `runtime/` or in any skill contract | A per-invocation check, independent of the orchestrator's own bookkeeping, that a skill's required upstream artifact(s) actually carry `status: approved` before that skill's work begins — closes the single-point-of-failure identified in the prior orchestrator-behavior analysis |
| 5 | **Workflow State Machine** | Conceptually implied by `workflow.json`'s `execution_order`/`lifecycle_stages`, but never formalized as a state machine | A machine-readable representation of "which step is the project run currently at, and which steps are legally reachable from here" — today `workflow.json` describes the *shape* of a workflow, not an executable state transition table a runtime could step through |
| 6 | **Constitution Compliance Check (runtime form)** | Specified in prose as `orchestrator/WORKFLOW.md` Step 0 / `DECISION_RULES.md`'s Constitution Check rule, and as the `constitution-check` artifact | The same check, but performed by code against `workflow.json`'s actual gate list, rather than an LLM asserting it performed the comparison correctly |

**No new skill is required for any of the above.** These are runtime/infrastructure concerns —
they sit *underneath* the skill layer (validating what skills produce and consulting what skills
need), not as a new professional role with its own Mission/Responsibilities/Constitution Section
10 extension entry. Introducing them as "skills" would misuse the skill abstraction (which the
Constitution reserves for accountable professional roles) for what is actually enforcement
plumbing. This plan proposes zero new skills.

---

## 5. Constraints Verification

| Constraint | How this plan honors it |
|---|---|
| No new skills unless required | None of the six primitives above requires a new skill; all are runtime/enforcement components sitting outside the Agent Authority Model in Section 3 |
| No project-specific assumptions | Every primitive operates on the artifact/status/gate abstractions already defined generically in Sections 4–8 of the Constitution and in `artifacts/registry/`; none reference any specific product domain |
| Preserve artifact-first architecture | Every primitive's job is to *enforce* the existing `.md`+`.json` artifact contract more strictly — none introduce an alternative deliverable or bypass the artifact as the unit of work |
| Preserve human approval model | The Gate Enforcement Hook and Approval Manager binding make the existing four-outcome human decision model (`approved`/`approved_with_conditions`/`rejected`/`deferred`) *harder to bypass*, not different in shape |
| Constitution remains authority layer | Every primitive below is described as *enforcing* a rule the Constitution already states — this plan proposes no new principle, no change to the Agent Authority Model, and treats `PROJECT_CONSTITUTION.md` as unchanged and unchangeable by this work, per Section 9's own Change Management process |

---

## 6. Minimal Implementation Phases

The guiding principle: each phase should be independently valuable, independently reversible, and
should not require the next phase to already exist. Phases are ordered by dependency, not by
difficulty — a later phase genuinely cannot be built correctly without the state the earlier phase
establishes.

### Phase 1 — Artifact Validator (foundation)

Build the executable form of `runtime-components.md`'s Artifact Manager: given a skill's declared
`OUTPUT_SCHEMA.json` and a produced `.md`+`.json` pair, mechanically verify schema validity,
`.md`/`.json` content parity, and presence of the six required tracking fields
(`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status`) before the pair is
considered "produced" for any downstream purpose. This is foundational because every other
primitive needs a trustworthy artifact/status signal to consult — none of them can be built
correctly on top of a self-asserted, unverified artifact.

*Depends on: nothing new — consumes existing `OUTPUT_SCHEMA.json` files and the existing artifact
registry's tracking-field requirement, unchanged.*

### Phase 2 — Status/State Ledger

Build the executable form of the Execution Context: a single, queryable record of every artifact's
current `status` and every workflow step's current position, populated by Phase 1's validated
output rather than by the orchestrator's own narration. This turns `project-status` from "a
document the orchestrator writes describing what it believes happened" into "a ledger other
components can read as ground truth."

*Depends on: Phase 1 (a status ledger is only trustworthy if what it records passed independent
validation).*

### Phase 3 — Gate Enforcement Hook + Precondition Checker

Build the two enforcement primitives that actually change behavior, together, since they're the
same mechanism applied at two points: (a) a hook at the workflow level that refuses to let the
next step's `task-assignment` be issued while the ledger (Phase 2) shows the required gate artifact
is not `approved`; (b) the same check, applied per-skill-invocation, so a skill's own precondition
("my required upstream artifact must be approved") is verified independently of whether the
orchestrator issued the assignment correctly. This is where the demo's originally-reported
symptoms (gates bypassed, completion claimed prematurely, skills running without checking upstream
status) actually stop being possible, rather than merely being against the rules.

*Depends on: Phase 2 (there is nothing to enforce against until the ledger is trustworthy).*

### Phase 4 — Workflow State Machine + Constitution Compliance Check (hardening)

Formalize `workflow.json`'s `execution_order`/`lifecycle_stages` into an actual state-transition
table the runtime steps through, and reimplement the Constitution Check (`orchestrator/WORKFLOW.md`
Step 0) as code comparing that table's gate list against Constitution Section 8's five named gates
— removing the last point where the system relies on an LLM to have correctly self-verified its
own compliance. This phase is explicitly hardening, not new capability: everything it does was
already possible via Phases 1–3's primitives; it closes the remaining gap where the *shape* of the
workflow itself (not just artifact/gate status) is trusted rather than verified.

*Depends on: Phase 3 (a state machine is only meaningful once gate transitions are actually
enforced, not merely recorded).*

---

## 7. What This Plan Deliberately Does Not Do

- It does not propose changing `PROJECT_CONSTITUTION.md`, the Agent Authority Model, any skill's
  ownership boundary, or any artifact's required schema fields — those are unchanged inputs this
  runtime enforces, not targets of the transformation.
- It does not propose a new skill, since none of the identified primitives is a professional role
  accountable for a domain decision — they are infrastructure that makes existing roles'
  already-stated rules mechanically true.
- It does not propose collapsing, reordering, or removing any of the five mandatory human approval
  gates — Phase 3 makes them harder to skip, never easier.
- It does not implement any of the above. Per this task's explicit instruction, no file besides
  this plan was modified, and no phase above should begin without separate, explicit approval.
