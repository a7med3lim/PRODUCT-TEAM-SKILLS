# Generating a Delivery Package

## Overview

A Project Delivery Package (`project-delivery-package`) is the final, human-facing deliverable
`project-delivery-generator` compiles from whichever artifacts a project has already produced and
had approved. It is not a new decision or a new piece of content — it aggregates Executive
Summary, Approved Requirements, UX Documentation, UI Specification, Design Prompt, Figma Handoff,
Decisions History, and Approval History into one coherent package, with a required Version
Manifest naming the exact version of every source artifact it packaged. Every statement in it
traces back to a specific, already-approved source — nothing is invented at this stage.

## When To Use

`orchestrator` invokes `project-delivery-generator` after a workflow reaches its terminal artifact
and the relevant upstream artifacts are `approved`. It is wired into 6 of 11 workflows:
`new-product`, `existing-product`, `redesign`, `feature-request`, `ui-only`, and `figma-handoff`.
`existing-prd` and `ux-only` do not currently produce a delivery package — this is a disclosed
scoping decision, not an oversight (`ux-only` never reaches `ui-specification`; `existing-prd` was
outside the approved workflow set when this capability was added).

## Required Inputs

`project-delivery-generator` draws on whichever of the following governed artifacts a project has
produced and had approved — at least one terminal-scope artifact (`ui-specification` or
`figma-hand-off-package`) is required to run at all; the rest are included when available and
marked absent-by-design in the completeness metadata when a partial-scope workflow never produced
them:

- Business Analysis (`business-analysis`)
- PRD (`prd`)
- UX Research Package (`ux-research-package`)
- UX Decision Record (`ux-decision-record`)
- UI Specification (`ui-specification`)
- Design Generation Prompt (`design-generation-prompt`)
- MVP Plan (`mvp-plan`)
- Decision History (`decision-record-<n>`)
- Approval History (`approval-log`)

Every source artifact supplied must already be `status: approved` — this skill never compiles
from a draft or in-review artifact.

## Generated Outputs

- **Executive Summary** — a short, human-facing condensation of `business-analysis` and `prd`.
  Every sentence cites a `source_ref`; nothing is added that isn't already stated in those sources.
- **Delivery Package** — the full compiled document: Approved Requirements, UX Documentation, UI
  Specification, Design Prompt, and Figma Handoff sections, each restating already-approved
  content with its source cited.
- **Traceability information** — every section-level and claim-level statement carries a
  `source_ref` (artifact type + version). A statement with no traceable source is omitted, never
  invented. `completeness` metadata explicitly marks any section absent because the triggering
  workflow is partial-scope, so a reader can always tell an intentional omission from a gap.
- **Version manifest** — a required, structured record of the exact version and status of every
  source artifact actually packaged, making any two delivery-package versions diffable against
  each other.

## Process Flow

```
Idea
 ↓
Business Analysis
 ↓
PRD
 ↓
UX (UX Research Package → UX Decision Record)
 ↓
UI Specification
 ↓
Design Prompt
 ↓
Figma Handoff
 ↓
Project Delivery Package
```

Each of the first five steps (Business Analysis, PRD, UX Research, UX Decision Record, UI
Specification) passes through a mandatory human approval gate before the next step builds on it —
see [Governance and Approval](../concepts/governance-and-approval.md). Design Prompt and Figma
Handoff are not separate gates; Project Delivery Package, the final step, is independently audited
(`audit_required: true`) but is not itself a human approval gate (`approval_required: false`).

## Governance Boundaries

- **Does not create product decisions.** It restates already-approved content from
  `business-analyst`, `product-manager`, `ux-researcher`, `ux-architect`, `ui-designer`, and
  `design-prompt-generator`; it never adds a new requirement, finding, or design decision.
- **Does not replace human approval.** The five governed gates upstream of this step already
  required human sign-off; this step does not re-open or substitute for any of them, and its own
  output carries `approval_required: false` — the human reviews it as a finished compilation, not
  a fresh approval event.
- **Does not modify source artifacts.** This skill is strictly read-only toward every artifact it
  compiles from. A perceived defect in a source is raised to `orchestrator` as a conflict, never
  corrected directly by this skill.
- **Does not bypass `orchestrator`.** Like every skill in the system, it is only ever invoked via
  an `orchestrator`-issued `task-assignment`, and it never hands its output to another skill or to
  the human directly — it always returns the artifact to `orchestrator` for routing.

## Related Documentation

- [`docs/skills/project-delivery-generator.md`](../skills/project-delivery-generator.md) — full
  skill reference.
- [`docs/skills/design-prompt-generator.md`](../skills/design-prompt-generator.md) — the skill
  whose output feeds this package's Design Prompt section.
- [`docs/concepts/governance-and-approval.md`](../concepts/governance-and-approval.md) — the
  five-gate model this package's inputs pass through before compilation.
- [`artifacts/registry/artifact-registry.md`](../../artifacts/registry/artifact-registry.md) —
  `project-delivery-package`'s registry entry.
- [`docs/user-guides/using-human-approval.md`](./using-human-approval.md) — how the upstream gates
  this package depends on actually work.
