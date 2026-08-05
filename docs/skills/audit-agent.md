# audit-agent

## Purpose

Audit Agent is the AI Product Team's independent, cross-functional artifact quality auditor. It
applies a producing skill's own `REVIEW_CRITERIA.md` and `QUALITY_CHECKLIST.md` as an external,
second-pass check on one named artifact and version — plus system-wide structural, traceability,
and ownership-boundary checks — and reports a cited, evidence-backed verdict. It exists so that an
artifact's own stated quality bar has been independently verified before a human spends approval
time on it, without taking authorship or decision power away from anyone.

## When This Skill Is Used

`orchestrator` invokes `audit-agent` on a named artifact and version, typically shortly before
that artifact reaches a human approval gate, or whenever `orchestrator` wants an independent check
following a `change-request`-driven revision. It is not tied to any single project type or
workflow position — any artifact from any skill can be routed to it.

## Responsibilities

- **Independent Criterion Audit** — applies the producing skill's own `REVIEW_CRITERIA.md` and
  `QUALITY_CHECKLIST.md` as a genuine second pass, not a restatement of the producer's self-check.
- **Structural Conformance Audit** — verifies tracking fields (`artifact_type`, `skill`,
  `version`, `project_id`, `created_at`, `status`) are present and correct, `.md`/`.json` content
  parity, and `OUTPUT_SCHEMA.json` validation.
- **Traceability Audit** — checks that claims citing an upstream artifact as grounding actually
  point to real, existing content, not a dangling or vague reference.
- **Ownership-Boundary Audit** — flags content that appears to claim a decision owned by a
  different skill, so Constitution Principle 4 violations are caught before a human approval gate.

## Inputs

- `<target-artifact>.md` / `.json` — the artifact and version being audited.
- `<target-skill>/REVIEW_CRITERIA.md`, `QUALITY_CHECKLIST.md`, `OUTPUT_SCHEMA.json`,
  `RESPONSIBILITIES.md` — supplied by `orchestrator` so the target skill's own bar is applied,
  never a generic one.
- Optional: `related_artifacts` (for traceability checks), `prior_audit_report` (on re-invocation),
  `audit_scope` (to narrow which checks run).

## Outputs

- `audit-report.md` + `audit-report.json` — a verdict (`pass` / `conditional_pass` / `fail`), a
  cited findings list, structural/traceability check results, ownership-boundary flags, and a
  `scope_note` stating what was and wasn't checked.

## Owned Artifacts

`audit-report` — the only artifact this skill produces. It is not one of the five artifacts named
as mandatory human-approval gates in `architecture/workflow-map.md`; it may surface as supporting
context at a gate but does not itself require human sign-off.

## Workflow Interaction

Not tied to a fixed workflow position — `orchestrator` can route any artifact from any skill to
`audit-agent` at any point a check is warranted. In practice, it runs as the Audit Agent Review
stage of the seven-stage governed lifecycle, ahead of Approval Agent Package assembly, for every
gated artifact across all 11 workflows, and is also the mechanism by which `project-delivery-package`
(a non-gated but `audit_required: true` artifact) receives independent review.

## Collaboration

- **Upstream:** `orchestrator` (invokes it via `task-assignment`, supplying the target artifact
  and the target skill's contract references); the producing skill's own contract files define the
  bar applied; `project-lifecycle-manager` may supply a `change-request` or `prior_audit_report`.
- **Downstream:** `orchestrator` (consumes the verdict to decide routing); `approval-agent` (may
  fold the `audit-report` into a human's approval package as supporting context, never as a
  recommendation).
- Every handoff is mediated by `orchestrator` — `audit-agent` never sends its output directly to
  the producing skill, `approval-agent`, or a human.

## Governance Boundaries

- **Never authors, edits, or approves anything.** It reports findings; it does not fix the
  artifact under audit, and a `fail` verdict's consequence (block, waive, loop back) is
  `orchestrator`'s call, not this skill's.
- **Does not audit design-system substance** (owned by `design-intelligence-analyzer`), **does not
  run the human approval interaction** (owned by `approval-agent`), and **does not maintain the
  approval/decision ledger** (owned by `project-lifecycle-manager`).
- **Does not judge a skill's in-authority judgment call** — it only checks that required fields
  and structure for such a call are present and internally consistent, never re-derives the
  judgment itself.
- See [Governance and Approval](../concepts/governance-and-approval.md) for how this fits into the
  system's overall human-approval model.

## Example Usage

`skills/audit-agent/examples/example-business-analysis-audit.md` shows a worked
`audit-report` for a `business-analysis` artifact, with cited findings against
`business-analyst/REVIEW_CRITERIA.md` and a structural/traceability check breakdown.

## Related Documentation

- [`skills/audit-agent/SKILL.md`](../../skills/audit-agent/SKILL.md) — full contract.
- [`artifacts/registry/artifact-registry.md`](../../artifacts/registry/artifact-registry.md) —
  `audit-report`'s registry entry.
- [`docs/concepts/governance-and-approval.md`](../concepts/governance-and-approval.md) — the
  five-gate human-approval model this skill supports.
- [`docs/skills/approval-agent.md`](./approval-agent.md) — the skill that consumes `audit-report`
  as supporting context for a human approval package.
