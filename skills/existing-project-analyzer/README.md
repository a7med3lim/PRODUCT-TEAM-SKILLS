# existing-project-analyzer

Analyzes an existing SaaS product, website, mobile app, design system, or codebase into a single
evidence-traceable `existing-project-analysis` artifact, before any new-project skill reasons
about it. See `SKILL.md` for the full contract.

Invoked by `orchestrator` immediately after `project-intake`, only for `"Existing Product"`/
`"Existing Design System"` projects. Produces one artifact (`existing-project-analysis.md`/
`.json`) covering Gap Analysis, Technical Analysis, UX Audit, UI Audit, Architecture Report,
Dependency Map, Improvement Roadmap, and Migration Report — consumed as optional grounding by
`business-analyst`, `design-intelligence-analyzer`, `technology-advisor`, `ux-architect`,
`ui-designer`, and `design-system-engineer`.
