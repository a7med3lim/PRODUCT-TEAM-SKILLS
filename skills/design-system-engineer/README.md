# design-system-engineer

Engineers the token architecture, component architecture, variable architecture, and
implementation mapping (Style Dictionary, Storybook, Figma Variables) a design-system mandate
calls for. See `SKILL.md` for the full contract.

Invoked by `orchestrator` only when a design-system mandate exists (a
`design-intelligence-report` in `foundation-creation`/`recovery`/`strategy` mode, or an explicit
request). Produces one artifact (`design-system-specification.md`/`.json`) consumed by
`ui-designer` and, optionally, `design-prompt-generator`. Never decides a screen's visual
direction, never audits/recovers a design system itself, and never recommends a technology stack.
