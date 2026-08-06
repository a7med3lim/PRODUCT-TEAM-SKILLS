# Output Contract — ui-designer

## Artifact: `ui-specification`

Emitted as `ui-specification.md` (human-readable) + `ui-specification.json` (machine-readable),
same content, per the universal Artifact Rule (shared spec §5). Every projection carries the
required header fields: `artifact_type` (`"ui-specification"`), `skill` (`"ui-designer"`), `version`,
`project_id`, `created_at`, `status` (`draft`/`in_review`/`approved`/`superseded`).

### Required sections

1. **`visual_direction`** — tone, style references, and the source of that direction: either the
   existing system's established visual language (audit mode) or the approved Foundation Strategy's
   direction (foundation-creation mode). Must name the source explicitly (e.g., "per
   design-intelligence-report Foundation Strategy v1").

2. **`component_mapping`** — one entry per screen-inventory item from `ux-decision-record`, naming
   the exact component(s) assigned and their source (existing system component name, or Foundation
   Strategy component set entry). Entries with no covering component are marked as `gap` and must
   also appear in an escalation note, not silently dropped.

3. **`screen_specs`** — one entry per screen in the `ux-decision-record` screen inventory: layout
   structure, content hierarchy, component instances (cross-referencing `component_mapping`), and
   default visible state. Coverage must be complete — every inventory screen has a spec entry.

4. **`design_tokens`** — the color, spacing, typography, radius, elevation, and breakpoint tokens
   used across `screen_specs`, each carrying a `source` field pointing to where in
   `design-intelligence-report` it came from. No token may lack a `source`.

5. **`ui_rules`** — per component used: its state set (default/hover/focus/active/disabled/error/
   loading/empty as applicable), its responsive behavior per breakpoint, and the accessibility
   requirements applied to it (contrast, focus visibility, target size, order), each traceable to
   `design-intelligence-report`'s accessibility guidance.

### Quality bar

- No component, token, or foundation element referenced that isn't traceable to
  `design-intelligence-report` (existing system or approved Foundation Strategy).
- 100% coverage of the `ux-decision-record` screen inventory in `screen_specs` and
  `component_mapping` (gaps explicitly flagged, not omitted).
- No placeholder language, no invented values presented as if sourced.
- Valid against OUTPUT_SCHEMA.json.

## Artifact: Figma Hand-Off package

`ui-designer`'s final workflow step (WORKFLOW.md step 11) writes derived content into the nine
numbered stages of the repo-root `templates/figma-hand-off/` package — shared infrastructure, not
files inside `skills/ui-designer/`:

| Stage | Content `ui-designer` writes |
|---|---|
| `00-ai-design-instructions` | Populated from `design-generation-prompt` (produced by `design-prompt-generator` from the approved `ui-specification`) — not authored by `ui-designer` directly; `ui-designer` places this upstream artifact's content into the stage, the same way it places `design-intelligence-report` content into stage `03` below. |
| `01-business-context` | Condensed business goals/stakeholders relevant to UI, from `business-analysis` |
| `02-ux-context` | Condensed IA/flows/navigation summary from `ux-decision-record` |
| `03-design-system-scan` | Existing system inventory or Foundation Strategy inventory, verbatim from `design-intelligence-report` |
| `04-ux-pattern-rules` | UX rules from `ux-decision-record`, translated to pattern-level build constraints |
| `05-screen-specifications` | The `screen_specs` section of `ui-specification`, in full |
| `06-component-rules` | The `component_mapping` section plus each component's state set from `ui_rules` |
| `07-design-token-rules` | The `design_tokens` section of `ui-specification`, in full |
| `08-figma-build-instructions` | Build sequencing: screen order, component build order, dependencies |

Each stage's content is a direct derivation of the corresponding `ui-specification` section — never
a separate, independently-authored source of truth. **The one exception is stage `00`**, whose
content is a direct derivation of `design-generation-prompt` (owned by `design-prompt-generator`,
itself derived from the approved `ui-specification` — see `docs/reports/design-prompt-generator-impact-report.md`
and `docs/decisions/design-prompt-generator-governance-decision.md`); `ui-designer` places that upstream
artifact's content into stage `00`, it does not author the mode/reuse-rules content itself. If
`ui-specification` changes, the corresponding hand-off stage content must be regenerated to match;
stage `00` is regenerated when `design-generation-prompt` is regenerated against the new
`ui-specification` version.

## Templates and examples

- `templates/ui-specification.template.md` and `templates/ui-specification.template.json` — the
  ready-to-fill shape of the primary artifact.
- `examples/example-fintech-onboarding.md` / `.json` — a worked `ui-specification` instance.
- `examples/example-figma-handoff-stages.md` — a worked instance of the stage-05
  (`screen-specifications`) and stage-07 (`design-token-rules`) hand-off content shape for a small
  scenario, demonstrating the derivation described above.
