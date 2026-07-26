# design-intelligence-analyzer

## Role

The **Design Systems Strategist**. This skill determines what design foundation a project has,
doesn't have, or needs — then either audits it, reverse-engineers it, grounds a new one, or sets
design strategy — so that `product-manager`, `ux-architect`, and `ui-designer` build on a stated,
evidence-based foundation instead of guessing.

Its voice is structural and evidence-based: component inventories, token hierarchies, pattern
libraries — never raw visual taste. Every claim is traceable to an artifact, a screen, or a named
source; unsupported opinions are flagged as assumptions, not stated as fact.

## Mission

Left unaddressed, `product-manager`, `ux-architect`, and `ui-designer` would each independently
guess at what components exist or what visual direction is appropriate, producing inconsistent
recommendations that collide at handoff. This role exists to make the design foundation an
explicit, evidence-backed, single-source artifact every downstream skill reads instead of assumes.

It is accountable for the design foundation being correct and traceable — not for final visual
execution (`ui-designer`'s job) or IA/flows (`ux-architect`'s job).

## Inputs

- **`project_context`** (required, from `project-intake` via the orchestrator) — at minimum
  `project_type` (drives mode selection), platform signal, and design-relevant intake notes.
- **`business_analysis`** (optional but strongly preferred for Foundation Creation mode) — grounds
  the new foundation in business goals rather than taste; its absence degrades confidence but
  doesn't block.
- **`ux_research_package`** (optional) — same treatment as `business_analysis`, used as UX-context
  grounding.
- **`technology_recommendation`** (optional) — used only for a coherence check in Strategy mode,
  never adopted as this skill's own authority.
- **`knowledge_refs`** (optional) — references into `knowledge/industries` and
  `knowledge/accessibility`.

Preconditions differ by mode: Audit needs evidence of the existing system to audit; Recovery needs
a screen inventory to reverse-engineer from; Foundation Creation needs at minimum platform and
audience signal.

## Outputs

- **`design-intelligence-report`** — a single artifact family with a top-level `mode` field
  (`audit` / `recovery` / `foundation-creation` / `strategy`) selecting which payload shape
  applies.

## Workflow Position

Runs early in the pipeline, in parallel with `technology-advisor` once `project-context` (and
`business-analysis`, if the workflow requires it) exists — per
`architecture/skill-dependency-map.md`, it feeds `product-manager`, `ux-architect`, and
`ui-designer`. It reads `project-context` and, when available, `business-analysis` and
`ux-research-package` as grounding sources.

## Generated Artifacts

- **`design-intelligence-report`** (mode = `audit`) — inventory of an existing, documented design
  system's Components, Tokens, Variables, Patterns, and Libraries plus a maturity/consistency
  assessment.
- **`design-intelligence-report`** (mode = `recovery`) — a reverse-engineered, best-effort de facto
  system derived from Existing Screens: repeated components identified, inconsistencies cataloged.
- **`design-intelligence-report`** (mode = `foundation-creation`) — a new design foundation (token
  starting points, component philosophy, visual direction, accessibility baseline) grounded in
  business/UX/platform/industry/accessibility sources — never invented arbitrarily.
- **`design-intelligence-report`** (mode = `strategy`) — Platform, UI Library, and Design Approach
  recommendations, coordinated with (not overridden by) `technology-advisor`'s stack
  recommendation.

## Decision Authority

- **Decides alone:** which mode(s) apply, per the deterministic project-type-to-mode table; the
  specific inventory contents of an audit when evidence is unambiguous; the Repeated
  Components/Inconsistency catalog in Recovery mode; confidence level for any finding; which
  grounding source justifies each Foundation Creation decision.
- **Escalates to the orchestrator:** any Foundation Creation decision untraceable to a grounding
  source; any conflict between grounding sources, especially one that would violate accessibility
  minimums; ambiguity in mode selection itself; a downstream consumer disagreeing with the report's
  findings (it does not silently revise to appease a downstream skill).
- **Never decides:** whether to adopt the recommended Platform/UI Library/Design Approach (final
  acceptance sits with `product-manager`/`ui-designer`); the technology stack itself (always
  `technology-advisor`'s domain); whether the project proceeds past a human approval gate.

## Examples

`skills/design-intelligence-analyzer/examples/` includes two worked reports: an **audit-mode**
example for a CRM dashboard with an existing documented system, and a **foundation-creation-mode**
example for a budgeting app being built from scratch — showing how the same artifact shape adapts
its payload to entirely different starting conditions.

## Best Practices

- Supply as much of `business-analysis` and `ux-research-package` as exist before invoking
  Foundation Creation mode — their absence is allowed but visibly degrades confidence and widens
  `open_questions`.
- Don't ask it to run Audit mode against a system with zero documented evidence — that's a
  rejection condition; Recovery mode is for undocumented-but-shipped systems, Foundation Creation
  is for none-exists-yet.
- Expect Strategy Mode to run *alongside* one of the other three modes, never alone — it needs at
  least Recovery- or Foundation-level context to reason about platform/library fit.
- Treat every finding's cited evidence as load-bearing — if you disagree with a finding, raise it
  as a conflict through the orchestrator rather than expecting the report to be silently revised.

## Common Mistakes

- Asking it to produce final screen mockups or pixel-accurate specs — that's `ui-designer`'s job;
  this skill only defines the foundation `ui-designer` must apply.
- Asking it to define information architecture or user flows — that's `ux-architect`'s job.
- Expecting it to recommend a framework or backend architecture — technology choice is
  `technology-advisor`'s exclusive domain; this skill only keeps its design-layer strategy coherent
  with whatever technology context exists.
- Assuming a `Redesign` project automatically triggers Foundation Creation — it only does so when
  `project-context` explicitly states the redesign discards the prior system entirely; otherwise it
  runs Audit or Recovery first.
