# Input Contract — project-lifecycle-manager

## Required inputs

- **`task-assignment`** (from `orchestrator`) — always present; the sole invocation channel.
  Must include:
  - `project_id` — the project this event applies to.
  - `event_type` — one of `init`, `change_request`, `decision`, `approval`, `version_cut`.
  - `event_payload` — event-specific data (see per-type requirements below).

### Per-`event_type` payload requirements

- `init` → `project_context_ref` (pointer to `project-context` from `project-intake`).
- `change_request` → `title`, `description`, `requested_by`, `target_artifacts` (list of artifact
  names the change is believed to touch — may be refined by this skill's own impact analysis).
- `decision` → `decision_statement`, `options_considered`, `decision_owner`, optionally
  `source_recommendation_ref` (e.g. a `technology-recommendation` id, when recording an
  accept/reject outcome).
- `approval` → `artifact_ref` (name + version being approved), `approver`, `gate_name`, `outcome`
  (`approved`/`approved_with_conditions`/`rejected`/`deferred`), optionally `conditions`.
- `version_cut` → `target_mvp_stage`, optionally `forced_bump` (`major`/`minor`/`patch`) to override
  the default rule-set computation.

## Optional inputs

- `notes` — free-text context from `orchestrator` or the originating human/skill, carried into the
  artifact for traceability but not required for the artifact to be valid.
- `prior_artifact_refs` — explicit pointers to prior `change-request-<n>` / `decision-record-<n>`
  this event relates to or supersedes.

## Preconditions

- `project_id` must reference a project that already has a `project-context` on file, except for
  the `init` event, which establishes the project's lifecycle record for the first time.
- For `change_request`, `decision`, `approval`, and `version_cut` events, an `init` event (and
  therefore an initial `mvp-plan`) must already exist for the `project_id`; otherwise this skill
  rejects the `task-assignment` back to `orchestrator` requesting `init` first.
- All references to other skills' artifacts (`prd`, `ux-decision-record`, `ui-specification`,
  `technology-recommendation`, etc.) must use the exact canonical artifact names from the system
  roster — this skill does not resolve ambiguous or informal artifact references.
