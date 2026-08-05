# Capabilities — design-system-engineer

## Functional capabilities
- Engineer a tiered Token Architecture (primitive/semantic/component-level) with a naming
  convention and multi-brand/multi-theme/multi-platform structuring.
- Engineer a Component Architecture: composition patterns, variant/state modeling, naming, and
  versioning policy for component families.
- Engineer a Variable Architecture exposing tokens across target platforms.
- Produce an Implementation Mapping onto Style Dictionary, Storybook, and Figma Variables,
  consistent with an already-accepted `technology-recommendation`.
- Produce Design System Governance policy (contribution/versioning/deprecation) for the system
  itself.
- Produce an Engineering Guide (adoption) and, when relevant, a Migration Guide (advisory scope
  only).
- Emit `design-system-specification.md`/`.json` as a content-identical pair.

## Known limitations
- Cannot originate the determination that a design system needs building/recovering/extending —
  that is `design-intelligence-analyzer`'s Strategy; this skill engineers what that Strategy
  already calls for.
- Cannot decide a screen's visual direction or which token/component it uses — that remains
  `ui-designer`'s.
- Cannot recommend or choose a frontend framework/UI library — `implementation_mapping` assumes
  whatever stack `technology-advisor`/`product-manager` already accepted.
- Cannot execute a migration, generate working Style Dictionary/Storybook config files, or push to
  a live design tool — produces the engineering guide/mapping only, the same "external build step"
  boundary drawn around `ui-designer`'s Figma execution.
- Cannot verify the architecture against a live component library — grounded only in supplied
  `design-intelligence-report`/`existing-project-analysis`/`ui-specification` content.
