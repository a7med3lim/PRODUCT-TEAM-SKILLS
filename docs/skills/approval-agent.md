# approval-agent

## Purpose

Approval Agent is the AI Product Team's governance and human-approval-gate facilitator. It owns
the *mechanics* of every human-in-the-loop approval gate required by `PROJECT_CONSTITUTION.md`
Principle 2: assembling a neutral, complete approval package for a named artifact and version,
presenting a fixed four-outcome vocabulary to the human, and structuring their actual reply into a
clean `approval-decision`. It exists so that no approval outcome is ever inferred, defaulted, or
silently rounded up.

## When This Skill Is Used

`orchestrator` invokes `approval-agent` twice at every documented human approval gate: once to
assemble `approval-package`, and again — after a human has actually responded — to produce
`approval-decision`. See [Governance and Approval](../concepts/governance-and-approval.md) for the
full five-gate list this applies to across all workflows.

## Responsibilities

- **Approval Package Assembly** — for a named artifact and version at a defined gate, assembles a
  concise, neutral package: artifact summary, delta from the prior version (if any),
  `open_questions`, and any existing `audit-report` verdict — never recommending an outcome.
- **Human Decision Capture** — presents the package and captures the human's response as exactly
  one of `approved`, `approved_with_conditions`, `rejected`, or `deferred`, with approver identity,
  timestamp, and (for conditional approvals or rejections) a plain-language reason.
- **Decision Structuring** — converts the human's free-form response into the clean
  `approval-decision` object `project-lifecycle-manager` needs to log, without adding
  interpretation the human didn't state.
- **Gate Bookkeeping (in-flight only)** — tracks which gate an artifact and version is currently
  awaiting a decision on; this is short-lived, in-flight status, not the long-term `approval-log`.

## Inputs

- `<target-artifact>.md` / `.json` — the artifact and version awaiting approval.
- `gate_assignment` (from `orchestrator`) — which artifact, which gate name, which project.
- Optional: `audit-report.md` / `.json` (folded in as supporting context), `prior_artifact_version`
  (to summarize the delta), `related_decision_records`, and — only on the second call for a given
  gate — `human_response`.

## Outputs

- `approval-package.md` + `.json` — the neutral package presented to the human.
- `approval-decision.md` + `.json` — the captured outcome, only produced once a real
  `human_response` has been parsed.

## Owned Artifacts

`approval-package` and `approval-decision`. Neither is itself one of the five artifacts named as
mandatory human-approval gates in `architecture/workflow-map.md` (those are `business-analysis`,
`prd`, `ux-research-package`, `ux-decision-record`, `ui-specification`) — `approval-agent` is the
*mechanism* through which each of those gates is actually run, not a gate in its own right.

## Workflow Interaction

Invoked at every one of the five governed approval gates, across every full-pipeline and
partial-scope workflow (5/5/5/5/4/4/1/0 gates respectively per `docs/workflows/README.md`), always
as the Approval Agent Package + Human Approval Gate stages of the seven-stage governed lifecycle,
immediately after `audit-agent`'s review and immediately before `project-lifecycle-manager`
records the outcome.

## Collaboration

- **Upstream:** `orchestrator` (invokes it via `task-assignment`/`gate_assignment`); `audit-agent`
  (may supply an `audit-report` to fold in); `project-lifecycle-manager` (may supply prior decision
  records for continuity); the human reviewer (the only source that can produce an `outcome`).
- **Downstream:** `project-lifecycle-manager` (consumes `approval-decision` as the authoritative
  outcome to log into `approval-log`); `orchestrator` (consumes it to resume, loop back, or hold
  the workflow).
- Every handoff is mediated by `orchestrator` — `approval-agent` never sends `approval-decision`
  directly to `project-lifecycle-manager` or the producing skill.

## Governance Boundaries

- **Never approves anything itself.** It structures a human's actual decision; it never infers,
  defaults, or times out to an outcome when a human hasn't responded — an open gate stays open.
- **Does not maintain the permanent approval ledger** (owned by `project-lifecycle-manager`),
  **does not decide when a gate occurs** (owned by `orchestrator`), and **does not independently
  audit artifact quality** (owned by `audit-agent`) — it may include an existing `audit-report` in
  the package, but never generates one itself.
- **Never judges the substantive merit of the artifact** — that is the human's judgment alone;
  the package it assembles is neutral, with no recommendation.
- See [Governance and Approval](../concepts/governance-and-approval.md) for the full model this
  skill mechanically enforces.

## Example Usage

`skills/approval-agent/examples/example-prd-gate-decision.md` shows a worked `approval-package` +
`approval-decision` pair for a `prd` gate, including a `approved_with_conditions` outcome with a
verbatim human-stated condition.

## Related Documentation

- [`skills/approval-agent/SKILL.md`](../../skills/approval-agent/SKILL.md) — full contract.
- [`artifacts/registry/artifact-registry.md`](../../artifacts/registry/artifact-registry.md) —
  registry entries for `approval-package` and `approval-decision`.
- [`docs/concepts/governance-and-approval.md`](../concepts/governance-and-approval.md) — the
  five-gate human-approval model.
- [`docs/user-guides/using-human-approval.md`](../user-guides/using-human-approval.md) — the
  practical, task-oriented guide to how approval works across a project.
- [`docs/skills/audit-agent.md`](./audit-agent.md) — the skill whose `audit-report` this skill may
  fold into an approval package.
