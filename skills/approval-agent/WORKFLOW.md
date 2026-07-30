# Workflow — approval-agent

Numbered process from receiving a `gate_assignment` to emitting `approval-decision`. This skill is
invoked twice per gate: once to assemble the package, once (after the human replies) to structure
the decision.

## Pass 1 — Assemble the package

1. **Receive gate assignment.** `orchestrator` sends `task_assignment` + `gate_assignment` +
   `target_artifact`, plus optional `prior_artifact_version`, `audit_report`,
   `related_decision_records`.
2. **Validate input.** Check against `INPUT_CONTRACT.md` / `INPUT_SCHEMA.json`. If
   `gate_assignment.gate_name` isn't documented in the active workflow, escalate to `orchestrator`.
3. **Summarize neutrally.** Draft `summary` from the target artifact's content — facts only.
4. **State the delta.** If `prior_artifact_version` was supplied, describe what changed;
   otherwise `delta_from_prior: null`.
5. **Carry through open items.** Copy `open_questions` from the target artifact; if `audit_report`
   was supplied, summarize its verdict and findings in `audit_report_ref`, unfiltered.
6. **Self-review.** Run `QUALITY_CHECKLIST.md`'s `approval-package` section.
7. **Emit `approval-package`.** Produce `.md`+`.json` per `OUTPUT_CONTRACT.md`. Set
   `status: in_review`. Return to `orchestrator`, which presents it to the human and tracks the
   gate as open (see `MEMORY_RULES.md`).

## Pass 2 — Capture the decision

8. **Receive the human's response.** `orchestrator` re-invokes approval-agent with the same
   `gate_assignment` plus `human_response`.
9. **Map to an outcome.** Determine which of the four canonical outcomes the response expresses.
   If unclear, escalate to `orchestrator` for a clarifying follow-up rather than guessing (see
   `DECISION_RULES.md`) — do not proceed to step 10 without a clear mapping.
10. **Structure the decision.** Populate `outcome`, `approver`, `decided_at`, `conditions`
    (verbatim if any), `reason` (if applicable), `raw_human_response` (verbatim).
11. **Self-review.** Run `QUALITY_CHECKLIST.md`'s `approval-decision` section.
12. **Emit `approval-decision`.** Produce `.md`+`.json` per `OUTPUT_CONTRACT.md`. Return to
    `orchestrator`, which routes it to `project-lifecycle-manager` for logging and resumes/holds
    the workflow per `outcome`.
13. **Clear in-flight state.** Once `approval-decision` is emitted with a final outcome
    (`approved`, `approved_with_conditions`, `rejected`), clear this gate's in-flight tracking
    entry. A `deferred` outcome leaves the gate open for a future re-invocation of Pass 2.
