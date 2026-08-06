# Collaboration Rules — approval-agent

## Upstream inputs
- `orchestrator` — sends `task-assignment`/`gate_assignment` that invokes this skill and
  carries/points to the `target_artifact`. approval-agent never self-invokes and never opens a
  gate `orchestrator` hasn't assigned.
- The producing skill (any of the ten roles) — indirectly, via the artifact `orchestrator` routes
  for approval.
- `audit-agent` — may supply an `audit-report` (routed via `orchestrator`) to fold into the
  approval package as supporting context.
- `project-lifecycle-manager` — may supply `related_decision_records` for continuity (e.g. a
  previously accepted risk that shouldn't need re-litigating at this gate).
- The human reviewer — supplies `human_response` on the second call for a given gate; this is the
  only source that can ever produce an `outcome` in `approval-decision`.

## Downstream consumers
- `project-lifecycle-manager` — consumes `approval-decision` as the authoritative human outcome to
  log into `approval-log`; approval-agent hands off the decision, `project-lifecycle-manager`
  is the permanent system of record for it.
- `orchestrator` — consumes `approval-decision` to resume the workflow: proceed (on `approved`/
  `approved_with_conditions`), loop back to the producing skill (on `rejected`/conditions), or
  hold (on `deferred`).

## Conflict handling
- approval-agent only ever hands its artifacts to `orchestrator`; it never pushes
  `approval-decision` directly to `project-lifecycle-manager` or the producing skill.
- If the human's response is ambiguous, approval-agent does not resolve the ambiguity itself — it
  requests `orchestrator` route a clarifying question back to the human.
- If `project-lifecycle-manager` or `orchestrator` disputes how a decision was structured, the
  dispute is raised to `orchestrator`; `raw_human_response` is always retained verbatim so the
  dispute can be checked against exactly what the human said.
- No skill, including approval-agent, silently overrides another skill's output — and
  approval-agent itself never overrides or edits the human's stated decision.

## Human-in-the-loop touchpoints
- This entire skill *is* a human-in-the-loop touchpoint: every invocation either assembles a
  package for a human or captures their response — there is no path through this skill that
  bypasses an actual human decision, per Constitution Principle 3.
- approval-agent never proceeds past `approval-package` to `approval-decision` without a genuine
  `human_response` present in the input.
