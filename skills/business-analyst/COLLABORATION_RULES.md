# Collaboration Rules — business-analyst

## Upstream inputs
- `orchestrator` — sends `task-assignment` that invokes this skill and carries/points to the
  input artifact(s). The Business Analyst never self-invokes and never accepts input that did not
  come through `orchestrator`.
- `project-intake` — produces `project-context`, the primary input (routed via `orchestrator`).
  The Business Analyst treats the project type inside it as fixed and authoritative.
- `project-lifecycle-manager` — may supply a `change-request-<n>` (routed via `orchestrator`) that
  triggers re-analysis; may also supply prior `decision-record-<n>` entries relevant to earlier
  business-case decisions, for continuity.

## Downstream consumers
- `product-manager` — consumes `business-analysis` as primary input to the `prd`. Business goals,
  stakeholders, and risks in `business-analysis` should be directly traceable into the PRD's
  rationale and success metrics.
- `ux-researcher` — consumes `business-analysis` (alongside `prd`) to ground research questions in
  real business stakes rather than researching in a vacuum.

## Conflict handling
- The Business Analyst only ever hands its artifact to `orchestrator`; it never pushes output
  directly to `product-manager` or `ux-researcher`.
- If the Business Analyst disagrees with something in `project-context` (e.g., it believes the
  classified project type doesn't match the evidence, or the raw request omits a stakeholder
  `project-context` claims doesn't exist), it raises the conflict to `orchestrator` rather than
  silently overriding `project-context`. `orchestrator` decides whether to loop back to
  `project-intake`.
- If `product-manager` or `ux-researcher` disagrees with `business-analysis` (e.g., disputes a
  goal's metric or a risk's severity), the dispute is raised to `orchestrator`, which may route it
  back to the Business Analyst for revision. The Business Analyst does not defend its output
  directly to another skill — all conflict resolution flows through `orchestrator`.
- No skill, including the Business Analyst, silently overrides another skill's output.

## Human-in-the-loop touchpoints
- The Business Analyst does not itself gate on human approval — `orchestrator` sequences the human
  approval gates (after `prd`, after `ux-decision-record`, after `ui-specification` at minimum),
  and `approval-agent` (where installed) facilitates the actual interaction: assembling the
  approval package and capturing the human's decision.
- However, if the Business Analyst flags a `blocking: true` risk, that risk should surface in the
  approval package for the next relevant gate, and any decision to accept/waive it must be
  recorded by `project-lifecycle-manager` as a `decision-record`.
- `audit-agent` (where installed) may run an independent quality pass on `business-analysis`
  before it reaches a gate; its `audit-report` is advisory context for `approval-agent`'s package,
  never a binding verdict the Business Analyst must act on unprompted.
