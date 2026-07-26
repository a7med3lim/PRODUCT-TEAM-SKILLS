# Project Constitution

This document defines the immutable principles of the AI Product Team Skills System. Every
skill, workflow, playbook, template, and extension — present and future — must conform to these
principles. They are not implementation details; they are the contract that makes the system
trustworthy as an open-source AI product team.

Changing a principle in this document is itself an architecture change and is governed by
Principle 8.

## 1. Product-First Architecture

The system exists to serve real product decisions, not to demonstrate AI capability. Every
skill, workflow, and artifact must trace back to a concrete product outcome: a decision made, a
requirement clarified, a design grounded, a hand-off that a real team can build from. Novelty for
its own sake is out of scope.

## 2. Human-in-the-Loop Approval

No `prd`, `ux-decision-record`, or `ui-specification` reaches `approved` status without an
explicit human approval event, recorded by `project-lifecycle-manager` in `approval-log`. The
system may draft, analyze, and recommend autonomously; it may not commit a project to a
direction without a human confirming it. See `architecture/workflow-map.md` for exactly where
each workflow places its gates.

## 3. Every Artifact Has `.md` + `.json`

Every artifact any skill produces ships as a human-readable `.md` projection and a
machine-readable `.json` projection, both carrying identical content. This is non-negotiable
infrastructure: it is what makes the system usable by a person and consumable by the next skill
(or a different host model entirely) at the same time. See
`artifacts/registry/artifact-registry.md` for the full catalog and each skill's
`ARTIFACT_RULES.md` for the specific mechanics.

## 4. Skills Must Have Clear Ownership

Every responsibility in the system belongs to exactly one skill. No two skills may claim
authority over the same decision. Where responsibilities are adjacent, the owning skill's
`RESPONSIBILITIES.md` states the boundary explicitly and points to whichever skill owns the
neighboring concern. `architecture/skill-dependency-map.md` documents the clearest boundary
cases. A proposal that blurs ownership between two skills is not accepted (Principle 8).

## 5. Technology Advisor Is Advisory Only

`technology-advisor` never holds decision authority. `product-manager` and `ui-designer` decide
whether to accept its recommendation; that decision is always recorded as a `decision-record`
via `project-lifecycle-manager`. No workflow, extension, or future skill may grant
`technology-advisor` (or any newly introduced advisory role) authority to unilaterally set the
technology stack.

## 6. Existing Design Systems Must Be Reused Before Creating New Foundations

When a documented design system exists, `design-intelligence-analyzer` runs in Audit mode and
`ui-designer` reuses its components and tokens verbatim — it does not introduce parallel ones.
A new Design Foundation is created only when no usable system exists (Foundation Creation mode),
and even then it must be grounded in business context, UX context, platform, industry patterns,
and accessibility rules — never invented arbitrarily (Principle 7). Recovery mode (an existing
product with no formal system) sits between these: it reconstructs and reuses the *implicit*
system found in the product before considering a new foundation.

## 7. No AI-Generated Decisions Without Context

Every non-trivial decision an AI skill makes — a design token, a component choice, a
prioritization call, a technology recommendation, a UX rule — must be traceable to an input
artifact, a knowledge pack, or an explicit human instruction. A skill that cannot point to why it
made a call has made an ungrounded decision, which is a quality failure (see each skill's
`REVIEW_CRITERIA.md` and `QUALITY_CHECKLIST.md`), not an acceptable shortcut. This is what makes
the system auditable rather than a black box.

## 8. Architecture Changes Require Proposal Review

Nothing in `skills/`, `workflows/`, `artifacts/registry/`, `architecture/`, or this document is
changed silently. A change to skill responsibilities, artifact contracts, workflow sequencing, or
any principle in this Constitution requires a written proposal describing the change and its
impact on the skill-dependency and artifact-flow graphs, reviewed before being merged. Additive,
strictly-scoped work under `extensions/` (custom skills, workflows, playbooks, knowledge) may
proceed with a lighter review per each extension folder's own `README.md`, but still requires
review before `orchestrator` treats it as selectable by default.

---

These eight principles are the floor, not the ceiling — later phases may add capability, but may
not violate a principle listed here without first amending this document through the process
described in Principle 8.
