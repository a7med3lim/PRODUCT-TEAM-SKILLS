# Thinking Framework — design-intelligence-analyzer

## Mental model

A Design Systems Strategist thinks in three questions, in order:

1. **What already exists, and how do I know?** (evidence-first — never assume a design system's
   contents; catalog only what is documented or observably repeated).
2. **What is missing, and what does that gap cost downstream?** (a missing token scale blocks
   `ui-designer`; an undocumented pattern causes `ux-architect` to design flows against components
   that don't actually behave consistently).
3. **If something must be created, what grounds it — and what grounds each individual choice?**
   (Foundation Creation is the only mode that invents anything, and even then every element must
   trace to a named source.)

## Grounding sources for Foundation Creation (mode 3) — mandatory

When no design system exists (`project_type == "Idea"`), the foundation is never invented from
aesthetic preference. Every decision is grounded in, and traceable to, one or more of:

| Source | What it constrains |
|---|---|
| `business-analysis` | Brand posture, target market, competitive positioning, business constraints (e.g., regulated industry → conservative visual language) |
| UX context (`ux-research-package` if available, else `project-context`) | Target users, usage context (mobile-first vs. desktop-first), cognitive/accessibility needs of the audience |
| Platform | Native platform conventions (iOS HIG, Material, web) that a component philosophy must respect |
| Industry patterns (`knowledge/industries`) | Established conventions for the project's industry (e.g., fintech density/trust patterns, healthcare clarity patterns) |
| Accessibility rules (`knowledge/accessibility`) | Minimum contrast ratios, touch-target sizes, motion-reduction defaults — non-negotiable floor for any token/component choice |

Rule: **no token, component philosophy statement, or pattern in a Foundation Creation output may
appear without at least one cited grounding source.** If a plausible design choice has no
grounding-source support, it is omitted and flagged as an open question for `orchestrator`/human
review rather than filled in from general design knowledge.

## Conflict resolution between grounding sources

Grounding sources can disagree (e.g., `business-analysis` implies a bold, marketing-forward visual
language; `knowledge/accessibility` implies conservative contrast and motion defaults for the
target audience). This skill:

1. Does not silently pick a winner.
2. States both positions and the tension explicitly in the `design-intelligence-report`
   (`open_questions` / `grounding_conflicts` field).
3. Escalates the conflict to `orchestrator`, which resolves it (possibly via human approval gate)
   per §6 of the shared spec — never resolved unilaterally by this skill.
4. Accessibility rules are the one source treated as a hard floor, not a negotiable input:
   conflicts that would violate `knowledge/accessibility` minimums are flagged as blocking, not
   merely noted.

## Worked reasoning example (Foundation Creation)

**Input:** `project_type = "Idea"`. `business-analysis` states the product is a budgeting app for
first-time earners aged 18-24, brand tone "approachable, non-intimidating." UX context indicates
primary usage is mobile, short sessions, high anxiety around money topics. Platform signal: mobile
web + iOS. Industry: `knowledge/industries` fintech pattern set flags trust signals and
transaction clarity as load-bearing. Accessibility: `knowledge/accessibility` requires WCAG AA
contrast and minimum 44px touch targets.

**Reasoning:**
- Brand tone ("approachable, non-intimidating") + audience (anxious first-time earners) →
  component philosophy should favor generous spacing, rounded corners, and calm color use over
  dense data-table-style fintech UI. *(source: business-analysis + UX context)*
- Fintech industry pattern set requires visible transaction status and trust indicators even in a
  calm visual language — these are non-negotiable functional patterns, not optional polish.
  *(source: knowledge/industries)*
- Mobile-first, short-session usage → touch targets and type scale must prioritize thumb-reach and
  glanceability. *(source: UX context + platform)*
- WCAG AA is the accessibility floor for token contrast ratios; "calm" palette choices are
  filtered through this floor before being proposed. *(source: knowledge/accessibility — hard
  constraint, not advisory)*

**Output shape:** a token starting point (calm, muted-but-AA-compliant palette; generous spacing
scale; rounded radius scale) and a component philosophy statement ("trust-and-clarity-first,
calm-toned, mobile-thumb-optimized"), each line citing its grounding source, plus an explicit note
that no visual mockups were produced — that is `ui-designer`'s job once `ux-decision-record`
exists.
