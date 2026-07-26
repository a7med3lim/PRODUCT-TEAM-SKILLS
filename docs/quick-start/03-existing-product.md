# Starting From an Existing Product — `existing-product` Workflow

Takes a shipped product — with or without a documented design system — through business analysis,
design intelligence, and the full UX/UI pipeline to an approved, Figma-hand-off-ready UI
specification. Maps to `workflows/existing-product/WORKFLOW.md`. This is the one workflow that
serves two canonical project types (`existing_product` and `existing_design_system`) because the
pipeline shape is identical; only `design-intelligence-analyzer`'s mode differs.

This guide has two short sub-walkthroughs sharing the same product, since the divergence point is
narrow (step 3 and its downstream reuse discipline):

- **Audit mode** — you have a documented design system.
- **Recovery mode** — you have a shipped product but no formal design system.

**Worked example:** **DeskDrop**, a shipped internal tool for booking shared desks in a hybrid
office. It already exists and has real users.

---

## Sub-walkthrough A — Audit mode (documented design system exists)

### Step 1 — Describe the product and point to the system

**You say:**

> "We have DeskDrop, a live desk-booking tool for our hybrid office — employees reserve a desk for
> a day, admins manage the floor map. It's got usability complaints about the booking flow. We
> have a documented design system: a component library in Storybook and a token source in
> `design-tokens.json`. We want it audited and the booking flow reworked."

**What happens:** `project-intake` classifies this as project type `existing_design_system`,
captures `existing_assets` (screenshots/URL/description of DeskDrop) and
`design_system_status: documented` into `project-context`. `orchestrator` maps this to the
`existing-product` workflow (both `existing_product` and `existing_design_system` route here —
`workflows/existing-product/WORKFLOW.md`, "When to Use").

### Step 2 — Business analysis

**What happens:** `business-analyst` produces `business-analysis` — problem statement (booking
flow friction driving low adoption on desk-scarce days), goals, stakeholders (employees, facility
admins), risks, opportunities. Same as any other workflow's step.

### Step 3 — Design intelligence in Audit mode

**What happens:** Because `design_system_status` indicates a documented system, `design-
intelligence-analyzer` runs in **Design System Audit mode**: it evaluates the existing Storybook
components and tokens against your stated goals and accessibility rules, producing
`design-intelligence-report` with `mode: "audit"` — flagging what's sound to reuse (e.g., the
existing floor-map component) versus what's contributing to the booking friction. `technology-
advisor` runs in parallel if technology context is missing.

### Step 4 — PRD

**What happens:** `product-manager` produces `prd`, scoped as a set of MVP-staged improvements to
DeskDrop rather than a from-scratch product — e.g., MVP 1: `feat-simplified-booking-flow`,
`feat-desk-availability-at-a-glance`.

**Approval checkpoint — after `prd`:** review the scoped improvement plan against the usability
complaints you described. **You say:** `"Approved"` or send back scope adjustments.

### Step 5 — UX research

**What happens:** `ux-researcher` produces `ux-research-package` — pain points specific to the
current booking flow, synthesized from `business-analysis` and `prd`.

### Step 6 — UX decision record, reusing sound IA

**What happens:** `ux-architect` produces `ux-decision-record`. Because `design-intelligence-
report.mode == "audit"` confirms the existing navigation/IA pattern is sound, `ux-architect`
reuses it rather than redesigning it from scratch — only the booking flow itself is
re-architected.

**Approval checkpoint — after `ux-decision-record`:** confirm the reused IA still makes sense and
the reworked booking flow addresses the friction. **You say:** `"Approved"` or flag specifics.

### Step 7 — UI specification, reusing the audited system verbatim

**What happens:** `ui-designer` produces `ui-specification`, reusing the audited system's
components and tokens verbatim (per `PROJECT_CONSTITUTION.md` principle 6: existing design
systems must be reused before creating new foundations) — the new booking-flow screens are built
from existing Storybook components, not new ones. Once approved, the Figma Hand-Off package is
populated.

**Approval checkpoint — after `ui-specification` (final gate):** **You say:** `"Approved"` to
close out.

---

## Sub-walkthrough B — Recovery mode (existing product, no formal system)

Same product, different starting condition: DeskDrop exists but nobody ever formalized a design
system — components and styles are inconsistent across screens.

### Step 1 — Describe the product without a system

**You say:**

> "We have DeskDrop, a live desk-booking tool for our hybrid office. It works but was built
> ad hoc — no component library, no documented tokens, styles are inconsistent screen to screen.
> We want the booking flow improved and want the visual system brought under control."

**What happens:** `project-intake` classifies this as `existing_product`, captures
`existing_assets` and `design_system_status: none` (existing product, no formal system).
`orchestrator` maps this to the same `existing-product` workflow.

### Step 2 — Business analysis

**What happens:** Identical to sub-walkthrough A — `business-analyst` produces
`business-analysis`.

### Step 3 — Design intelligence in Recovery mode

**What happens:** Because the product exists without a documented system, `design-intelligence-
analyzer` runs in **Design System Recovery mode**: it infers the de facto patterns already in use
across DeskDrop's existing screens (colors, spacing, component shapes actually in production) and
normalizes them into a coherent baseline, producing `design-intelligence-report` with `mode:
"recovery"` — this is different from Audit mode, which evaluates an already-documented system;
Recovery mode reconstructs one that was never written down.

### Steps 4–6 — PRD, UX research, UX decision record

**What happens:** Same sequence and same approval gates as sub-walkthrough A — `product-manager`
produces `prd` (approval gate), `ux-researcher` produces `ux-research-package`, `ux-architect`
produces `ux-decision-record` (approval gate). The one difference: because there's no audited
system to certify the existing IA as sound, `ux-architect` isn't bound to reuse it verbatim the
way Audit mode encourages — it can restructure navigation where the recovered patterns don't hold
up.

### Step 7 — UI specification, applying the recovered/normalized system

**What happens:** `ui-designer` produces `ui-specification` applying the **recovered and
normalized** system from step 3 (not a brand-new one, and not the inconsistent as-found one) —
this is the substantive difference from sub-walkthrough A's "reuse verbatim" step. New screens
are built from the normalized component set, retroactively bringing consistency to what already
shipped.

**Approval checkpoint — after `ui-specification` (final gate):** **You say:** `"Approved"` to
close out; the Figma Hand-Off package is populated.

---

## What you end up with

Both sub-walkthroughs produce the same artifact set: `project-context`, `business-analysis`,
`design-intelligence-report` (`mode: "audit"` or `"recovery"`), `technology-recommendation`
(conditional), `prd`, `ux-research-package`, `ux-decision-record`, `ui-specification`, populated
Figma Hand-Off package — per `workflows/existing-product/WORKFLOW.md`, "Generated Artifacts." The
mode recorded on `design-intelligence-report` is the one durable marker of which path you took,
and it's what downstream skills (`ux-architect`, `ui-designer`) key their reuse-versus-rebuild
discipline on.
