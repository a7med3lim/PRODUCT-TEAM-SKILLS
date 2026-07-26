# Collaboration Rules — project-intake

## Upstream Inputs

- **`orchestrator`** — the only source of invocation. Supplies `task-assignment` containing the
  raw user request and any attachments. `project-intake` never receives input directly from a
  human or from any other skill.

## Downstream Consumers

- **`orchestrator`** — reads `project-context` to build `workflow-plan` and decide which skills
  to invoke (e.g., skip `design-intelligence-analyzer` if Design System Status is clearly "none"
  and the project type doesn't require it; skip `technology-advisor` if the requester already
  specified a stack — though that determination is `orchestrator`'s, not `project-intake`'s).
- **`business-analyst`** — consumes Product Goal, Users, and raw-request notes to build
  `business-analysis`.
- **`design-intelligence-analyzer`** — consumes `project_type` and Design System Status to select
  its operating mode (audit / recovery / foundation-creation / strategy).
- **`technology-advisor`** — consumes Platform and Existing Assets to scope its recommendation.
- **`product-manager`** — consumes the full `project-context` (plus `business-analysis`,
  `design-intelligence-report`, `technology-recommendation` as available) to author `prd`.
- **`ux-researcher`**, **`ux-architect`**, **`ui-designer`** — consume `project_type`, Users, and
  Platform transitively via `prd` and other upstream artifacts; they do not re-derive
  classification themselves.
- **`project-lifecycle-manager`** — uses `project-context` as the baseline record against which
  later `change-request`s are diffed.

## Conflict Handling

- `project-intake` never invokes another skill directly — all input arrives from, and all output
  returns to, `orchestrator` (spec §6).
- If a downstream skill (e.g., `business-analyst` or `product-manager`) believes the `project_type`
  or another `project-context` field is wrong, it must **not** silently override or reinterpret
  it. It raises a conflict to `orchestrator`, which may loop back to `project-intake` for
  re-classification (see `DECISION_RULES.md` escalation triggers) with the disputing skill's
  reasoning attached as additional input.
- `project-intake` re-evaluates in light of the new information but retains sole authority over
  the final classification; if it reaffirms its original call, `orchestrator` mediates further
  (e.g., escalates to human) rather than letting the downstream skill's opinion silently win.

## Human-in-the-Loop Touchpoints

- `project-intake` itself does not interact with the human requester directly — `orchestrator`
  owns that channel.
- `project-intake` signals when human input is needed by: setting `status: "draft"`, keeping
  `open_questions` non-empty, or setting classification `confidence: "low"`. `orchestrator` is
  responsible for deciding whether to route these back to the human before proceeding.
- `project-context` is one of the artifacts subject to `orchestrator`'s human approval gates
  (spec §6: gates occur after `prd`, after `ux-decision-record`, after `ui-specification` at
  minimum) — `orchestrator` may additionally choose to gate on `project-context` itself when
  confidence is low, but that decision belongs to `orchestrator`, not to this skill.
