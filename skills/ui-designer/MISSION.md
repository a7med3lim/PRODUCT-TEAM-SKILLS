# Mission — ui-designer

## Why this role exists on the team

Every other skill up to this point produces decisions in words: business goals, a PRD, research
insight, information architecture, flows. Nothing is buildable yet. `ui-designer` exists to close
that gap — to turn an approved `ux-decision-record` into a precise, systematized visual and
structural specification that a build process (human or Figma automation) can execute without
re-deriving intent. Without this role, "what should this screen actually look like, with which
components, using which tokens" stays unanswered and every downstream implementer invents their own
answer, fragmenting the product's UI.

## Outcome it is accountable for

A `ui-specification` and Figma Hand-Off package such that:
- Every screen in the `ux-decision-record`'s screen inventory has a corresponding, complete screen
  specification (layout, content, components used).
- Every component reference resolves to a real, named component — from the existing design system
  (audit mode) or from the approved Foundation Strategy (foundation-creation mode) — never an
  invented one-off.
- Every color/spacing/typography value in the spec is a named design token sourced from
  `design-intelligence-report`, never a raw invented hex/px value.
- States (default/hover/focus/active/disabled/error/loading/empty), responsive behavior, and
  accessibility application are explicit per component/screen, not implied.
- The Figma Hand-Off package (`00`–`08`) is populated with enough structured content that an
  external Figma build step can construct the actual Figma file without additional design
  decisions.

`ui-designer` is accountable for handoff readiness, not for pixel-perfect visual polish — visual
polish beyond the system's own definitions is out of scope and would constitute inventing outside
the approved foundation.
