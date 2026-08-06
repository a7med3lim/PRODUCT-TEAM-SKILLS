# Governance and Approval

This is the canonical explanation of the system's human-approval model. Other pages
(`docs/user-guides/using-human-approval.md`, `docs/workflows/README.md`) link here rather than
restating it, so a future gate-count change only needs to be corrected in one place.

## The Five Governed Approval Gates

Every full-pipeline workflow routes the following five domain artifacts through a mandatory human
approval gate, in this order:

1. **Business Analysis** — `business-analyst`'s `business-analysis`.
2. **Product Management** — `product-manager`'s `prd`.
3. **UX Research** — `ux-researcher`'s `ux-research-package`.
4. **UX Architecture** — `ux-architect`'s `ux-decision-record`.
5. **UI Specification** — `ui-designer`'s `ui-specification`.

This is a Constitution-level guarantee (Principle 3), not a workflow convenience: none of these
five artifacts reaches `approved` status without an explicit human approval event, recorded by
`project-lifecycle-manager` in `approval-log`. Each gate also runs the full seven-stage governed
lifecycle — Skill Execution → Self Review → Audit Agent Review → Approval Agent Package → Human
Approval Gate → Project Lifecycle Manager Record → Next Skill Handoff — per
`PROJECT_CONSTITUTION.md` Section 6 and `orchestrator/DECISION_RULES.md`'s "Mandatory gates" list.

## Gate Count by Workflow

| Workflow | Gates |
|---|---|
| `new-product`, `existing-prd`, `existing-product`, `redesign` | after `business-analysis`, `prd`, `ux-research-package`, `ux-decision-record`, `ui-specification` (5) |
| `feature-request` | after `business-analysis` (when `business-analyst` runs), `prd`, `ux-decision-record`, `ui-specification` (4) |
| `ux-only` | after `business-analysis`, `prd`, `ux-research-package`, `ux-decision-record` (final) (4) |
| `ui-only` | after `ui-specification` (sole) (1) |
| `figma-handoff` | none by default; conditional gate only if the referenced `ui-specification` is not the current approved version (0) |

Source of truth: `architecture/workflow-map.md`'s "The Five Governed Approval Gates" and "Human
Approval Points (by workflow)" sections, which this table matches exactly.

## Why the System Never Auto-Approves

No skill holds approval authority over its own output or another skill's: `product-manager`
cannot approve its own `prd`; `orchestrator` mediates every handoff but doesn't unilaterally
approve on the human's behalf either. `technology-advisor`'s recommendations are explicitly
advisory-only (Principle 8) precisely so that even a well-reasoned automated recommendation still
requires a recorded, human-traceable decision before it takes effect. Combined with Principle 6
(no AI-generated decision without traceable context), the approval gates are what make the system
auditable end to end: every `approved` status has a human event behind it in `approval-log`, not
just a skill's internal confidence that its own output was good enough.

## Where Approvals Are Recorded

Every approval or rejection at every gate is appended to `approval-log`, owned by
`project-lifecycle-manager`. Each entry records: the artifact and version being approved, the
approver identity, the gate name, the outcome (`approved`/`rejected`/`deferred`), a timestamp, and
any conditions attached. Entries are never overwritten — a correction is appended as a new entry
with a `supersedes` pointer back to the one it corrects.

## Related Reading

- [`docs/user-guides/using-human-approval.md`](../user-guides/using-human-approval.md) — status
  transitions, where approvals are recorded in practice, and what to watch for when a gate is
  rejected.
- [`docs/workflows/README.md`](../workflows/README.md) — per-workflow gate table and how
  `orchestrator` selects a workflow.
- [`architecture/workflow-map.md`](../../architecture/workflow-map.md) — the full source-of-truth
  gate specification.
- [`PROJECT_CONSTITUTION.md`](../../PROJECT_CONSTITUTION.md) — Section 6 (Human Approval Authority)
  and Principle 3 (Human In The Loop).
