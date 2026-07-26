# Workflow — project-lifecycle-manager

`project-lifecycle-manager` is invoked once per lifecycle event, always via `task-assignment` from
`orchestrator`. The event type (`init`, `change_request`, `decision`, `approval`,
`version_cut`) determines which branch below runs; steps 1–2 and 8–9 are common to all branches.

## 1. Receive and validate `task-assignment`

- Parse the `task-assignment` payload against `INPUT_SCHEMA.json`.
- Confirm `project_id` matches an existing project (or is a valid new project on `init`).
- Confirm `event_type` is one of: `init`, `change_request`, `decision`, `approval`, `version_cut`.
- If validation fails, reject back to `orchestrator` with the specific missing/invalid field —
  never guess or fabricate a value.

## 2. Load existing ledger state

- Read the project's current `mvp-plan`, latest `change-request-<n>`, `decision-record-<n>`, and
  `approval-log` (if any exist — absent on `init`).
- Determine the next free numeric suffix for `change-request-<n>` / `decision-record-<n>`.

## 3a. Branch: `init`

1. Read `project-context` (from `project-intake`) for project type and scope signal.
2. Draft the initial `mvp-plan` with at least MVP 1 defined; later stages may be stubbed as
   `planned` with scope TBD-by-product-manager (explicitly marked as such — not left implicit).
3. Set project version to `0.1.0`.

## 3b. Branch: `change_request`

1. Create `change-request-<n>` capturing: title, requester, description of the change, the
   artifact(s)/MVP stage it targets, and rationale.
2. **Analyze impact**: identify every downstream artifact and skill affected (e.g. a checkout
   screen change touches `ux-decision-record` and `ui-specification`); estimate rework scope;
   determine whether the current MVP stage's approval is invalidated.
3. Set `change-request-<n>.status = in_review` and route it to `orchestrator` with a recommended
   next action (e.g., "flag `ux-architect` and `ui-designer` for rework").
4. On receiving `orchestrator`'s resolution (approved/rejected), update
   `change-request-<n>.status` to `approved` or `rejected`.
5. If approved and rework is required, do not invoke the downstream skill — emit the recommendation
   only; `orchestrator` issues the actual `task-assignment` to `ux-architect`/`ui-designer`.

## 3c. Branch: `decision`

1. Create `decision-record-<n>` capturing: decision statement, options considered, option chosen,
   rationale, decision owner (the skill or human with authority per that skill's
   `DECISION_RULES.md`), and links to the artifact(s) it affects.
2. If the decision is an accept/reject of a `technology-recommendation`, record the recommendation
   ID, the accepting/rejecting skill (`product-manager` or `ui-designer`), and their stated
   rationale verbatim.

## 3d. Branch: `approval`

1. Append an entry to `approval-log`: artifact + version being approved, approver identity (human
   or `orchestrator`-mediated), gate name (e.g. "post-PRD gate"), outcome
   (`approved`/`rejected`/`deferred`), timestamp, and any conditions attached.
2. Never overwrite a prior `approval-log` entry — corrections are appended as new entries with a
   `supersedes` pointer.

## 3e. Branch: `version_cut`

1. Determine version bump size from the accumulated `decision-record-<n>` and
   `change-request-<n>` entries since the last cut (breaking/scope change → major or minor per
   `DECISION_RULES.md`; non-breaking fix → patch).
2. Update `mvp-plan` with the new version, the MVP stage it closes/advances, and a summary of what
   changed since the prior version.
3. Mark any artifact versions it supersedes as `status: superseded`.

## 4. Self-review

- Run `QUALITY_CHECKLIST.md` against the artifact(s) produced this invocation.
- Confirm every cross-reference uses exact artifact/skill names from the shared roster.

## 5. Emit artifact(s)

- Emit the updated/created artifact(s) as `<name>.md` + `<name>.json` pairs per
  `ARTIFACT_RULES.md`, each carrying `artifact_type`, `skill`, `version`, `project_id`,
  `created_at`, `status`.

## 6. Return control to `orchestrator`

- Return the artifact reference(s) and, for `change_request` and `decision` branches, an explicit
  recommended next routing action for `orchestrator` to act on.
