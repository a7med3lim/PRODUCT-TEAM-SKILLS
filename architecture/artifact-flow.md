# Artifact Flow

How artifacts move through the system. Full catalog: `artifacts/registry/artifact-registry.md`.

## Flow Diagram (full pipeline)

```
raw request
   ↓
project-context ─────────────────────────────────────────────┐
   ↓                                                          │
business-analysis                                             │
   ↓                          ↘                                │
design-intelligence-report   technology-recommendation          │ (all three feed product-manager)
   ↓                          ↙                                │
prd  ◄─────────────────────────────────────────────────────────┘
   ↓
ux-research-package
   ↓
ux-decision-record ◄── design-intelligence-report (constraints)
   ↓
ui-specification ◄── design-intelligence-report + technology-recommendation
   ↓
figma-hand-off-package
```

Every downward arrow is mediated by `orchestrator` (`task-assignment`); every artifact is a
`.md`+`.json` pair per `PROJECT_CONSTITUTION.md` principle 3.

## Handoff Discipline

- A skill only reads an artifact once it has been assigned via `task-assignment` — it does not
  reach into another skill's folder or infer an artifact exists.
- A skill that finds an upstream artifact insufficient (missing field, contradictory content)
  raises a conflict to `orchestrator` rather than filling the gap itself. `orchestrator` either
  loops back to the producing skill or escalates to human.
- Numbered artifacts (`change-request-<n>`, `decision-record-<n>`) are append-only; superseding
  writes a new artifact, it does not edit history in place.
- Non-numbered artifacts (`project-context`, `prd`, `ux-decision-record`, `ui-specification`, …)
  version via `status` (`draft` → `in_review` → `approved` → `superseded`), tracked by
  `project-lifecycle-manager`.

## Feedback Loops

The one designed feedback loop in the system: `ux-researcher` may surface a finding that should
change `prd` scope. It does not edit `prd` — it records the finding in
`ux-research-package.prd_feedback` and routes it through `orchestrator`, which decides whether to
loop back to `product-manager` for a revision or defer it to a later MVP stage via
`project-lifecycle-manager`.

## Grounding Chains (no artifact is invented from nothing)

- `design-intelligence-report` (foundation-creation mode) is grounded in `business-analysis`,
  UX context, platform, `knowledge/industries`, and `knowledge/accessibility` — never invented
  ad hoc (`PROJECT_CONSTITUTION.md` principle 7).
- `ui-specification` design tokens and component mappings are always traceable to
  `design-intelligence-report` via a `source` field — never invented by `ui-designer` directly.
- `technology-recommendation` always carries Reason/Alternative/Trade-offs, so its acceptance or
  rejection by `product-manager`/`ui-designer` is itself a traceable decision, recorded as a
  `decision-record`.
