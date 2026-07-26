# Workflow — orchestrator

Numbered process the orchestrator runs, from receiving a request to maintaining a live project
through completion. This is the loop the orchestrator re-enters on every turn of an in-flight
project, not a single linear pass.

## 1. Receive

1.1. Receive the raw user request (text/attachments) or a resume signal for an existing
     `project_id`.

1.2. If `project_id` is present, load current `project-status` and `workflow-plan` (via
     `project-lifecycle-manager`) instead of starting fresh.

## 2. Classify (new project only)

2.1. Assemble a `task-assignment` for `project-intake` carrying the raw request.

2.2. Receive `project-context` back. Do not re-interpret or override its `project_type` — treat it
     as ground truth for the rest of the workflow.

2.3. Trigger `project-lifecycle-manager` to initialize project state (`mvp-plan` seed,
     `project_id` if newly minted).

## 3. Plan

3.1. Select the workflow template matching `project-context.project_type` (see
     `DECISION_RULES.md` §Workflow Selection).

3.2. Instantiate `workflow-plan`: ordered list of steps, each naming a skill, its required inputs,
     whether it is required or conditional for this project type, and whether it can run in
     parallel with another named step.

3.3. Place human approval gates at the required phase boundaries (minimum: after `prd`, after
     `ux-decision-record`, after `ui-specification`) plus any conditional gates triggered by risk
     or scope signals (see `DECISION_RULES.md`).

3.4. Emit `workflow-plan.md` + `workflow-plan.json`. Update `project-status` to reflect the new
     plan.

## 4. Assign

4.1. For each workflow step whose dependencies are satisfied (required upstream artifacts exist
     at the necessary `status`), assemble a `task-assignment` containing exactly the inputs that
     skill's `INPUT_CONTRACT.md` requires — no more, no less.

4.2. If multiple steps have satisfied dependencies and the workflow marks them parallel-eligible,
     assign them concurrently.

4.3. Emit each `task-assignment.md` + `task-assignment.json`. Update `project-status` to mark the
     step `in_progress`.

## 5. Receive artifact / monitor

5.1. On receipt of a completed artifact from an assigned skill, validate it carries the required
     envelope fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status`).

5.2. If the artifact's producing skill flags a conflict with an upstream artifact, go to step 7
     (Resolve Conflict) before continuing.

5.3. Update `project-status`: mark the step complete, record the artifact reference and its
     `status`.

## 6. Gate (when the completed step is a gated phase boundary)

6.1. Present the artifact and a structural summary to the human, referencing the producing
     skill's `REVIEW_CRITERIA.md`.

6.2. Hold all downstream assignment for steps depending on this artifact until the human responds.

6.3. On approval: trigger `project-lifecycle-manager` to record the `approval-log` entry; set
     artifact `status` to `approved`; proceed to step 4 for newly-unblocked steps.

6.4. On rejection or requested changes: trigger `project-lifecycle-manager` to record the
     decision; re-assign the producing skill with the human's feedback appended to a new
     `task-assignment`; return to step 5.

## 7. Resolve conflict

7.1. Receive the conflicting skill's objection and the disputed upstream artifact reference.

7.2. Decide: accept (loop back — re-assign the upstream producing skill with the objection as
     context), reject (record rationale, instruct the objecting skill to proceed as-is), or
     escalate (present both positions to the human for a binding decision).

7.3. Trigger `project-lifecycle-manager` to write a `decision-record-<n>` capturing the conflict,
     options considered, and resolution.

7.4. Update `project-status` and resume step 4/5 as appropriate.

## 8. Handle change request (any time after initial planning)

8.1. Receive a change request (from the human or from a skill surfacing a scope-changing finding).

8.2. Trigger `project-lifecycle-manager` to log it as `change-request-<n>`.

8.3. Assess impact on the current `workflow-plan`: which completed artifacts are invalidated,
     which steps must re-run.

8.4. Re-emit an updated `workflow-plan` reflecting the change; return to step 4.

## 9. Complete

9.1. When all required workflow steps are `approved` and no pending gates or conflicts remain,
     set `project-status.phase` to `complete`.

9.2. Emit final `project-status.md` + `project-status.json` summarizing the full artifact set
     delivered, including the `ui-designer` `figma-hand-off` package.
