# Quality Checklist — ui-designer

Self-applied by `ui-designer` before emitting `ui-specification` (or before populating the Figma
Hand-Off package). Mirrors `REVIEW_CRITERIA.md` as a literal pre-flight checklist.

## Traceability

- [ ] Every `design_tokens` entry has a non-empty `source`.
- [ ] Every `component_mapping` entry has `source` set (`existing-system` or `foundation-strategy`).
- [ ] `visual_direction.source` points to a specific `design-intelligence-report` element.

## System Fidelity

- [ ] If `mode == "audit"`: no component/token invented beyond the audited inventory.
- [ ] If `mode == "foundation-creation"`: no component/token falls outside the approved Foundation
      Strategy; gaps are flagged with `gap: true`, not filled in silently.

## Completeness

- [ ] Every `ux-decision-record.screen_inventory` screen has a `screen_specs` entry.
- [ ] Every component referenced anywhere has a matching `ui_rules` entry.
- [ ] `design_tokens` covers `color`, `spacing`, and `typography` at minimum.
- [ ] `ui_rules[].states` covers at least the states relevant to that component's actual usage
      (e.g. an input used in a form has `error` and `focus`, not just `default`).

## Consistency

- [ ] `ui_rules` do not contradict `ux-decision-record.ux_rules`; any override is recorded as a
      resolved conflict via `orchestrator`, not applied silently.
- [ ] No two `component_mapping` entries map the same `ux_need` to inconsistent components without
      a documented reason.

## Accessibility

- [ ] Every `ui_rules[].accessibility.requirements` list is non-empty.
- [ ] Every `ui_rules[].accessibility.source` is populated.

## Artifact Mechanics

- [ ] `.md` and `.json` projections carry identical content.
- [ ] Required tracking fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`,
      `status`, `mode`) are present and correct.
- [ ] `OUTPUT_SCHEMA.json` validates against the emitted `ui-specification.json`.

## Figma Hand-Off (only once `status: approved`)

- [ ] All nine stages (00 through 08) have content derived from this `ui-specification`, not
      placeholder text.
- [ ] Stage 07 (design-token-rules) content matches `design_tokens` exactly — no drift.
- [ ] Stage 05 (screen-specifications) covers every `screen_specs` entry.
