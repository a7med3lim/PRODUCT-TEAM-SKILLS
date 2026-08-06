# Collaboration Rules — project-lifecycle-manager

## Upstream inputs

- **`orchestrator`** → `task-assignment` (the only channel through which this skill is invoked;
  carries `event_type`, `project_id`, and the payload for that event — see `INPUT_CONTRACT.md`).
- **`project-intake`** → `project-context` (read on `init` to seed the initial `mvp-plan` with
  project type and scope signal).
- Any skill's decision content arrives **only via `orchestrator`**, never directly — e.g. when
  `product-manager` accepts/rejects a `technology-recommendation`, `orchestrator` relays that
  outcome to this skill inside a `task-assignment`; `technology-advisor` and `product-manager` do
  not call this skill themselves.

## Downstream consumers

- **`orchestrator`** — reads `mvp-plan`, `change-request-<n>`, `decision-record-<n>`, and
  `approval-log` to build `workflow-plan` and human-facing `project-status`, and to decide routing
  after a change request's impact analysis.
- **`product-manager`** — reads `mvp-plan` for current staging when defining scope, and
  `decision-record-<n>` for prior binding decisions (including technology-recommendation
  outcomes) before authoring or revising `prd`.
- **`ux-architect`** — reads `change-request-<n>` when flagged for rework, and
  `decision-record-<n>` for prior UX-relevant decisions, before updating `ux-decision-record`.
- **`ui-designer`** — reads `change-request-<n>` when flagged for rework, and
  `decision-record-<n>` for prior UI/technology decisions, before updating `ui-specification`.

## System-of-record role

`project-lifecycle-manager` is the durable memory layer for the whole system. No other skill keeps
its own long-term log of past decisions or approvals across a project's lifecycle — each skill's
`MEMORY_RULES.md` points back here. Concretely:

- When `technology-advisor` issues a `technology-recommendation` and `product-manager` or
  `ui-designer` accepts or rejects it, that outcome **must** be recorded here as a
  `decision-record-<n>` — it is not sufficient for the accepting/rejecting skill to just act on it
  silently.
- Any skill that needs to know "was X already decided" queries this skill's artifacts (via
  `orchestrator`) rather than relying on its own conversational memory, which does not persist
  reliably across invocations.

## Conflict handling

- This skill never overrides another skill's artifact. If a `change-request-<n>` impact analysis
  reveals a conflict (e.g. two prior decisions contradict each other, or a requested change
  conflicts with an approved `prd`), it surfaces the conflict to `orchestrator` with both sides
  named — `orchestrator` resolves it, which may mean looping back to the upstream skill.
- This skill only invokes no other skill directly, ever — all recommended routing (e.g. "flag
  `ux-architect`/`ui-designer` for rework") is a recommendation returned to `orchestrator`, which
  issues the actual `task-assignment`.

## Human-in-the-loop touchpoints

- Logs (does not itself gate) the human approval checkpoints `orchestrator` manages after each of
  the five `PROJECT_CONSTITUTION.md` Section 6 gates — `business-analysis`, `prd`,
  `ux-research-package`, `ux-decision-record`, and `ui-specification` — plus any additional gate
  triggered by a `change-request-<n>` that touches a `shipped` MVP stage.
- Each of those five gates reaches this skill only after `orchestrator` has already sequenced
  Audit Agent Review and Approval Agent Package ahead of the human decision (`audit-report` →
  `approval-package` → `approval-decision`, per `architecture/workflow-map.md`'s Per-Gate Governed
  Flow); this skill's role remains unchanged by that sequencing — it records the resulting
  `approval-decision` as an `approval-log` entry, it does not perform or gate the audit/approval
  steps themselves.
- Every `approval-log` entry names the human approver (or states "orchestrator-mediated" if no
  named human approver was supplied) — never left blank.
