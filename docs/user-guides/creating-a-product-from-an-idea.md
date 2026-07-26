# Creating a Product from an Idea

## When you'd use this

You have a raw idea — no PRD, no existing product, no design system, maybe not even a firm sense
of who the users are yet. You want the system to take that idea all the way to an
approved, Figma-hand-off-ready `ui-specification`. This is the system's greenfield entry point:
the `new-product` workflow.

`orchestrator` selects `new-product` whenever `project-intake` classifies your request as project
type `idea` — no existing product, PRD, or design system supplied. That classification is
load-bearing: every downstream skill trusts `project-context.project_type` as final and does not
re-derive it (see `skills/project-intake/SKILL.md`). If you're vague about whether this is a new
idea or a continuation of something that already exists, `project-intake` is where that gets
resolved, so it's worth being precise up front about what does and doesn't already exist.

## Why classification happens before anything else

`project-intake` runs first, always, before any other skill touches your request. It collects the
minimum viable context — product goal, target users, platform, existing assets (none, for a true
idea), and design-system status — and packages it as `project-context`. Nothing downstream
re-classifies this. If you later mention something that sounds like an existing product, that's a
`project-context` update, not a private decision `product-manager` or `ui-designer` gets to make
on their own.

## Why business-analyst, design-intelligence-analyzer, and technology-advisor run before product-manager

It's tempting to think of `product-manager` as the place a product "starts." In `new-product`, it
deliberately doesn't. The execution order is:

```
project-intake → business-analyst → design-intelligence-analyzer (+ technology-advisor, parallel) → product-manager → ...
```

`product-manager` is required to receive `business-analysis` before it can run at all — it's a
required input, not optional context (`skills/product-manager/COLLABORATION_RULES.md`). The
reasoning: a `prd` built directly from a raw idea, with no problem analysis behind it, is just a
restatement of the idea with headings. `business-analyst` first does the work of turning "here's
my idea" into problem analysis, business goals, stakeholders, risks, and opportunities
(`business-analysis`). That becomes the strategic base `product-manager` extracts drivers from —
every feature in the eventual `prd` has to trace back to at least one of those drivers
(`skills/product-manager/WORKFLOW.md`, step 7).

`design-intelligence-analyzer` runs in **Foundation Creation** mode for an `idea` project type
(there's no design system yet to audit or recover), and `technology-advisor` runs alongside it
when technology context is missing from `project-context` — the two run in parallel because
neither depends on the other's output. Both feed `product-manager` and, later, `ui-designer`
independently. The reason `design-intelligence-analyzer` runs this early, before `product-manager`
even drafts the `prd`, is so that platform constraints and design-system realities are on the
table as feasibility input to staging — not discovered after `ui-designer` is already three steps
into building on assumptions `product-manager` never saw.

## What "grounded, not invented" foundation creation means

This is Constitution Principle 7 in practice: no AI-generated decision — a design token, a
component choice, a prioritization call — is allowed to exist without a traceable source. For
Foundation Creation mode specifically, `design-intelligence-analyzer` is only allowed to derive
token starting points and component philosophy from a fixed set of grounding sources:
`business-analysis` (goals, audience, brand posture), UX context and target users, platform
signal, the relevant `knowledge/industries` pattern set, and the `knowledge/accessibility`
baseline. Every decision in the resulting `design-intelligence-report` has to cite which of these
drove it. In its internal review loop, the skill explicitly cross-checks every Foundation Creation
decision against that grounding-source list — anything without a cited source gets removed before
the artifact is emitted (`skills/design-intelligence-analyzer/WORKFLOW.md`, steps 4–5).

That discipline carries downstream: `ui-designer` later treats the approved Foundation Strategy as
the *only* vocabulary available when building `ui-specification` — it doesn't introduce
parallel tokens or components of its own invention (`skills/ui-designer/WORKFLOW.md`, step 2).
Nothing about your product's visual identity gets decided on taste; it gets decided on cited
evidence, or it gets flagged as a gap for a human to resolve.

## What happens next

Once `business-analysis`, `design-intelligence-report`, and (if applicable)
`technology-recommendation` exist, `product-manager` produces the `prd`, staged across MVP 1–4
(see [Using MVPs](./using-mvps.md)) — the first of three human approval gates. From there
`ux-researcher`, `ux-architect`, and `ui-designer` proceed in sequence, each gated by human
approval, through to the populated Figma Hand-Off package. See
[Using Human Approval](./using-human-approval.md) for how those gates work and
`architecture/artifact-flow.md` for the full artifact graph.

## What to watch for

- If you supply almost no context (no target users, no platform preference), `business-analysis`
  and the Foundation Creation grounding chain will have less to work with — expect more open
  questions surfaced at the `prd` approval gate rather than confident-sounding assumptions filled
  in silently. That's the system working as intended, not a bug.
- Don't skip straight to describing screens or components. `new-product` is structured so visual
  decisions come last, after strategy and design intelligence — front-loading UI detail into your
  initial request doesn't skip steps, it just gets captured as raw input for `project-intake` and
  re-surfaces later at the right stage.
- If your "idea" actually already has an existing product or design system behind it, say so
  explicitly — routing it through `new-product` instead of `existing-product` means
  `design-intelligence-analyzer` runs Foundation Creation instead of Audit/Recovery, which
  violates Constitution Principle 6 (existing systems must be reused, not replaced) and produces a
  parallel design foundation nobody asked for.
