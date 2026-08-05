# project-delivery-generator

## Purpose

Project Delivery Generator is the AI Product Team's final delivery compiler. It synthesizes
already-approved artifacts — Executive Summary, Approved Requirements, UX Documentation, UI
Specification, Design Prompt, Figma Handoff, Decisions History, Approval History, plus a required
Version Manifest — into one final, human-facing `project-delivery-package`. It never creates new
requirements or product decisions, never modifies an approved artifact, and never becomes an
approval authority; it aggregates and presents what already exists, with full source traceability.

## When This Skill Is Used

`orchestrator` invokes `project-delivery-generator` after a workflow reaches its terminal artifact
and the relevant upstream artifacts are `approved`. It is wired into 6 of 11 workflows:
`new-product`, `existing-product`, `redesign`, `feature-request`, `ui-only`, and `figma-handoff`.
`existing-prd` and `ux-only` are deliberately excluded from this wiring.

## Responsibilities

- **Aggregating approved artifacts** into one coherent, human-facing package.
- **Executive Summary synthesis** — condensing `business-analysis` and `prd` into a short summary;
  every sentence traceable to a cited source field, never a new claim or recommendation.
- **Version manifest construction** — recording the exact version of every source artifact
  packaged, so any two package versions are diffable against each other.
- **Delivery package documentation** — assembling all eight content sections plus the Version
  Manifest.
- **Source traceability enforcement** — every statement carries a `source_ref`; an untraceable
  claim is omitted, never invented.
- **Completeness transparency** — for any source artifact absent because the triggering workflow is
  partial-scope, marking that section explicitly `absent_by_design` with a reason, never a silent
  omission.

## Inputs

At least one terminal-scope source artifact (in practice `ui-specification` or
`figma-hand-off-package`) is required. All of the following are optional, supplied when available:
`business-analysis`, `prd`, `ux-research-package`, `ux-decision-record`, `ui-specification`,
`design-generation-prompt`, `figma-hand-off-package` (a reference), `decision-record-<n>`,
`approval-log`, `mvp-plan`, and `prior_delivery_package` (for regeneration continuity). Every
source artifact supplied must be `status: approved`.

## Outputs

- `project-delivery-package.md` + `.json` — the nine required content fields: `executive_summary`,
  `approved_requirements`, `ux_documentation`, `ui_specification`, `design_prompt`,
  `figma_handoff`, `decisions_history`, `approval_history`, `version_manifest`, plus `completeness`,
  `delivery_scope`, and `open_questions`.

## Owned Artifacts

`project-delivery-package` — a non-numbered, singleton-current artifact per project (or per
project + MVP stage, where delivery is scoped to a specific `mvp-plan` stage). It carries
`audit_required: true` and `approval_required: false` — the first artifact in the registry to
combine independent audit with no human approval gate.

## Workflow Interaction

Runs as a purely additive terminal step, after `figma-hand-off-package` (where produced) or
`ui-specification` (in partial-scope workflows). It introduces no new human-approval gate anywhere
— all 11 workflows retain their pre-existing gate counts. See
[Generating a Delivery Package](../user-guides/generating-a-delivery-package.md) for the full
process flow from idea through to this final step.

## Collaboration

- **Upstream:** `orchestrator` (the sole invocation channel, supplying whichever source artifacts
  are available); `business-analyst`, `product-manager`, `ux-researcher`, `ux-architect`,
  `ui-designer`, `design-prompt-generator` (their respective approved artifacts, via
  `task-assignment` only); `project-lifecycle-manager` (`decision-record`, `approval-log`,
  `mvp-plan`).
- **Downstream:** `human` (the primary reader); `project-lifecycle-manager` (records each emission
  as a delivery event); `orchestrator` (tracks that the workflow's delivery obligation is
  satisfied). It is also routed to `audit-agent` for independent review before being considered
  final.

## Governance Boundaries

- **Never creates new requirements, product decisions, UX research, UI designs, or design tokens**
  — all of that remains owned by the respective producing skill; this skill only restates
  already-approved content.
- **Strictly read-only toward every source artifact.** A perceived defect in a source is raised to
  `orchestrator` as a conflict, never corrected directly.
- **Never approves anything, including its own output.** `approval_required: false` — no human
  sign-off is required for this artifact itself; the human reviews it as the finished compilation
  it is. It **is** independently audited by `audit-agent` (`audit_required: true`), which is a
  distinct, non-human-approval check.
- **Does not maintain the permanent decision-record/approval-log ledger** — owned by
  `project-lifecycle-manager`; this skill reads from that ledger, never writes to it.
- See [Governance and Approval](../concepts/governance-and-approval.md) for how the audited-but-
  not-gated pattern fits into the system's overall model.

## Example Usage

`skills/project-delivery-generator/examples/example-ui-only-delivery-package.md` shows a worked
`project-delivery-package` for the `ui-only` workflow, with several sections marked
`absent_by_design` (e.g. `ux_documentation`) since that partial-scope workflow never produces the
corresponding source artifacts.

## Related Documentation

- [`skills/project-delivery-generator/SKILL.md`](../../skills/project-delivery-generator/SKILL.md) —
  full contract.
- [`artifacts/registry/artifact-registry.md`](../../artifacts/registry/artifact-registry.md) —
  `project-delivery-package`'s registry entry.
- [`docs/user-guides/generating-a-delivery-package.md`](../user-guides/generating-a-delivery-package.md) —
  the task-oriented guide to this skill's output.
- [`docs/skills/design-prompt-generator.md`](./design-prompt-generator.md) — the skill whose
  output feeds this skill's Design Prompt section.
