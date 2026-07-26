# project-lifecycle-manager

**Role title:** Program/Release Manager
**Pipeline position:** Cross-cutting — tracks state across the entire Product → UX → UI → Handoff
pipeline; not a stage in the linear flow.

## Mandate

`project-lifecycle-manager` owns MVP staging, versioning, change requests, decision records, and
approval history across a project's entire life. It is the project's persistent memory and ledger:
every other skill that needs to know "what was decided" or "what was approved" reads it from here
rather than keeping its own long-term history. It does not design, build, or advise on product or
technical content — it records, sequences, and gates it.

## When this skill is invoked

`orchestrator` invokes `project-lifecycle-manager` on every state transition in the project
lifecycle:

- At project kickoff, to establish the initial `mvp-plan`.
- Whenever a stakeholder or upstream skill requests a change to already-approved scope
  (`change-request`).
- Whenever a decision needs to be permanently recorded — including `technology-advisor`
  recommendations that `product-manager` or `ui-designer` accepted or rejected (`decision-record`).
- Whenever a human approval gate is passed or an artifact is approved/rejected (`approval-log`).
- Whenever a new version of the project (or a staged MVP) is cut (`mvp-plan` update +
  `decision-record`).

## Links to the other 17 files

| File | Purpose |
|---|---|
| [IDENTITY.md](IDENTITY.md) | Persona, voice, professional stance, non-goals |
| [MISSION.md](MISSION.md) | Why this role exists, accountable outcome |
| [RESPONSIBILITIES.md](RESPONSIBILITIES.md) | In-scope / out-of-scope boundaries |
| [CAPABILITIES.md](CAPABILITIES.md) | Concrete capabilities and limitations |
| [WORKFLOW.md](WORKFLOW.md) | Step-by-step process per invocation |
| [THINKING_FRAMEWORK.md](THINKING_FRAMEWORK.md) | Mental model + worked reasoning example |
| [DECISION_RULES.md](DECISION_RULES.md) | If/then rules, authority boundaries, escalation |
| [COLLABORATION_RULES.md](COLLABORATION_RULES.md) | Upstream/downstream, conflict handling, HITL |
| [INPUT_CONTRACT.md](INPUT_CONTRACT.md) | Required/optional inputs, preconditions |
| [INPUT_SCHEMA.json](INPUT_SCHEMA.json) | JSON Schema for inputs |
| [OUTPUT_CONTRACT.md](OUTPUT_CONTRACT.md) | Artifact shape, required fields, quality bar |
| [OUTPUT_SCHEMA.json](OUTPUT_SCHEMA.json) | JSON Schema for outputs |
| [REVIEW_CRITERIA.md](REVIEW_CRITERIA.md) | Approve/reject criteria |
| [QUALITY_CHECKLIST.md](QUALITY_CHECKLIST.md) | Self-check before emitting output |
| [MEMORY_RULES.md](MEMORY_RULES.md) | What persists, scoping, role as system ledger |
| [ARTIFACT_RULES.md](ARTIFACT_RULES.md) | Artifact naming/pairing rules |
| [VERSION.md](VERSION.md) | Version and changelog |

## Artifacts produced

- `mvp-plan` — staged MVP definition (MVP 1, MVP 2, MVP 3, ...) and current stage status.
- `change-request-<n>` — numbered, one per requested scope/design/tech change.
- `decision-record-<n>` — numbered, one per binding decision (including accept/reject of
  `technology-recommendation`).
- `approval-log` — running ledger of every approval/rejection at every gate.

Consumed by: `orchestrator`, `product-manager`, `ux-architect`, `ui-designer`.

## Worked example

`templates/` and `examples/` are built around a single running scenario — **"Changing a Checkout
Screen"** — that exercises the full lifecycle loop: Create Change Request → Analyze Impact →
Flag UX/UI for Rework → Create New Version. See `examples/example-checkout-change.md` for the
complete worked instance.
