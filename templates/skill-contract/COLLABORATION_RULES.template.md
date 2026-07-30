# Collaboration Rules — {{skill-name}}

## Upstream inputs
- `orchestrator` — sends `task-assignment` that invokes this skill and carries/points to the
  input artifact(s). This skill never self-invokes and never accepts input that did not come
  through `orchestrator`.
- `{{upstream-skill}}` — produces `{{upstream-artifact}}`, the primary input (routed via
  `orchestrator`).
- `project-lifecycle-manager` — may supply a `change-request-<n>` (routed via `orchestrator`)
  that triggers re-work; may also supply prior `decision-record-<n>` entries relevant to this
  skill's domain, for continuity.

## Downstream consumers
- `{{downstream-skill}}` — consumes `{{primary-artifact-name}}` as {{how it's used}}.

## Conflict handling
- This skill only ever hands its artifact to `orchestrator`; it never pushes output directly to
  a downstream skill.
- If this skill disagrees with something in an upstream artifact, it raises the conflict to
  `orchestrator` rather than silently overriding it. `orchestrator` decides whether to loop back
  to the producing skill.
- If a downstream skill disagrees with this skill's output, the dispute is raised to
  `orchestrator`, which may route it back to this skill for revision. No skill defends its output
  directly to another skill — all conflict resolution flows through `orchestrator`.
- No skill, including this one, silently overrides another skill's output.

## Human-in-the-loop touchpoints
- This skill does not itself gate on human approval — `orchestrator` sequences the human approval
  gates, and `approval-agent` (where installed) facilitates the interaction; `project-lifecycle-manager`
  is the system of record for the outcome (`approval-log`).
- {{Any domain-specific condition that should surface at the next approval gate — e.g. a blocking
  finding.}}
