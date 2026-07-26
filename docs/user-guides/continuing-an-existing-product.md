# Continuing an Existing Product

## When you'd use this

You have a shipped product already — with or without a documented design system — and you want to
extend or improve it through the full business/UX/UI pipeline (not just a single discrete
change; for that, see [Handling Change Requests](./handling-change-requests.md)). `project-intake`
classifies this as `existing_product` or `existing_design_system`, and both route to the same
workflow: `existing-product`. It's the only workflow that serves two project types, because the
downstream pipeline shape is identical for both — only the mode `design-intelligence-analyzer`
runs in differs (`workflows/existing-product/WORKFLOW.md`).

You'll need to give `project-intake` your existing product context: screenshots, a live URL,
existing screens, or a description of current functionality, captured as
`project-context.existing_assets`. If you're claiming a documented design system exists, include
pointers to it — component library, token source, style guide.

## Audit mode vs. Recovery mode

`design-intelligence-analyzer` picks its mode from `project-context.design_system_status`:

- **Audit mode** — selected when `existing_design_system` is declared, i.e. a documented system
  actually exists. The skill evaluates that documented system: it collects the described
  component/token/variable/pattern/library inventory, scores coverage and consistency per
  category, and lists concrete gaps and risks
  (`skills/design-intelligence-analyzer/WORKFLOW.md`, steps 3–4). The output is an assessment of
  what's there, not a reconstruction.

- **Recovery mode** — selected when the product exists but has **no formal system** documented.
  Here the skill works from the described Existing Screens inventory instead of a documented
  system: it clusters elements into candidate Repeated Components, diffs same-purpose elements
  across screens to catalog Inconsistency, and produces a proposed de facto system with a
  consolidation plan. This is reverse-engineering a system that exists implicitly in the shipped
  product but was never written down.

Both modes populate the same `design-intelligence-report` artifact family, distinguished by its
`mode` field, and both feed `product-manager`, `ux-architect`, and `ui-designer` identically in
terms of pipeline shape — only what's inside the report differs.

## Why the existing system must be reused before creating anything new

This is Constitution Principle 6, and it's the reason `existing-product` exists as a distinct
workflow rather than just routing everyone through `new-product`: when a documented design system
exists, `design-intelligence-analyzer` runs in Audit mode and `ui-designer` reuses its components
and tokens **verbatim** — it does not introduce parallel ones. A new Design Foundation (Foundation
Creation mode) is only created when no usable system exists at all, and even then it must be
grounded per Principle 7, never invented arbitrarily.

Recovery mode sits deliberately between Audit and Foundation Creation: an existing product with no
formal system isn't treated as a blank slate just because nothing was written down. The *implicit*
system already embedded in the shipped screens is reconstructed and reused first — Foundation
Creation is only considered after that reconstruction, and only if it turns out there isn't enough
of a coherent implicit system to build on.

This same reuse discipline carries into `ux-architect` and `ui-designer`: `ux-architect` reuses the
existing navigation/IA pattern where `design-intelligence-report.mode == "audit"` confirms it's
sound, and `ui-designer` reuses the audited system verbatim in Audit mode, or applies the
recovered/normalized system in Recovery mode (`workflows/existing-product/WORKFLOW.md`). Nobody
downstream gets to quietly introduce a fresh component library because it seemed easier than
working with what's already there.

## What happens next

`product-manager` produces a `prd` — for this workflow it may scope work as a set of MVP-staged
improvements to the existing product rather than a from-scratch product plan. From there the
pipeline runs the same as `new-product`: `ux-researcher` → `ux-architect` (gated) → `ui-designer`
(gated), through to an approved `ui-specification` and populated Figma Hand-Off package. See
[Using Human Approval](./using-human-approval.md).

## What to watch for

- Vague or partial descriptions of your existing product weaken Recovery mode's ability to
  cluster repeated components accurately — the more complete your screen inventory, the more
  reliable the recovered de facto system and its consolidation plan.
- Don't claim `existing_design_system` status if what you actually have is a shipped product with
  no real documentation — that routes to Audit mode against nothing, when Recovery mode is what
  will actually produce something useful. Be honest with `project-intake` about what's documented
  versus what's just "the way it currently looks."
- If Recovery mode's Inconsistency catalog turns up meaningfully conflicting patterns for the
  same-purpose element across screens, expect that to surface as an explicit gap/risk in
  `design-intelligence-report` rather than a silently picked "winner" — resolving it is a call for
  a human, not the skill.
