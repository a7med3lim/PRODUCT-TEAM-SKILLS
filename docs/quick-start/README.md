# Quick Start

Five step-by-step walkthroughs, one per common entry point into the AI Product Team Skills
System. There is no CLI or executable here — this is a Markdown/JSON skill-definition framework
loaded into an AI model's context. "Running" the system means talking to the model with
`orchestrator`'s skill definition loaded, describing your request in plain language, and
responding at the human approval gates the workflow defines. Each guide shows literally what to
type and what to expect back, using one small worked example product carried consistently through
that guide.

Each guide corresponds to one of the system's canonical project types and its default workflow
(see `architecture/workflow-map.md` for the full selection table):

| Guide | Project type | Workflow | Use it when… |
|---|---|---|---|
| [`01-first-project.md`](./01-first-project.md) | `idea` | `workflows/new-product/` | You have a raw product idea and nothing else — no PRD, no product, no design system. |
| [`02-existing-prd.md`](./02-existing-prd.md) | `prd` | `workflows/existing-prd/` | You already have a written PRD and want the system to take it through UX/UI to hand-off. |
| [`03-existing-product.md`](./03-existing-product.md) | `existing_product` / `existing_design_system` | `workflows/existing-product/` | You have a shipped product — with or without a documented design system — and want it carried through the full pipeline. |
| [`04-feature-request.md`](./04-feature-request.md) | `feature_request` | `workflows/feature-request/` | You want to add or change one discrete piece of functionality on a project the system already knows. |
| [`05-redesign.md`](./05-redesign.md) | `redesign` | `workflows/redesign/` | You want a deliberate UX/UI overhaul of an existing product, not an incremental feature. |

## How to read these guides

Every guide follows the same shape:

1. **A worked example** — a small, plausible product idea, carried consistently through every
   step of that one guide only (the guides don't share a running example across files).
2. **Numbered steps**, each with:
   - **You say:** the literal message you send to the orchestrator.
   - **What happens:** which skill(s) run and what artifact(s) they produce, per that
     workflow's `WORKFLOW.md` and `workflow.json`.
   - **Approval checkpoint:** wherever the workflow defines a human approval gate, what to look
     at and what to say to advance ("approved") or send back for revision.
3. A closing summary of every artifact produced, so you can cross-check against
   `artifacts/registry/artifact-registry.md`.

## Before you start

You don't need to name skills or artifacts yourself — `orchestrator` is the single entry point
for every request, and it invokes `project-intake` to classify your request into one of the six
canonical project types before selecting a workflow (`architecture/workflow-map.md`, "Selection
Logic"). You only need to describe what you want in plain language; the guides below show you
what that description should contain so intake classifies it correctly on the first try, and what
to expect at each handoff so you recognize a normal step versus something worth questioning.

Three of the five guides (01, 02, 03) and the redesign guide (05) run the **full pipeline**:
`business-analyst` → `design-intelligence-analyzer`/`technology-advisor` → `product-manager` →
`ux-researcher` → `ux-architect` → `ui-designer`, with five human approval gates (after
`business-analysis`, `prd`, `ux-research-package`, `ux-decision-record`, `ui-specification`) — see
[Governance and Approval](../concepts/governance-and-approval.md) for the full model. The
feature-request guide (04) runs a shorter **change-scoped** path through
`project-lifecycle-manager`'s change-request mechanism.

## Where to go next

Once you've run a guide end to end, [`examples/`](../../examples/README.md) has six fully worked
scenarios showing every artifact a complete run produces, and
[`docs/user-guides/`](../user-guides/README.md) covers the recurring tasks (MVPs, change requests,
human approval, Figma hand-off, delivery packages) you'll reach for using the system for real
work.
