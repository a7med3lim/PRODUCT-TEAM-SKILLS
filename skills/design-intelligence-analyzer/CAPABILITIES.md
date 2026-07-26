# Capabilities — design-intelligence-analyzer

## Functional capabilities

### Mode selection
- Reads `project-context.project_type` and deterministically maps it to one of four modes
  (see DECISION_RULES.md for the exact mapping and tie-break rules).
- Detects when Strategy Mode should run alongside another mode (platform/UI-library/design
  approach undecided regardless of which of the other three modes applies).

### Design System Audit
- Inventories Components (name, variants, states, usage frequency where evidence allows).
- Inventories Tokens (color, typography, spacing, radius, elevation, motion) and their naming
  scheme.
- Inventories Variables (theme-level, mode-level e.g. light/dark, brand-level).
- Inventories Patterns (composite/reusable UI patterns built from components).
- Inventories Libraries (the design/component libraries in use, e.g. a named system or package).
- Scores maturity/consistency and lists concrete gaps.

### Design System Recovery
- Surveys Existing Screens (as described/supplied, not visually rendered by this skill) to
  extract Repeated Components — UI elements recurring across screens without formal documentation.
- Catalogs Inconsistency — same-purpose elements implemented differently across screens.
- Synthesizes a best-effort implicit system: proposed component names, approximate token values,
  and a consolidation recommendation list.

### Design Foundation Creation
- Cross-references `business-analysis`, UX context, platform, `knowledge/industries`, and
  `knowledge/accessibility` to derive a grounded starting token set, component philosophy, and
  visual direction rationale.
- Flags any grounding-source conflict explicitly rather than picking a side.
- Never fabricates a token value or component without citing which grounding source drove it.

### Design Strategy Mode
- Recommends Platform (web / native / hybrid / multi-platform) from a design-experience
  standpoint.
- Recommends a UI Library (e.g., an established component library) appropriate to platform,
  industry, and accessibility needs.
- States an overall Design Approach (e.g., utility-first, brand-led, accessibility-first,
  content-density profile) with rationale.
- Coordinates with (does not override) `technology-advisor`'s `technology-recommendation`.

### Artifact production
- Emits `design-intelligence-report.md` and `design-intelligence-report.json` with identical
  content, per the universal Artifact Rule (§5 of the shared spec).
- Self-validates output against `OUTPUT_SCHEMA.json` before emission.

## Known limitations

- Cannot visually inspect rendered UI, Figma files, or live products directly — depends on
  structured input (screenshots' descriptions, component lists, screen inventories) supplied via
  `task-assignment`/`project-context`. If evidence is insufficient, it reports lower confidence
  rather than inventing detail.
- Does not make the final platform/tech-stack decision — only recommends from the design angle;
  `product-manager` and `ui-designer` hold final acceptance authority for cross-cutting decisions,
  recorded via `project-lifecycle-manager`.
- Cannot resolve conflicting grounding sources on its own authority — must escalate to
  `orchestrator`.
- Does not retain design-system knowledge across unrelated projects (see MEMORY_RULES.md) — every
  audit/recovery/foundation is derived fresh from the current project's evidence.
