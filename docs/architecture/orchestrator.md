# Orchestrator — the AI Product Director

`orchestrator` is the only skill that invokes other skills. No skill ever calls another skill
directly; every hand-off in the system is mediated by an `orchestrator`-issued `task-assignment`.
That single rule is what makes the rest of this page possible: because all coordination funnels
through one place, routing logic, approval gates, parallelism, and conflict resolution can all be
described as `orchestrator` behavior rather than scattered per-skill logic.

This page expands `skills/orchestrator/WORKFLOW.md` and `DECISION_RULES.md` for human readers.
See those files for the exact numbered steps and if/then rules.

## The loop, not a pipeline

`orchestrator` doesn't run once per project — it re-enters the same loop on every turn of an
in-flight project: **Receive → Classify (new projects only) → Plan → Assign → Receive
artifact/monitor → Gate (at phase boundaries) → Resolve conflict (as needed) → Handle change
request (any time) → Complete**. A returning project skips classification and reloads
`project-status` and `workflow-plan` instead of starting over.

## Routing logic

1. `project-intake` classifies the raw request into one of eight canonical `project_type` values.
   `orchestrator` treats the resulting `project-context.project_type` as ground truth — it never
   re-interprets or overrides it.
2. `orchestrator` selects a workflow template matching that type (see
   [`workflow-registry.md`](./workflow-registry.md) for the mapping) and instantiates a
   `workflow-plan`: an ordered list of steps, each naming a skill, its required inputs, whether it
   is required or conditional, and whether it can run in parallel with another step.
3. For each step whose upstream artifacts already exist at the required `status`, `orchestrator`
   assembles a `task-assignment` containing exactly what that skill's `INPUT_CONTRACT.md`
   requires — no more, no less — and marks the step `in_progress` in `project-status`.

## Decision flow: project_type → workflow

```mermaid
flowchart TD
    R[Raw user request] --> PI[project-intake classifies]
    PI --> PT{project_type}

    PT -->|idea| WNP[new-product workflow]
    PT -->|prd| WEP[existing-prd workflow]
    PT -->|existing_product| WEPR[existing-product workflow]
    PT -->|existing_design_system| WEPR
    PT -->|feature_request| WFR[feature-request workflow]
    PT -->|redesign| WRD[redesign workflow]

    WNP --> SCOPE{request explicitly<br/>narrower than default?}
    WEP --> SCOPE
    WEPR --> SCOPE
    WFR --> SCOPE
    WRD --> SCOPE

    SCOPE -->|no| RUN[Run selected workflow]
    SCOPE -->|yes| PRE{precondition met?<br/>e.g. approved upstream artifact exists}
    PRE -->|yes| OVR[Switch to ux-only / ui-only / figma-handoff<br/>record workflow_override]
    PRE -->|no| FALLBACK[Fall back to type-appropriate default<br/>+ tell human why]

    OVR --> RUN2[Run overridden workflow]
    FALLBACK --> RUN
```

## Human-in-the-loop gates

`orchestrator` places human approval gates at phase boundaries and holds all downstream assignment
for steps depending on the gated artifact until the human responds. Per
`PROJECT_CONSTITUTION.md` Principle 2, `prd`, `ux-decision-record`, and `ui-specification` can
never reach `status: approved` without an explicit human approval event — the system may draft,
analyze, and recommend autonomously, but it cannot commit a project to a direction alone.

The mandatory minimum, present in every full-pipeline workflow: **after `prd`, after
`ux-decision-record`, after `ui-specification`**. Beyond that minimum, `orchestrator` adds a gate
whenever:

- a skill raises a conflict that changes project scope, cost, or risk;
- a change request arrives, before re-assigning any affected skill;
- a human has already rejected the same artifact at the same gate more than once for the same
  reason (escalates to a broader conversation, not a third automated re-assignment loop).

Rejecting a `technology-advisor` or `design-intelligence-analyzer` recommendation does **not** by
itself require an extra gate — that outcome is captured as a `decision-record` via
`project-lifecycle-manager`, unless the rejection itself changes scope/cost/risk.

On approval, `orchestrator` triggers `project-lifecycle-manager` to record the `approval-log`
entry, sets the artifact's `status` to `approved`, and unblocks downstream steps. On rejection, it
triggers the decision record, re-assigns the producing skill with the human's feedback attached to
a new `task-assignment`, and returns to monitoring.

## Parallel execution

`orchestrator` assigns two steps concurrently whenever neither consumes the other's artifact and
both have satisfied prerequisites. The one recurring case in the current skill roster:
`design-intelligence-analyzer` and `technology-advisor` run in parallel once `project-context`
(and `business-analysis`, where the workflow requires it) exists — neither depends on the other's
output, and both feed `product-manager`/`ui-designer` independently. No other pair in the current
workflow set runs in parallel.

If a downstream skill's `INPUT_CONTRACT.md` marks an upstream artifact optional (for example,
`product-manager` treats `design-intelligence-report` and `technology-recommendation` as optional
inputs), `orchestrator` does not block assignment on that optional artifact beyond a reasonable
wait — it proceeds and notes the gap in the `task-assignment`.

## Conflict resolution

When a producing skill flags a conflict with an upstream artifact, `orchestrator` chooses one of
three responses:

- **Accept** — loop back and re-assign the upstream producing skill with the objection as context.
- **Reject** — record the rationale and instruct the objecting skill to proceed as-is.
- **Escalate** — present both positions to the human for a binding decision.

Every resolution is written to `project-lifecycle-manager` as a `decision-record-<n>` capturing
the conflict, the options considered, and the outcome — nothing is resolved silently.

`orchestrator` decides alone: which workflow template applies, `task-assignment` content,
parallelization, and whether a conflict is minor enough to resolve without escalation. It **must**
escalate to a human: any conflict that changes scope, cost, timeline, or introduces a
technology/design-system departure from something already approved at a prior gate, and any
change request that would invalidate an already-`approved` artifact. It **never** decides
domain-quality judgments — a `prd`'s strategic soundness, a `ux-decision-record`'s IA quality, a
`ui-specification`'s visual fidelity stay with the producing skill's self-review and the human gate
reviewer.

## Change requests

A change request can arrive at any point after initial planning, from a human or from a skill
surfacing a scope-changing finding. `orchestrator` logs it via `project-lifecycle-manager` as
`change-request-<n>`, assesses which completed artifacts it invalidates and which steps must
re-run, re-emits an updated `workflow-plan`, and resumes assignment. See
[`project-lifecycle.md`](./project-lifecycle.md) for the full lifecycle of a change request.
