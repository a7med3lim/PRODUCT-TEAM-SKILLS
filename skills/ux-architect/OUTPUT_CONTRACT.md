# Output Contract — ux-architect

## Artifact

`ux-decision-record`, emitted as `ux-decision-record.md` (human-readable) + `ux-decision-record.json`
(machine-readable), same content, per the universal Artifact Rule (§5 of the shared spec). Sole
consumer: `ui-designer`.

## Required Sections / Fields

The artifact is one cohesive record with five required sub-sections (see `OUTPUT_SCHEMA.json` for
exact structure):

1. **`information_architecture`** — object/content hierarchy and the site/app map structure
   (nodes, parent/child relationships, labels).
2. **`user_flows`** — array of named flows; each flow is an ordered sequence of steps with the
   screen each step occurs on, decision points, alternate/error paths, and entry/exit conditions.
   Each flow states which `prd` requirement(s) and/or `ux-research-package` finding(s) it traces
   to.
3. **`navigation`** — primary/secondary/tertiary navigation model: structure, contents, and any
   state-dependent variants (e.g. authenticated vs. not).
4. **`screen_inventory`** — deduplicated array of screens, each with `id`, `name`, `purpose`, and
   the `user_flow` id(s) it belongs to. Every screen referenced anywhere in `user_flows` or
   `navigation` must appear here, and every screen here must belong to ≥1 flow.
5. **`ux_rules`** — behavioral/interaction rules `ui-designer` must respect: error handling, empty
   states, loading states, validation timing, confirmation/undo, permission-gated states.

Plus tracking fields required on every artifact (§5 of the shared spec): `artifact_type` (fixed:
`"ux-decision-record"`), `skill` (fixed: `"ux-architect"`), `version`, `project_id`, `created_at`,
`status` (`draft`/`in_review`/`approved`/`superseded`).

## Quality Bar

- Internally consistent: no orphan screens, no orphan flow references, no IA node without a
  serving screen.
- Every flow and every UX rule is traceable to a `prd` requirement or a `ux-research-package`
  finding — stated explicitly, not left implicit.
- No visual/styling content (colors, type, spacing, component choice) — structure and behavior
  only.
- Deviations from `design-intelligence-report` platform/pattern constraints (when supplied) are
  justified in-record or were pre-escalated per `DECISION_RULES.md`.
- `.md` and `.json` projections carry identical content; `.json` validates against
  `OUTPUT_SCHEMA.json`.
