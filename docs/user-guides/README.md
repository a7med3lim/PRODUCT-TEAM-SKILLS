# User Guides

These guides assume you have already been through `docs/quick-start/` once and run at least one
project through the system. Quick-start teaches the mechanics of a single run, start to finish.
These guides go deeper on the recurring tasks you'll actually reach for once you're using the
system for real work — what each one means conceptually, when and why you'd reach for it, how the
system supports it end to end, and what to watch for.

Each guide is self-contained. Read the one that matches what you're trying to do; you don't need
to read them in order.

## The guides

- **[Creating a Product from an Idea](./creating-a-product-from-an-idea.md)** — the
  `new-product` workflow, and why the system insists on grounding a brand-new product in business
  analysis and design intelligence before `product-manager` ever writes a word of the `prd`.

- **[Working from an Existing PRD](./working-from-an-existing-prd.md)** — the `existing-prd`
  workflow: how `product-manager` reconciles a PRD you already wrote instead of replacing it, and
  what happens when your PRD's assumptions don't match what `business-analyst` finds.

- **[Continuing an Existing Product](./continuing-an-existing-product.md)** — the
  `existing-product` workflow: Audit vs. Recovery mode in `design-intelligence-analyzer`, and why
  the system reuses whatever design system your product already has instead of starting fresh.

- **[Using MVPs](./using-mvps.md)** — how `prd` stages features into MVP 1–4, how
  `project-lifecycle-manager` tracks stage status over the life of a project, and how a feature
  gets deferred to a later stage instead of built now.

- **[Handling Change Requests](./handling-change-requests.md)** — the full
  change-request → impact-analysis → scoped-update → new-version lifecycle for changing something
  that's already shipped, walked through using the system's own checkout-screen worked example.

- **[Using Human Approval](./using-human-approval.md)** — the three mandatory approval gates
  (after `prd`, after `ux-decision-record`, after `ui-specification`), what an artifact's status
  transitions look like, and why the system never auto-approves anything.

- **[Creating Figma Hand-Off Packages](./creating-figma-handoff-packages.md)** — the nine-stage
  Figma Hand-Off package `ui-designer` populates from an approved `ui-specification`, and the
  standalone `figma-handoff` workflow for re-packaging without redoing any design work.

- **[Generating a Delivery Package](./generating-a-delivery-package.md)** — how
  `project-delivery-generator` compiles a final, human-facing `project-delivery-package` from
  whichever already-approved artifacts a project produced, and why it's audited but not itself a
  human-approval gate.

## A note on scope

This is a Markdown/JSON skill-definition framework loaded into an AI model's context — not a
running application. "Invoking a skill" means `orchestrator` assembling a `task-assignment` and
routing it; "producing an artifact" means writing a `.md` + `.json` pair to that project's
artifact store. Every skill, workflow, and artifact name used in these guides is a real one from
`skills/`, `workflows/`, and `artifacts/registry/artifact-registry.md` — nothing here is
hypothetical.
