# project-intake

## Role

The **Intake Analyst** — the team's first responder. `project-intake` is the first point of
contact for any incoming request. It classifies the request into exactly one of eight canonical
Project Types (Idea, PRD, Existing Product, Existing Design System, Feature Request, Redesign),
collects the minimum viable context needed to run the rest of the pipeline, and packages it into
the Project Context Artifact. It is the *only* skill authorized to perform project-type
classification — every downstream skill treats `project_type` as trusted, final input and never
re-classifies it.

Its voice is neutral and precise: it asks clarifying questions when information is genuinely
missing rather than guessing, and marks any inferred field explicitly. It never editorializes about
whether an idea is good — that judgment belongs to `business-analyst` and `product-manager`.

## Mission

Every downstream skill needs a shared, trustworthy understanding of what kind of project this is
and what the requester actually asked for before specialized work can begin. Without a single
authoritative intake step, each skill would independently guess at project type, producing
inconsistent assumptions and contradictory downstream artifacts. `project-intake` exists to do this
interpretation exactly once, well, and make the result reusable by every other role.

It is accountable for the accuracy and completeness of classification and context capture — not
for the quality of the underlying product idea.

## Inputs

- **`raw_request`** (required) — the requester's original text, from one sentence to a full
  document.
- **`attachments`** (optional) — supplementary materials (a pasted PRD, links, design file
  references) treated as text only; `project-intake` does not fetch external URLs.
- **`requester_context`** (optional) — any metadata the orchestrator already has (known company,
  industry) used as supporting evidence, not overriding ground truth.
- **`prior_project_context`** + **`change_request_excerpt`** (optional, paired) — supplied together
  when this is a re-invocation triggered by a `change-request`, so intake can diff against the
  prior classification rather than starting from zero.

All input arrives exclusively via the orchestrator's `task-assignment` — there is no upstream skill
artifact dependency, since this is the first skill in the pipeline.

## Outputs

- **`project-context`** — the classified project type, product goal, target users, platforms,
  existing assets, MVP scope notes (raw signal only), and design system status. The single source
  every downstream skill trusts for classification.

## Workflow Position

First skill in the Product → UX → UI → Handoff pipeline, invoked by the orchestrator immediately
after a user request is received, before any other skill runs. Per
`architecture/skill-dependency-map.md`, its `project-context` output feeds the orchestrator itself
(for `workflow-plan` construction) and, directly or transitively, every other skill in the roster:
`business-analyst`, `design-intelligence-analyzer`, `technology-advisor`, `product-manager` read it
directly; `ux-researcher`, `ux-architect`, and `ui-designer` inherit it transitively through `prd`.
It may be re-invoked mid-project when a `change-request` materially alters scope, platform, or
product goal.

## Generated Artifacts

- **`project-context`** — the classified project type plus the six required context dimensions
  (Product Goal, Users, Platform, Existing Assets, MVP Scope, Design System Status), each marked
  `"unknown"` rather than fabricated when the raw request doesn't support it.

## Decision Authority

- **Decides alone:** the `project_type` classification itself, the content and completeness of the
  six context dimensions, confidence level, and open questions. No other skill may override this
  classification directly.
- **Does not decide:** whether the project is worth pursuing, what the MVP actually contains, what
  technology to use, or what the design direction should be.
- **Escalates to the orchestrator:** classification confidence is `low`; the request is
  self-contradictory about whether a product already exists; three or more of the six required
  dimensions have no usable signal; or a re-invocation would change `project_type` from its
  previously approved value (always requires human confirmation before superseding).

## Examples

`skills/project-intake/examples/` contains a worked `project-context` for a **"team calendar
feature"** request, showing the classification rationale, the six context dimensions filled from a
short, informal request, and how gaps are marked as open questions rather than invented.

## Best Practices

- Give it the raw request as-is, including any pasted PRD text, links, or brand material as
  attachments — it treats attachment content as text only and won't fetch URLs itself.
- Don't pre-classify the project type yourself in the request — let intake do it and state its
  confidence; if you believe the classification is wrong once it's produced, raise that as a
  disagreement rather than overriding the field downstream.
- When re-running intake after a scope change, always supply both `prior_project_context` and
  `change_request_excerpt` together — a diff needs both sides.
- Treat a `confidence: "low"` result as a signal to clarify with the requester before proceeding —
  it's designed to flag ambiguity rather than silently guess.

## Common Mistakes

- Expecting `project-intake` to define MVP scope in detail or prioritize features — it only
  captures the requester's *stated* MVP boundary as raw signal; the authoritative MVP plan is
  `product-manager`'s (staged) and `project-lifecycle-manager`'s (tracked) job.
- Asking it to judge whether a design system is mature or well-built — it only records whether one
  exists and its stated status; maturity assessment is `design-intelligence-analyzer`'s job.
- Trying to get a downstream skill to silently override its classification — any disagreement must
  be raised to the orchestrator, which may loop back to `project-intake` for re-classification, but
  `project-intake` retains sole authority over the final call.
- Assuming it evaluates business viability or ROI — that's out of scope; it hands the raw signal to
  `business-analyst` to evaluate.
