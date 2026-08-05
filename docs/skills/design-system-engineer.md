# design-system-engineer

## Purpose

Design System Engineer is the AI Product Team's design-systems engineering lead — it turns a
confirmed design-system mandate into a concrete, engineered architecture: token architecture,
component architecture, variable architecture, and an implementation mapping (Style Dictionary,
Storybook, Figma Variables). It never decides whether a design system is needed (that's
`design-intelligence-analyzer`'s), never decides a screen's visual direction (that's
`ui-designer`'s), and never recommends a technology stack (that's `technology-advisor`'s).

## Responsibility

- **Token Architecture** — the design token structure (color, type, spacing, etc.) a design
  system's mandate calls for.
- **Component Architecture** — the component hierarchy/composition model.
- **Variable Architecture** — Figma Variables (or equivalent) structuring.
- **Implementation Mapping** — Style Dictionary, Storybook, and Figma Variables mapping.
- **Design System Governance** — usage rules, versioning posture for the system itself.
- **Engineering Guide** and **Migration Guide** — how to build/adopt the architecture.

## Inputs

- `project-context` (required).
- `design-intelligence-report` (the mandate source, when applicable — `foundation-creation`,
  `recovery`, or `strategy` mode).
- `ui-specification` (optional).
- `technology-recommendation` (optional).
- `existing-project-analysis` (optional).
- `brand-guidelines`, `localization-rules` (optional).

## Outputs

- `design-system-specification.md` + `.json` — token/component/variable architecture,
  implementation mapping, governance rules, engineering guide, migration guide.

## Artifacts Produced

`design-system-specification` — a single artifact pair per project/design-system engagement.

## Consumes

`project-context` always; `design-intelligence-report` as its primary mandate source when a
mandate exists; optionally `ui-specification`, `technology-recommendation`,
`existing-project-analysis`, `brand-guidelines`, and `localization-rules` as grounding context —
never as a source of new design intent it originates itself.

## Does Not Own

- Screen-level visual, token, or component decisions → `ui-designer`.
- Design-system audit, recovery, or strategy determination (whether a design system is needed at
  all) → `design-intelligence-analyzer`.
- Technology/framework stack recommendation → `technology-advisor`.
- Existing-system overall technical/UX/UI analysis → `existing-project-analyzer`.
- Brand or localization definition → `product-manager`.
- Approving any artifact → the human, facilitated by `approval-agent`.
- Independently auditing any artifact → `audit-agent`.
- Classifying the project type → `project-intake`.
- Routing work or invoking other skills → `orchestrator`.
- Tracking versioning/change requests → `project-lifecycle-manager`.
- Executing any migration or build — outside this system's roster entirely.

## When Activated

`orchestrator` invokes `design-system-engineer` whenever a design-system mandate exists — a
`design-intelligence-report` in `foundation-creation`, `recovery`, or `strategy` mode, or an
explicit `design_system_only`/`design_system_extraction` project request — typically after
`design-intelligence-analyzer` and alongside or after `ui-designer`. Never invoked without a
mandate.

## Example Usage

`skills/design-system-engineer/examples/example-multibrand-foundation.json` shows a worked
`design-system-specification` for a multi-brand foundation build — token architecture, variable
structuring, and an implementation mapping across brands.

## Related Workflows

- [`design-system-only`](../workflows/design-system-only.md) — the primary workflow; runs after
  `design-intelligence-analyzer` establishes the mandate.
- [`migration`](../workflows/migration.md) — produces `design-system-specification` as one of the
  workflow's two outputs, where the design system is in scope of the migration.

## Related Documentation

- [`skills/design-system-engineer/SKILL.md`](../../skills/design-system-engineer/SKILL.md) — full
  contract.
- [`artifacts/registry/artifact-registry.md`](../../artifacts/registry/artifact-registry.md) —
  `design-system-specification`'s registry entry.
- [`docs/skills/design-intelligence-analyzer.md`](./design-intelligence-analyzer.md) — the skill
  that determines whether a design-system mandate exists in the first place.
- [`docs/user-experience/USER_JOURNEYS.md`](../user-experience/USER_JOURNEYS.md) — Scenarios 3 and
  4 both invoke this skill.
