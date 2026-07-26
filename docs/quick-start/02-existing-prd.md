# Starting From a Written PRD — `existing-prd` Workflow

Walks a supplied PRD through UX and UI design to an approved, Figma-hand-off-ready UI
specification, skipping product-definition work already done outside the system. Maps to
`workflows/existing-prd/WORKFLOW.md`.

**Worked example:** you already wrote a PRD for **LedgerLite**, a lightweight invoicing tool for
freelancers. It's a real document — strategy, features, MVP staging — just not authored inside
this system.

The steps below are identical in shape to [`01-first-project.md`](./01-first-project.md); this
guide only calls out where `existing-prd` diverges.

---

## Step 1 — Supply the PRD

**You say:**

> "Here's our PRD for LedgerLite, a freelancer invoicing tool [paste or attach the PRD content].
> We haven't built anything yet and don't have a design system. Please take this through UX and
> UI design."

**What happens:** `orchestrator` invokes `project-intake`, which classifies this as project type
`prd` — because a PRD document is supplied as input — and captures the supplied PRD content
directly into `project-context` (not authored fresh). `orchestrator` maps `prd` to the
`existing-prd` workflow.

## Step 2 — Business analysis (still runs)

**What happens:** Even though a PRD exists, `business-analyst` still runs and produces
`business-analysis`. This isn't redundant: it grounds `design-intelligence-analyzer` and gives
`ux-researcher` business context that a PRD document alone typically doesn't spell out
(stakeholders, risks, market opportunity) — see `workflows/existing-prd/WORKFLOW.md`, "Skills
Involved," step 2.

## Step 3 — Design intelligence and technology recommendation (parallel)

**What happens:** Same parallel step as the new-product path. Because LedgerLite has no product
and no design system yet, `design-intelligence-analyzer` runs in **foundation-creation mode**
(the mode is selected from `project-context.design_system_status`, not from the fact a PRD
exists) and produces `design-intelligence-report`. `technology-advisor` runs in parallel if
technology context is missing, producing `technology-recommendation`.

## Step 4 — PRD reconciliation, not authoring

**What happens:** This is the key difference from `01-first-project.md`. `product-manager`
doesn't write a PRD from a blank slate — it **reconciles** your supplied LedgerLite PRD against
`business-analysis` and `design-intelligence-report`, and normalizes it into the system's `prd`
artifact shape (MVP 1–4 staged, if your source document wasn't already staged that way). Where
your document already prioritized features, `product-manager` preserves that intent; it flags
anything it had to reinterpret or restage.

### Approval checkpoint — after `prd`

This gate carries extra weight versus the new-product path: you're not just approving scope, you
are explicitly confirming the reconciled `prd` **faithfully represents your original source
document** (`workflows/existing-prd/WORKFLOW.md`, "Human Approval Points"). Read the reconciled
MVP staging side by side with your source PRD's feature list.

**You say:** `"Approved — this matches our PRD"` to advance, or point out any drift, e.g. `"Our
PRD had recurring invoices in MVP 1, not MVP 2 — that's the whole point of the tool."`
`product-manager` revises and re-presents.

## Step 5 — UX research

**What happens:** Same as `01-first-project.md` step 5 — `ux-researcher` consumes `prd` and
`business-analysis`, produces `ux-research-package` (for LedgerLite: freelancer personas, pain
points around chasing late payments, confidence-tagged insights).

## Step 6 — UX decision record

**What happens:** Same as `01-first-project.md` step 6. `ux-architect` produces
`ux-decision-record` (IA, flows like "create and send an invoice," "record a payment," screen
inventory, UX rules).

### Approval checkpoint — after `ux-decision-record`

Same as the new-product path: review flows and screen inventory, approve or send back specifics.

## Step 7 — UI specification and Figma hand-off

**What happens:** Same as `01-first-project.md` step 7. `ui-designer` produces `ui-specification`
and, once approved, populates the Figma Hand-Off package.

### Approval checkpoint — after `ui-specification` (final gate)

Same as the new-product path — final visual/hand-off sign-off.

---

## What you end up with

The same artifact set as `01-first-project.md`: `project-context`, `business-analysis`,
`design-intelligence-report`, `technology-recommendation` (conditional), `prd`,
`ux-research-package`, `ux-decision-record`, `ui-specification`, populated Figma Hand-Off package
— per `workflows/existing-prd/WORKFLOW.md`, "Generated Artifacts." The only structural difference
from `01-first-project.md` is step 4: reconciliation of your supplied PRD instead of
from-scratch authoring, and the added approval question of source-fidelity at that gate.
