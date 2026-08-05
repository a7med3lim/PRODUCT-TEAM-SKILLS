# Skill Standard v1.0 — The Foundation Constitution

This document is the constitution every AI Agent Skill in this system must follow. It does not
define any domain skill (Business Analyst, UX Researcher, UI Designer, etc.) — it defines the
rules those skills, and every skill added after them, must be built against. Where this document
and `PROJECT_CONSTITUTION.md` both speak to a topic, `PROJECT_CONSTITUTION.md`'s eight principles
govern (they are immutable per its own terms); this document specializes and operationalizes
those principles into a concrete authoring standard for skill definitions themselves.

## Purpose

### Why Skills exist
A single undifferentiated AI conversation trying to be a business analyst, a UX researcher, and a
UI designer at once has no clear owner for any one decision, no consistent quality bar, and no
way for a human to know which of its claims came from where. `PROJECT_CONSTITUTION.md` already
establishes that this system instead gives an AI ten (now twelve) distinct professional roles,
each with a mandate, inputs, outputs, decision authority, and quality bar. Skills are how that
separation is made real: each Skill is a bounded unit of professional judgment that can be
invoked, reviewed, and trusted on its own terms.

### Why a standard is required
Ten-plus independently authored skills, each free to define its own file shape, own vocabulary
for "done," and own idea of what a handoff looks like, would drift apart the moment a second
contributor touched the repository. A standard exists so that:
- A new skill is recognizable on sight to anyone who has read one other skill.
- `orchestrator` (and any host AI model) can route to a skill without special-casing its shape.
- `audit-agent` can apply a skill's own quality criteria, because those criteria are guaranteed to
  exist in a known location, in a known format.
- `approval-agent` can assemble an approval package, because every skill's artifacts carry the
  same tracking fields and the same `.md`+`.json` pairing.
- A future contributor extending the system (a new domain skill, a new orchestrator variant) has
  a template to build from instead of reverse-engineering conventions from ten existing folders.

## Definition of Skill

A Skill is not a prompt. A prompt is an instruction; a Skill is an accountable professional role.
Formally:

```
Skill = Knowledge Contract + Execution Rules + Quality Standards + Artifact Responsibility
```

- **Knowledge Contract** — who this role is, what expertise it brings, and — just as
  importantly — what it explicitly is not and does not know how to do (see
  `SKILL_FILE_STANDARD.md`'s `IDENTITY`/`RESPONSIBILITIES` sections).
- **Execution Rules** — the decision authority boundary (what it decides alone vs. escalates), the
  collaboration graph (who it hears from, who it hands off to), and the numbered workflow it
  follows every time it runs.
- **Quality Standards** — a self-review checklist the skill applies to its own output, and a
  review-criteria document an independent party (`audit-agent`, a human, or `orchestrator`) applies
  before accepting that output.
- **Artifact Responsibility** — ownership of one or more named artifact families, each shipped as
  a `.md`+`.json` pair with required tracking fields, versioned and handed off per
  `ARTIFACT_STANDARD.md` and `HANDOFF_STANDARD.md`.

A Skill missing any one of these four components is incomplete, regardless of how good its prose
is. A well-written role description with no artifact contract is a persona, not a Skill. A JSON
schema with no identity or decision rules is a data format, not a Skill.

## Skill Architecture Model

Every skill operates across three layers. A skill's *definition* (the files under `skills/<name>/`)
lives entirely in the Universal and Domain layers; the Project layer is supplied at invocation
time and never hard-coded into a skill's own files.

### Universal Layer
Rules shared by every skill in the system, regardless of domain. A skill definition does not
restate these — it inherits them by conforming to this Foundation and specializing them where its
own `ARTIFACT_RULES.md`/`REVIEW_CRITERIA.md`/etc. says so. The Universal Layer covers:
- **Artifact rules** — `.md`+`.json` pairing, tracking fields, numbered vs. singleton artifacts
  (`ARTIFACT_STANDARD.md`).
- **Review rules** — self-review and peer-review mechanics (`REVIEW_STANDARD.md`).
- **Audit rules** — how an independent auditor evaluates any artifact (`AUDIT_STANDARD.md`).
- **Approval rules** — how a human approval gate is assembled and captured
  (`APPROVAL_STANDARD.md`).
- **Handoff rules** — how one skill's output becomes another skill's input
  (`HANDOFF_STANDARD.md`).
- **Versioning rules** — semantic versioning for both skill definitions and artifacts
  (`VERSIONING_STANDARD.md`).

### Domain Layer
Role-specific intelligence — the actual expertise a skill brings, and the reason it exists as a
distinct role rather than being folded into another one. This is what makes a Business Analyst
different from a UX Researcher, or an Audit Agent different from an Approval Agent. Domain-layer
content lives in a skill's `IDENTITY.md`, `MISSION.md`, `RESPONSIBILITIES.md`, `CAPABILITIES.md`,
`THINKING_FRAMEWORK.md`, and `DECISION_RULES.md` (see `SKILL_FILE_STANDARD.md`). Examples of
domain intelligence already in this repository: Business Analysis (problem framing, stakeholder
mapping, risk scoring), UX (research synthesis, information architecture), UI (visual direction,
design tokens), Product Management (MVP staging, prioritization).

### Project Layer
Context specific to the one project currently being worked on — never part of a skill's own
definition, always supplied via `orchestrator`'s `task-assignment` and the upstream artifacts it
routes. Examples: the product idea, target users, platform, brand constraints, an existing
design system or codebase. A skill definition must never hard-code project-layer content (a
specific brand's tokens, a specific company's stakeholder names) — doing so is a `MEMORY_RULES.md`
violation (see existing skills' "What must NOT be retained across different projects" sections)
and a Foundation violation.

## Skill Lifecycle

Every skill invocation — regardless of domain — passes through the same mandatory lifecycle. A
skill's own `WORKFLOW.md` fills in domain-specific steps *within* this shape; it never skips a
stage.

```
Context Received
     ↓
Input Validation
     ↓
Analysis
     ↓
Execution
     ↓
Artifact Generation
     ↓
Self Review
     ↓
Peer Review
     ↓
Audit Review
     ↓
Fix Loop  (only if Peer Review or Audit Review finds a blocking issue — loops back to Execution)
     ↓
Approval Package
     ↓
Human Decision
     ↓
Handoff
```

Notes on stages that are conditional rather than universal:
- **Peer Review** applies when `COLLABORATION_RULES.md` names a downstream skill that reviews the
  artifact before it proceeds (e.g. a disputed finding raised through `orchestrator`); not every
  artifact requires a peer pass, but every skill must define whether and when one applies.
- **Audit Review** applies when `orchestrator` routes the artifact to `audit-agent` — typically
  before a human approval gate, per `AUDIT_STANDARD.md`. Not mandatory for every internal
  artifact, but mandatory before any artifact reaching a Constitution Principle 3 approval gate
  (`prd`, `ux-decision-record`, `ui-specification`, and any workflow-specific gate).
- **Fix Loop** only triggers on a blocking finding; a clean pass proceeds straight through.
- **Approval Package / Human Decision** apply only to artifacts that require Constitution
  Principle 3 human sign-off. Internal, non-gated artifacts (e.g. an intermediate
  `design-intelligence-report`) still pass through Self Review before Handoff, but do not require
  an Approval Package unless a workflow names them as a gate.
- **Handoff** never happens directly between skills — it always passes through `orchestrator`,
  per Constitution Principle 2's single-responsibility boundary (see every existing skill's
  `COLLABORATION_RULES.md`: "no skill invokes another skill directly").

## Core Principles

1. **Single Responsibility.** Each Skill owns a specific, named responsibility — stated as a short
   list of nouns in its `RESPONSIBILITIES.md`, not a vague mandate. No two skills may claim the
   same decision (Constitution Principle 2). A skill proposal that cannot state its responsibility
   in one sentence is not ready to be built.
2. **Artifact First.** A skill is not "done" with a unit of work until it has emitted its owned
   artifact as a `.md`+`.json` pair with required tracking fields (Constitution Principle 1,
   specialized by `ARTIFACT_STANDARD.md`). Reasoning, analysis, and conversation are inputs to the
   artifact, not substitutes for it.
3. **Review Before Progression.** No artifact proceeds to the next skill or to a human approval
   gate without passing Self Review, and without Audit Review where the lifecycle requires it. A
   skill that skips its own `QUALITY_CHECKLIST.md` has not completed its work.
4. **Human Decision Authority.** AI skills recommend, analyze, score, and draft. Only a human
   approves, rejects, or conditions an artifact that Constitution Principle 3 gates. No skill —
   including `approval-agent` — may infer, default, or time out to an approval outcome.
5. **Model Agnostic.** A skill's definition is plain Markdown and JSON — no model-specific prompt
   syntax, no proprietary tool-call format, no assumption about a specific host's context window
   or memory mechanism. It must be usable by Claude, ChatGPT, Gemini, Qwen, or a local model
   exactly as written (see `README.md`'s "Supported AI Models").
6. **Traceability.** Every non-trivial decision a skill records must be traceable to:
   - **Why** — the reasoning or rule that produced it.
   - **Evidence** — the input, upstream artifact, or knowledge source it's grounded in
     (Constitution Principle 6 — no AI-generated decision without context).
   - **Owner** — which skill (or which human, at an approval gate) is accountable for it.
   - **Date** — when it was decided (the artifact's `created_at`, or a `decision-record`'s
     `decision_at`).
   A decision missing any of these four is not traceable, and an artifact containing one fails
   review.

## Responsibility Boundaries

Every skill's `RESPONSIBILITIES.md` must define, explicitly and in this order:
- **Responsibilities** — the dimensions this skill owns, each with one line on what "owning" it
  means.
- **Non-Responsibilities** — every adjacent concern this skill could plausibly be confused with,
  each with an explicit `→ owned by <skill>` pointer. A skill's boundary is defined as much by
  this list as by what it claims to own.
- **Decision Authority** — what the skill decides alone, within its owned dimensions, versus what
  it must escalate to `orchestrator` or a human (its `DECISION_RULES.md` expands this in full).
- **Collaboration Rules** — who feeds it input, who consumes its output, and how conflicts are
  raised — always mediated by `orchestrator`, never skill-to-skill directly (its
  `COLLABORATION_RULES.md` expands this in full).

A skill proposal that cannot fill in all four sections before any code or content is written is
not ready to be built. See `SKILL_FILE_STANDARD.md` for exactly which file each section lives in.

## Artifact-Driven Execution

Every artifact any skill emits must contain, at minimum:
- **`<artifact-name>.md`** — the human-readable projection, for review and approval.
- **`<artifact-name>.json`** — the machine-readable projection, schema-validated, for the next
  skill or host model to consume programmatically.
- **Metadata** — the tracking fields every artifact in this system carries: `artifact_type`,
  `skill`, `version`, `project_id`, `created_at`, `status`.
- **Validation Result** — evidence that the artifact was checked before handoff: at minimum, the
  producing skill's own `QUALITY_CHECKLIST.md` pass; where the lifecycle requires it, an
  `audit-report` verdict as well. This is not a fifth file — it is the completed checklist state
  and/or referenced `audit-report`, and it must be inspectable, not merely asserted.

An artifact missing any of these four is incomplete and must not be handed off (`HANDOFF_STANDARD.md`).

## Review Philosophy

Four distinct review mechanisms exist, each with a different owner and a different question:
- **Self Review** — the producing skill applies its own `QUALITY_CHECKLIST.md` before emitting
  anything. Question: "did I meet my own stated bar?" (`REVIEW_STANDARD.md`).
- **Peer Review** — a downstream or adjacent skill disputes part of an artifact through
  `orchestrator`. Question: "does this hold up to the next skill that has to build on it?"
  (`REVIEW_STANDARD.md`).
- **Audit Agent Review** — an independent, evidence-cited pass against the producing skill's own
  `REVIEW_CRITERIA.md`, run by `audit-agent`. Question: "does this actually meet the bar it
  claims to meet, checked by someone other than its author?" (`AUDIT_STANDARD.md`).
- **Approval Review** — a human's judgment call at a Constitution Principle 3 gate, facilitated by
  `approval-agent`. Question: "should this be allowed to stand, regardless of whether it passed
  every automated check?" (`APPROVAL_STANDARD.md`).

These are ordered by increasing authority and decreasing frequency: every artifact gets Self
Review; not every artifact needs Peer or Audit Review; only gated artifacts need Approval Review.
No later stage substitutes for an earlier one — an artifact that skips Self Review does not get a
pass because Audit Review later approves it; the omission itself is a Foundation violation.

## Extension Rules

Adding a new skill to this system in the future follows a fixed shape, per Constitution
Section 7 (Change Management — architecture changes require proposal review):

```
New Skill Package
   =
Contract          (SKILL.md + the 17 supporting Domain/Universal files, per SKILL_FILE_STANDARD.md)
   +
Artifacts         (registered in artifacts/registry/, per ARTIFACT_STANDARD.md)
   +
Templates         (ready-to-fill output templates, per this skill's own templates/)
   +
Collaboration Rules  (upstream/downstream wiring declared, per HANDOFF_STANDARD.md)
```

Concretely, to add a new skill:
1. Copy `templates/skill-contract/` (the existing reusable scaffold) to `skills/<new-skill>/`.
2. Fill every file per `SKILL_FILE_STANDARD.md`, defining Responsibility Boundaries before
   anything else.
3. Define the skill's JSON contract per `SKILL_CONTRACT_STANDARD.md`.
4. Register every new artifact family in `artifacts/registry/`.
5. Add the skill to `skills/index.json` and `package-manifest.json`.
6. Submit for proposal review (Constitution Section 7) before `orchestrator` treats it as
   selectable by default — this Foundation does not itself grant that authority.

This Foundation does not build any domain skill. It defines the shape every domain skill —
present or future — must take.
