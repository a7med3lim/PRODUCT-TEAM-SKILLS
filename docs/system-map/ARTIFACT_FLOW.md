# Artifact Flow

How artifacts move through the system. Full detail: `architecture/artifact-flow.md`. Full
per-artifact catalog: `docs/artifacts/ARTIFACT_CATALOG.md`.

## The Seven-Stage Lifecycle

Every one of the 31 artifact families moves through this sequence — which stages actually apply
to a given artifact is stated by its registry entry's `review_stage`/`approval_stage` fields:

```
Created by owner skill
   ↓
Self Reviewed                (every artifact)
   ↓
Audited                      (only review_stage: audit_agent_review)
   ↓
Approval Package              (only approval_stage: human_approval)
   ↓
Human Decision
   ↓
Recorded by Lifecycle Manager
   ↓
Consumed downstream
```

- **Created by owner skill** — the artifact's sole owning skill emits a `.md`+`.json` pair (per
  `artifacts/registry/artifact-registry.json`).
- **Self Reviewed** — the owner skill checks its own artifact against its own
  `QUALITY_CHECKLIST.md`. Every artifact passes through this stage, gated or not.
- **Audited** — `audit-agent` produces an independent, evidence-cited `audit-report`. Mandatory
  before any of the five gated artifacts reaches a human (Constitution Principle 4), plus
  `figma-hand-off-package` (shares `ui-specification`'s gate terms) and
  `project-delivery-package` (audited without being gated — `audit_required: true`,
  `approval_required: false`, the one artifact where those two flags diverge).
- **Approval Package / Human Decision** — `approval-agent` assembles a neutral summary;
  the human renders one of four outcomes (approved / approved_with_conditions / rejected /
  deferred).
- **Recorded by Lifecycle Manager** — `project-lifecycle-manager` logs the outcome into
  `approval-log`, the permanent, append-only record.
- **Consumed downstream** — only once `approved` may the next skill treat the artifact as ready
  input, via `orchestrator`'s `task-assignment`.

**`constitution-check` is the one deliberate exception**: not audited (would be circular), not
routed through a human gate (it validates the workflow's *shape*, not artifact *content*) — a
`fail` result halts execution and escalates directly.

## Where Artifacts Are Gated vs. Not

Of 31 artifact families, only **5** are gated under `PROJECT_CONSTITUTION.md` Section 6 (Human
Approval Authority) — the Constitution establishes that human approval is required and non-
substitutable; the specific gate list itself is defined at the Skill Contract Layer / Artifact
Governance model (`artifacts/registry/`, each skill's `ARTIFACT_RULES.md`), not restated in the
Constitution: `business-analysis`, `prd`, `ux-research-package`, `ux-decision-record`,
`ui-specification`. `figma-hand-off-package` carries
a conditional secondary check (not a sixth independent gate). `project-delivery-package` is
audited but never gated. The remaining 24 reach a terminal `approved` state via self-review alone.
See `docs/artifacts/ARTIFACT_CATALOG.md`'s Approval Required column for the full per-artifact
breakdown.

## High-Level Flow (condensed)

```
User → Orchestrator → project-context (Project Intake)
   → Workflow Selection → constitution-check (self-performed pre-flight)
   → Workflow Execution:
        business-analysis ──AUDIT──APPROVAL──HUMAN──PLM RECORD──▶
        design-intelligence-report, technology-recommendation, design-system-specification (parallel/conditional)
        prd, brand-guidelines, localization-rules ──AUDIT (prd only)──APPROVAL──HUMAN──PLM RECORD──▶
        ai-prompt-engineering-package (conditional, per AI feature)
        ux-research-package ──AUDIT──APPROVAL──HUMAN──PLM RECORD──▶
        ux-decision-record ──AUDIT──APPROVAL──HUMAN──PLM RECORD──▶
        ui-specification ──AUDIT──APPROVAL──HUMAN──PLM RECORD──▶
        design-generation-prompt (+ conditional derivatives) — non-gated transformation
        figma-hand-off-package — populated, not a separate gate
        project-delivery-package — non-gated but audited
   → Orchestrator: Continue / Complete
```

Every "AUDIT–APPROVAL–HUMAN–PLM RECORD" marker is the same seven-stage sequence above, shown
compressed for diagram readability.

## Cross-cutting Artifacts

Some artifacts exist outside the linear chain, produced by `orchestrator` or
`project-lifecycle-manager` as operational/governance record-keeping rather than pipeline content:
`workflow-plan`, `task-assignment`, `project-status`, `mvp-plan`, `change-request`,
`decision-record`, `approval-log`. None require human approval; all are consumed internally
(`orchestrator`, `project-lifecycle-manager`, or the human reading state).

## Related Documentation

- [`architecture/artifact-flow.md`](../../architecture/artifact-flow.md) — the full lifecycle
  detail and complete flow diagram this page condenses.
- [`docs/artifacts/ARTIFACT_CATALOG.md`](../artifacts/ARTIFACT_CATALOG.md) — every artifact, one
  row each.
- [`docs/concepts/governance-and-approval.md`](../concepts/governance-and-approval.md) — the
  canonical five-gate model.
- [`docs/system-map/RUNTIME_MAP.md`](./RUNTIME_MAP.md) — how Runtime's Artifact Lifecycle Manager
  and State Machine enforce this page's seven-stage lifecycle.
