# Constitution Summary

Summary of `PROJECT_CONSTITUTION.md` as it currently stands (10 sections, 8 Core Principles). Two
amendment proposals exist alongside it (`PROJECT_CONSTITUTION_AMENDMENT_V1.md`,
`PROJECT_CONSTITUTION_AMENDMENT_V1.1.md`) — both are explicitly marked "Proposal — pending Review
and Approval" in their own text and are **not yet in force**; they are noted at the end of this
summary for completeness, not folded into the principle count below.

## Principles (Section 2 — Core Principles)

1. **Artifact First** — every agent must produce defined artifacts; no undocumented decision may
   influence a downstream agent.
2. **Single Responsibility** — each agent owns a specific responsibility; no two agents may claim
   the same decision.
3. **Human In The Loop** — AI prepares decisions, humans approve critical transitions.
4. **Audit Before Approval** — no artifact reaches human approval before passing Audit Agent
   review.
5. **No Self Approval** — no agent, including Approval Agent, can approve its own output.
6. **Traceable Decisions** — every major decision carries owner, reason, input, and output.
7. **Design System Reuse First** — existing systems are analyzed and reused before a new
   foundation is created.
8. **Technology Advisory Only** — Technology Advisor recommends; Product Owner decides.

## Agent Authority Rules (Section 3)

A 12-row table (`Agent | Owns | Does Not Own`) covering every skill in the roster: Orchestrator,
Project Intake, Project Lifecycle Manager, Business Analyst, Product Manager, Design Intelligence
Analyzer, Technology Advisor, UX Researcher, UX Architect, UI Designer, Audit Agent, Approval
Agent. Each row states a positive ownership grant and an explicit negative boundary — the
mechanism that operationalizes Principle 2 (Single Responsibility) concretely per agent.

## Approval Rules (Sections 5 and 6)

- **Review System (Section 5):** five stages — Self Review, Peer Review, Audit Agent Review,
  Approval Package, Human Decision — with exactly four valid outcomes: Approved, Needs Revision,
  Rejected, Blocked.
- **Approval Governance (Section 6):** Approval Agent can prepare the package, summarize the
  decision, and collect feedback; it cannot approve anything, infer an outcome from silence, or
  round a conditional response up to an unconditional one. The human owns final approval,
  without exception.

## Artifact Rules (Section 4)

Every artifact must carry seven properties: Markdown file, JSON contract, Owner, Version, Status,
Reviewer, Approval state. The lifecycle is `Draft → Review → Audit → Approval → Approved →
Consumed by next agent`, with no stage skippable and no regression from `Approved` back to
`Draft` (a revision is a new version, re-entering at `Draft`).

## Orchestrator Rules (Section 7)

Orchestrator's responsibilities: understand intent, select workflow, assign agents, manage
dependencies, trigger reviews, trigger audits, manage approval gates, handle revisions.
Orchestrator explicitly **cannot**: create business/product/UX/UI decisions of its own, override
human approval, or change any agent's ownership boundary.

## Standard Product Flow (Section 8)

```
User Idea → Orchestrator → Discovery → Business Analyst → Audit → Approval →
Product Manager → Audit → Approval → UX Researcher → Audit → Approval →
UX Architect → Audit → Approval → UI Designer → Audit → Approval → Figma Handoff Prompt
```

This is the Constitution's own stated ideal sequence — every domain agent audited before
approval, approved before the next agent begins. See `missing-gaps-report.md` for how far current
`workflows/` and `orchestrator` are from actually implementing this diagram.

## Change Management (Section 9)

Any modification to Skills, Agents, Workflows, or Artifact Contracts requires: **Proposal → Review
→ Approval → Implementation**, in that order, before it takes effect. Nothing is changed silently.

## Extension Rules (Section 10)

A future agent may be admitted only when its definition supplies all eight of: Mission,
Responsibilities, Inputs, Outputs, Artifact ownership, Review rules, Handoff rules, Approval
rules.

## Pending Amendments (not yet in force)

- **`PROJECT_CONSTITUTION_AMENDMENT_V1.md`** — adds: the 7-step Agent Execution Lifecycle (Input
  Ownership → Artifact Creation → Self Review → Audit Agent Review → Approval Agent Package →
  Human Approval → Handoff); explicit Review/Approval/Orchestrator governance detail; a
  provisional "Figma Handoff Prompt Agent" governance section; three additional admission
  conditions for future agents.
- **`PROJECT_CONSTITUTION_AMENDMENT_V1.1.md`** — adds: explicit mandatory gates after all 5
  (previously implicit) — Business Analysis/BRD, PRD, UX Research Package, UX Architecture
  Decision Record, UI Specification — plus a conditional 6th (Design Handoff); a 10-state artifact
  lifecycle state machine (mapped back onto the base 4-value `status` field); a rename of V1's
  "Figma Handoff Prompt Agent" to "Design Handoff Agent" for tool-neutrality, producing
  `design-handoff.md`/`.json` with a `target_tool` field; formal definitions for Business Owner /
  Product Owner / Reviewer / Approver; a mandatory `approval-decision` artifact with 7 required
  fields for every gate.
