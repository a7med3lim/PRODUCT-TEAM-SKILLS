# Skill Dependency Map

## Core Chain

```
orchestrator
   ↓ (assigns)
project-intake              → project-context
   ↓
[orchestrator: Workflow Selection — select workflow template from project_type]
   ↓
[orchestrator: Constitution Check — self-performed, not a skill invocation]  → constitution-check
   ↓  (PASS continues; FAIL blocks and escalates to human)
business-analyst             → business-analysis                    ── AUDIT → APPROVAL → HUMAN APPROVAL → PLM RECORD ──
   ↓
[design-intelligence-analyzer]  → design-intelligence-report      (parallel with technology-advisor)
[technology-advisor]            → technology-recommendation        (conditional; advisory only)
   ↓
product-manager               → prd                                 ── AUDIT → APPROVAL → HUMAN APPROVAL → PLM RECORD ──
   ↓
ux-researcher                  → ux-research-package                ── AUDIT → APPROVAL → HUMAN APPROVAL → PLM RECORD ──
   ↓
ux-architect                    → ux-decision-record                 ── AUDIT → APPROVAL → HUMAN APPROVAL → PLM RECORD ──
   ↓
ui-designer                      → ui-specification                   ── AUDIT → APPROVAL → HUMAN APPROVAL → PLM RECORD ──
   ↓
design-prompt-generator          → design-generation-prompt          (non-gated transformation; no audit, no approval)
   ↓
ui-designer                      → figma-hand-off-package            (populates hand-off package; not a separate gate)
   ↓
project-delivery-generator       → project-delivery-package          (non-gated but audited; no human approval)
   ↓
[orchestrator: Continue / Complete]
```

The `project-delivery-generator` step above is wired into six of the eight workflows
(`new-product`, `existing-product`, `redesign`, `feature-request`, `ui-only`, `figma-handoff`) —
`existing-prd` and `ux-only` were not wired in Phase 4.2.4 (see
`docs/project-delivery-generator-implementation-report.md` for the disclosed scoping decision).

`PLM` = `project-lifecycle-manager`. Every "AUDIT → APPROVAL → HUMAN APPROVAL → PLM RECORD" marker
above is the same seven-sub-step sequence detailed in `orchestrator/WORKFLOW.md` Step 6 and in
"The Governance Pair," below — shown compressed here for diagram readability. This is the
system's specified behavior, not a target state: `orchestrator/DECISION_RULES.md` states the
Constitution Check rule and the five mandatory gates; `orchestrator/WORKFLOW.md` Step 0 and Step 6
specify the execution sequence for both.

`project-lifecycle-manager` also sits outside this linear chain in one further respect:
`orchestrator` invokes it on every state transition (MVP staging, versioning, change requests,
decision records, approvals) beyond the per-gate recording shown above, and every other skill
reads from it as the system's persistent memory rather than keeping private history (see each
skill's `MEMORY_RULES.md`).

## Constitution Check

`orchestrator` performs this check itself — it is not a skill invocation. Once a workflow has been
selected (Workflow Selection, from `project-context.project_type`) and before the first domain
skill is assigned, `orchestrator` validates the selected workflow's gate list against
`PROJECT_CONSTITUTION.md` Section 8 and records the result as a `constitution-check` artifact —
per `skills/_foundation/CONSTITUTION_CHECK_STANDARD.md`,
`artifacts/registry/artifact-registry.json`, and `skill-manifest.json`'s
`artifact_governance.constitution-check`. Unlike `audit-agent`/`approval-agent`, this is not a
per-artifact check repeated at every gate — it runs once per project, at workflow-selection time,
and validates the *workflow's shape* (does its gate list satisfy Section 8?), not any artifact's
*content*. A `pass` result allows Workflow Execution to proceed to the first domain-skill
assignment; a `fail` result blocks it and escalates to the human — specified in
`orchestrator/DECISION_RULES.md`'s Constitution Check rule and `orchestrator/WORKFLOW.md`'s Step 0.

## Design Prompt Generator

`design-prompt-generator` sits between `ui-designer`'s two artifacts in the Core Chain above,
once `ui-specification` reaches `status: approved`: it consumes the approved specification (plus,
optionally, `design-intelligence-report`/`ux-decision-record`/`technology-recommendation`) and
produces `design-generation-prompt` — a mode-selected (`reuse-existing`/`new-foundation`/
`extend-existing`), execution-ready AI design instruction for external design-generation tools
(Figma AI, Claude, Figma Make, MCP-based workflows). `ui-designer` then consumes that artifact
when it populates the Figma Hand-Off package's `00-ai-design-instructions` stage. This is a
**transformation, not a governance gate**: it does not own UI design decisions, does not create
`ui-specification`, does not require human approval, and introduces no `audit-agent`/
`approval-agent` invocation of its own — the content it transforms was already audited and
approved as `ui-specification`. Wired into every workflow that reaches `ui-specification` except
`ux-only` (which never produces one) — see `workflow-map.md`.

## Project Delivery Generator

`project-delivery-generator` runs after a workflow's terminal artifact is ready (after
`ui-designer`'s `figma-hand-off-package` step, where wired): it consumes whichever of
`business-analysis`, `prd`, `ux-research-package`, `ux-decision-record`, `ui-specification`,
`design-generation-prompt`, `figma-hand-off-package` (by reference), `decision-record-<n>`, and
`approval-log` the project actually produced, plus `mvp-plan` for delivery-scope context, and
compiles `project-delivery-package` — a human-facing deliverable containing an Executive Summary,
Approved Requirements, UX Documentation, UI Specification, Design Prompt, Figma Handoff, Decisions
History, Approval History, and a required Version Manifest. This is a **compilation, not a
governance authority**: it does not create a new requirement or product decision, does not modify
any source artifact, does not replace any product/UX/UI skill's responsibility, and does not
require human approval (`approval_required: false`). **Unlike `design-prompt-generator`, its
output IS independently audited** (`audit_required: true`) — `audit-agent` checks the Executive
Summary section's source traceability before the package is considered final, per
`docs/project-delivery-layer-governance-decision.md`. Wired into six of the eight workflows (all
but `existing-prd` and `ux-only`) — see `workflow-map.md`.

## The Governance Pair: `audit-agent` and `approval-agent`

Neither skill is a fixed link in the Core Chain above — each is invoked by `orchestrator` against
whichever artifact currently needs it, per `skills/_foundation/AUDIT_STANDARD.md` and
`APPROVAL_STANDARD.md`, and per `orchestrator/WORKFLOW.md` Step 6.

**`audit-agent`:**
- **Consumes:** a target artifact's `.md`+`.json` content (any artifact family, any producing
  skill), plus that producing skill's own `REVIEW_CRITERIA.md`, `QUALITY_CHECKLIST.md`,
  `OUTPUT_SCHEMA.json`, and `RESPONSIBILITIES.md`.
- **Provides:** `audit-report` — a verdict (`pass` / `conditional_pass` / `fail`) with cited
  findings, structural checks, traceability checks, and ownership-boundary flags.
- **Does not modify artifacts.** It never edits, rewrites, or patches the artifact it audits,
  even when the fix looks obvious — a finding is reported, never applied by `audit-agent` itself;
  on `fail`, `orchestrator` routes the artifact back to its *producing* skill instead of
  proceeding to `approval-agent` (`orchestrator/DECISION_RULES.md`'s Audit Escalation rule).

**`approval-agent`:**
- **Consumes:** the target artifact plus its `audit-report`, and — on its second invocation for
  the same gate — the human's raw response.
- **Provides:** `approval-package` (a neutral summary for the human) and, once a human has
  actually responded, `approval-decision` (the structured outcome:
  `approved`/`approved_with_conditions`/`rejected`/`deferred`).
- **Does not approve.** It never infers, defaults, or times out to an outcome — only a human's
  actual response produces `approval-decision.outcome`.

## Dependency Table

| Skill | Depends on (reads) | Feeds (writes for) |
|---|---|---|
| `orchestrator` | raw user request; `project-context`; `project-status` | all skills (via `task-assignment`); also produces `constitution-check` as a self-performed pre-flight (not a skill invocation) |
| `project-intake` | raw user request | orchestrator + all downstream skills |
| `project-lifecycle-manager` | requests from orchestrator; prior artifacts; `approval-decision` (from `approval-agent`) | orchestrator, product-manager, ux-architect, ui-designer |
| `business-analyst` | `project-context` | product-manager, ux-researcher, design-intelligence-analyzer |
| `design-intelligence-analyzer` | `project-context`, `business-analysis` (foundation-creation mode) | product-manager, ux-architect, ui-designer |
| `technology-advisor` | `project-context` | product-manager, ui-designer |
| `product-manager` | `business-analysis`, `project-context`, `design-intelligence-report`?, `technology-recommendation`? | ux-researcher, ux-architect, ui-designer, orchestrator |
| `ux-researcher` | `prd`, `business-analysis` | ux-architect (+ product-manager feedback loop) |
| `ux-architect` | `prd`, `ux-research-package`, `design-intelligence-report` | ui-designer |
| `ui-designer` | `ux-decision-record`, `design-intelligence-report`, `technology-recommendation`?, `design-generation-prompt` (for hand-off packaging) | orchestrator, human, design-prompt-generator, Figma Hand-Off |
| `design-prompt-generator` | approved `ui-specification`; `design-intelligence-report`?, `ux-decision-record`?, `technology-recommendation`? | ui-designer (Figma Hand-Off stage 00), orchestrator |
| `project-delivery-generator` | whichever of `business-analysis`?, `prd`?, `ux-research-package`?, `ux-decision-record`?, `ui-specification`?, `design-generation-prompt`?, `figma-hand-off-package`?, `decision-record-<n>`?, `approval-log`? the project produced; `mvp-plan`? | orchestrator, audit-agent, project-lifecycle-manager, human |
| `audit-agent` | whichever artifact + producing-skill contract references `orchestrator` assigns (any of the above) | orchestrator, approval-agent |
| `approval-agent` | whichever artifact + `audit-report` `orchestrator` assigns, plus the human's response | project-lifecycle-manager, orchestrator |

`?` marks a conditional/optional dependency.

## Invocation Rule

**No skill invokes another skill directly.** The correct relationship, for every skill without
exception — including `audit-agent` and `approval-agent` — is:

```
Skill
  ↓
Orchestrator
  ↓
Next Skill
```

Every arrow in the Core Chain and every consumes/provides relationship in "The Governance Pair,"
above, is mediated by `orchestrator`'s `task-assignment` artifact. A skill that disagrees with an
upstream artifact raises the conflict to `orchestrator` — it never silently overrides or
re-derives another skill's output, and it never hands its own output to the next skill directly.

## Ownership Non-Overlap

Each skill's `RESPONSIBILITIES.md` lists explicit "→ owned by \<skill\>" pointers for adjacent
concerns, so no two skills claim the same decision. The clearest boundary cases:

- `technology-advisor` recommends; `product-manager`/`ui-designer` decide (Principle 8 of
  `PROJECT_CONSTITUTION.md`).
- `design-intelligence-analyzer` analyzes/grounds; `ui-designer` applies — it never re-derives
  tokens/components on its own.
- `ux-researcher` synthesizes insight; `ux-architect` turns it into structure — research does not
  dictate IA/flows unilaterally, it informs `ux-architect`'s decisions.
- `audit-agent` finds; the producing skill fixes — `audit-agent` never edits an artifact under
  audit, and never decides the consequence of its own finding (that is `orchestrator`'s call).
- `approval-agent` facilitates; the human decides — `approval-agent` never approves anything, and
  `project-lifecycle-manager`, not `approval-agent`, is the permanent system of record for the
  outcome.
- `design-prompt-generator` transforms; `ui-designer` decides — `design-prompt-generator` never
  originates a UI design decision, never creates `ui-specification`, and never approves anything;
  it restates already-approved specification content as an execution instruction. `ui-designer`
  remains the sole owner of `ui-specification` and `figma-hand-off-package`; it consumes
  `design-generation-prompt` for the hand-off package's stage `00`, it does not cede authorship of
  either of its own artifacts.
- `project-delivery-generator` compiles; every source skill decides — `project-delivery-generator`
  never originates a business, product, UX, UI, or technology decision; it restates only what its
  nine possible source artifacts already establish, each claim cited with a `source_ref`. It holds
  no approval authority of its own (`approval_required: false`) and does not replace
  `project-lifecycle-manager` as the system of record for `decision-record`/`approval-log` — it
  reads from that ledger, it does not maintain it.
