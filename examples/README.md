# Examples

Six fully worked, end-to-end scenarios exercising the full skill system, each tracing a real
request from raw input through every intermediate artifact to a final deliverable. Every skill,
workflow, and artifact name used in these examples is a real one from `skills/`, `workflows/`, and
`artifacts/registry/artifact-registry.md` — nothing here is hypothetical.

## Available Examples

- **[`startup-project/`](./startup-project/)** — ApproveFlow: a greenfield expense-approval SaaS,
  built from a pure idea with no existing product, PRD, or design system. Exercises the
  `new-product` workflow start to finish.

- **[`prd-with-mvps/`](./prd-with-mvps/)** — FieldSync: reconciling an already-written PRD staged
  across MVP1–MVP4. Exercises the `existing-prd` workflow.

- **[`existing-product/`](./existing-product/)** — StockFlow: an internal inventory tool with no
  documented design system. Exercises the `existing-product` workflow in Recovery mode.

- **[`existing-design-system/`](./existing-design-system/)** — Ledgerly: adding a new feature area
  to a product with a fully documented design system. Exercises the `existing-product` workflow
  in Audit mode.

- **[`redesign/`](./redesign/)** — TimeCard: an intentional UX/UI overhaul of a shipped app whose
  design system has drifted. Exercises the `redesign` workflow.

- **[`feature-request/`](./feature-request/)** — Adding CSV export to a shipped reporting tool.
  Exercises the `feature-request` workflow's change-request → impact-analysis → scoped-update →
  new-version lifecycle.

- **[`new-user-installation-journey/`](./new-user-installation-journey/)** — TableTurn: unlike the
  others, this one traces discovery and installation first, then a first project run — the Phase 4
  packaging and distribution layer end to end.

## Idea → Artifacts → Delivery: What a Run Produces

Each example above walks the same general shape, though the exact artifact set depends on the
workflow: a raw request is classified by `project-intake`, `orchestrator` selects a workflow, and
each subsequent skill produces its artifact as a `.md` + `.json` pair — `business-analysis` →
`prd` → `ux-research-package` → `ux-decision-record` → `ui-specification` → (`design-generation-prompt`
→) `figma-hand-off-package` (→ `project-delivery-package`, where the workflow includes it) — with a
human approval gate after each of the first five. See
[`docs/quick-start/01-first-project.md`](../docs/quick-start/01-first-project.md) for a guided,
step-by-step walkthrough of this same shape, and
[`docs/user-guides/README.md`](../docs/user-guides/README.md) for the recurring tasks (MVPs,
change requests, human approval) that come up across these scenarios.
