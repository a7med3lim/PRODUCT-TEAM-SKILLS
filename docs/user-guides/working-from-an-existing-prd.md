# Working from an Existing PRD

## When you'd use this

You already have a PRD — written by you, a stakeholder, or another tool — and you want the system
to carry it through UX and UI design rather than write a new one from scratch. `project-intake`
classifies this as project type `prd`, and `orchestrator` routes it to the `existing-prd`
workflow.

## Reconciliation, not replacement

The core difference between `existing-prd` and `new-product` is a single word in the workflow
spec: `product-manager` **reconciles** the supplied PRD rather than authoring one from a blank
slate (`workflows/existing-prd/WORKFLOW.md`). Concretely, `product-manager`'s workflow branches on
`project-context.project_type`:

- For `Idea`, `Feature Request`, `Redesign`, `Existing Product`, `Existing Design System` → author
  the `prd` from scratch, using `business-analysis` as the strategic base.
- For `PRD` → treat the supplied prior PRD content (carried inside or referenced by
  `project-context`) as raw input to be **validated and re-staged**, not re-invented
  (`skills/product-manager/WORKFLOW.md`, step 3).

In practice this means your existing scope, features, and structure are the starting material.
`product-manager`'s job is to normalize that material into the system's required shape — most
notably staging it into MVP 1–4 if it isn't already staged that way — and to validate it against
what `business-analyst` and `design-intelligence-analyzer` find, not to discard it and start over.

## business-analyst still runs — even though you already have a PRD

It would be reasonable to assume that if you've already written a PRD, `business-analyst` is
redundant. It isn't skipped: `existing-prd` still runs `business-analyst` to produce
`business-analysis`, because it grounds `design-intelligence-analyzer` and gives `ux-researcher`
business context even when a PRD already exists (`workflows/existing-prd/WORKFLOW.md`). The
system doesn't treat your PRD's stated goals as a substitute for independent problem/business
analysis — it treats them as one input to be checked against that analysis.

## What happens when your supplied PRD conflicts with business-analysis

This is the part worth understanding before you hand over a PRD you're attached to. Two rules
govern what happens when the reconciliation surfaces a mismatch:

1. **`product-manager` never silently overrides upstream findings.** If `product-manager`
   disagrees with `business-analysis` or `design-intelligence-report` — including when that
   disagreement originates from your supplied PRD's own assumptions — it does not resolve the
   conflict itself. It raises the conflict to `orchestrator`, which may loop back to
   `business-analyst` or `design-intelligence-analyzer` for revision
   (`skills/product-manager/COLLABORATION_RULES.md`).
2. **Scope that no longer traces to a business-analysis goal isn't removed unilaterally.** The
   specific if/then rule for PRD-type projects: if a piece of your supplied PRD's scope doesn't
   trace to any goal found in `business-analysis`, `product-manager` flags it as a candidate for
   removal in the `prd`'s open questions — it does not delete it on its own authority. That
   decision is left to the human approval gate (`skills/product-manager/DECISION_RULES.md`).

So a conflict between your PRD and what `business-analyst` independently found doesn't get quietly
resolved in either direction. It gets routed to `orchestrator`, and ultimately to you, as an
explicit open question or a loop-back for revision — never as a silent edit.

## The approval gate is stricter here

`existing-prd`'s human approval gate after `prd` carries an extra expectation beyond the standard
sign-off: **explicit confirmation that the reconciled `prd` faithfully represents the supplied
source PRD** (`workflows/existing-prd/WORKFLOW.md`, Human Approval Points). This is where you
check that reconciliation didn't quietly drop or reshape something you cared about — if it did,
this is the point to catch it, because everything downstream (`ux-research-package`,
`ux-decision-record`, `ui-specification`) builds on the reconciled `prd`, not your original
document.

## What happens next

Once the reconciled `prd` is approved, the rest of the pipeline is identical in shape to
`new-product`: `ux-researcher` → `ux-architect` (gated) → `ui-designer` (gated), ending in an
approved `ui-specification` and populated Figma Hand-Off package. See
[Using Human Approval](./using-human-approval.md) and
[Creating Figma Hand-Off Packages](./creating-figma-handoff-packages.md).

## What to watch for

- Supply your PRD's actual content, not a paraphrase — `product-manager` reconciles what it's
  given; a thin summary gives it less to validate against and produces more open questions, not
  fewer.
- If your PRD already has staged phases (even informally), say so — it helps `product-manager`
  re-stage into MVP 1–4 rather than guess at intended sequencing from scratch.
- Expect open questions in the output if your PRD makes claims `business-analysis` can't
  corroborate. That's not the system doubting you — it's Constitution Principle 7 (no
  AI-generated decision without traceable context) applied to your own input as much as to
  anything else in the pipeline.
