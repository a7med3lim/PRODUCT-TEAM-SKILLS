# Review Criteria — ui-designer

Criteria `orchestrator` (and any human reviewer at the third approval gate) applies to an emitted
`ui-specification` before advancing it to `approved`.

## Traceability

- Every `design_tokens` entry has a non-empty `source` pointing into `design-intelligence-report`.
- Every `component_mapping` entry has `source` set to `existing-system` or `foundation-strategy`,
  matching `design-intelligence-report.mode`.
- Every `screen_specs` entry's `screen_id` exists in `ux-decision-record.screen_inventory`.
- `visual_direction.source` points to a specific `design-intelligence-report` element, not a
  generic restatement.

## System Fidelity

- If `mode == "audit"`: no `component_mapping` or `design_tokens` entries invent a component or
  token absent from the existing system's audited inventory.
- If `mode == "foundation-creation"`: no component/token falls outside the approved Foundation
  Strategy; any gap is flagged via `component_mapping[].gap: true`, not silently filled in.

## Completeness

- Every screen in `ux-decision-record.screen_inventory` has a corresponding `screen_specs` entry.
- Every component referenced in `component_mapping` or `screen_specs.component_instances` has a
  matching `ui_rules` entry covering its states, responsive behavior, and accessibility
  requirements.
- `design_tokens` covers at minimum `color`, `spacing`, `typography` (required by
  `OUTPUT_SCHEMA.json`).

## UX Rule Compliance

- `ui_rules` do not contradict `ux-decision-record.ux_rules` (e.g. an error-handling rule here
  must not override a global error-handling rule from `ux-architect` without an explicit,
  recorded conflict resolution via `orchestrator`).

## Accessibility

- Every `ui_rules[].accessibility.requirements` entry is non-empty and cites a `source` (e.g.
  `knowledge/accessibility` reference propagated through `design-intelligence-report`).

## Readability (Markdown Projection)

- `ui-specification.md` is reviewable by a non-technical stakeholder: token tables and component
  mappings render as tables, not raw JSON dumps.

## Rejection Triggers

Any of the following sends the artifact back to `ui-designer` via `orchestrator`, not a silent
autofix: an untraceable token/component, a system-fidelity violation, a missing screen spec, a
missing `ui_rules` entry for a referenced component, or an unresolved UX-rule contradiction.
