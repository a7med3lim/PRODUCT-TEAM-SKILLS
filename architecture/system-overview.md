# System Overview

The AI Product Team Skills System makes an AI behave like a real product organization. It is
model-agnostic — every skill is a Markdown/JSON definition, not a model-specific prompt or a
piece of executable code, so any sufficiently capable model (Claude, ChatGPT, Gemini, Qwen, open
or local models) can host it via its own tool/skill-loading mechanism.

## The 17-Skill Roster

The system is seventeen independent skill contracts: ten domain/coordination skills, two
governance skills, one design-execution-bridge skill, one delivery-compilation skill, and three
skills added by the "Complete the Missing Architecture" task (an existing-system analyst, a
design-systems engineering lead, and an AI/LLM prompt engineer).

1. `orchestrator` — AI Product Director; mediates every execution.
2. `project-intake` — classifies the incoming request.
3. `project-lifecycle-manager` — MVP staging, versioning, change requests, decision records,
   approval history.
4. `business-analyst` — problem analysis, business goals, stakeholders, risks, opportunities.
5. `product-manager` — product strategy, MVP definition, prioritization, the PRD.
6. `technology-advisor` — advisory-only framework/UI-library/architecture recommendations.
7. `design-intelligence-analyzer` — design system audit, recovery, foundation creation, strategy.
8. `ux-researcher` — user needs, personas, pain points, research insights.
9. `ux-architect` — information architecture, user flows, navigation, the UX Decision Record.
10. `ui-designer` — visual direction, component mapping, design tokens, the Figma Hand-Off
    package.
11. `audit-agent` — independent, evidence-cited audit of any artifact against its producing
    skill's own review criteria. Advisory only.
12. `approval-agent` — assembles the approval package and structures the human's decision at
    every approval gate. Never approves anything itself.
13. `design-prompt-generator` — transformation layer between an approved `ui-specification` and
    Figma Hand-Off execution: converts it into a mode-selected, execution-ready, vendor-agnostic
    AI design instruction (`design-generation-prompt`), plus, only when a project's invocation
    requests it, up to three conditional derivative artifacts — `figma-design-prompt` (Figma AI/
    MCP workflows), `implementation-context` (external AI coding tools), and
    `component-generation-guide` (external AI UI generators) — each a strict rendering of
    `design-generation-prompt`, never an independent source of design intent. Does not own UI
    design decisions, does not create `ui-specification`, does not require human approval, and
    introduces no governance gate for any of its four artifacts — it transforms already-approved
    content.
14. `project-delivery-generator` — compiles a final, human-facing `project-delivery-package`
    (Executive Summary, Approved Requirements, UX Documentation, UI Specification, Design Prompt,
    Figma Handoff, Decisions History, Approval History, Version Manifest) from whichever
    already-approved source artifacts a project produced. Does not originate a new requirement,
    product decision, or approval outcome, and does not require human approval — but, unlike
    `design-prompt-generator`, its output **is** independently audited (`audit_required: true`) to
    verify the Executive Summary's source traceability.
15. `existing-project-analyzer` — analyzes an existing SaaS product, website, mobile app, design
    system, or codebase into a single evidence-traceable `existing-project-analysis` (Gap
    Analysis, Technical Analysis, UX Audit, UI Audit, Architecture Report, Dependency Map,
    Improvement Roadmap, Migration Report), invoked immediately after `project-intake` for
    Existing Product/Existing Design System projects, before `business-analyst`. Never audits a
    design system's tokens/components in depth (that stays `design-intelligence-analyzer`'s),
    never recommends a technology (that stays `technology-advisor`'s), never redesigns anything.
16. `design-system-engineer` — engineers the Token/Component/Variable Architecture and
    Implementation Mapping (Style Dictionary, Storybook, Figma Variables) a design-system mandate
    (a `design-intelligence-report` Strategy/Foundation-Creation/Recovery output, or an explicit
    request) calls for. Never decides whether a system is needed (that stays
    `design-intelligence-analyzer`'s), never decides a screen's visual direction (that stays
    `ui-designer`'s), never recommends a technology stack (that stays `technology-advisor`'s).
17. `prompt-engineer` — engineers and tests the prompt layer (system/developer/user prompts,
    chains, tool calling, structured output, few-shot examples, role prompts) for an approved
    `prd` feature that itself needs an LLM/AI capability. **Never** overlaps
    `design-prompt-generator`'s mandate — that skill's four artifacts translate this framework's
    own approved artifacts for external design/code-generation tools building the product;
    `prompt-engineer`'s artifact is the prompt layer the finished product runs as one of its own
    features. The two skills never produce, consume, or reference each other's artifacts.

`skills/_foundation/` documents the shared contract shape every one of these seventeen conforms to
(`SKILL_STANDARD.md`, `SKILL_FILE_STANDARD.md`, and the rest); this document explains how they
relate to each other, not what each one's contract looks like internally.

## Pipeline Shape

```
User
  ↓
Orchestrator
  ↓
Project Intake
  ↓
Workflow Selection
  ↓
Constitution Check
  ↓
Workflow Execution
  ↓
Audit Agent
  ↓
Approval Agent
  ↓
Human Approval
  ↓
Project Lifecycle Manager
  ↓
Continue
```

Concretely: `orchestrator` receives the raw request and assigns `project-intake`, which classifies
it into one of eight canonical project types. `orchestrator` selects the matching workflow
(Workflow Selection) and validates that workflow's gate list against `PROJECT_CONSTITUTION.md`
Section 6 (Constitution Check, recording a `constitution-check` artifact). Workflow Execution then
sequences `business-analyst` → `product-manager` (Product), `ux-researcher` → `ux-architect`
(UX), `ui-designer` (UI) — with `design-intelligence-analyzer` and `technology-advisor` feeding in
as needed. Once `ui-specification` is approved, `design-prompt-generator` transforms it into a
`design-generation-prompt` (a non-gated transformation step, not a governed decision), which
`ui-designer` then consumes when populating the Figma Hand-Off package (Handoff). Once a
workflow's terminal artifact is ready, `project-delivery-generator` compiles whichever
already-approved source artifacts the project produced into one `project-delivery-package` — also
not a governed decision, but independently audited for source traceability before being presented
to the human. Every one of the five governed gates (Business Analysis, Product Management, UX
Research, UX Architecture, UI Specification) routes through Audit Agent, then Approval Agent,
then Human Approval, then Project Lifecycle Manager records the outcome, before the workflow
continues. See `skill-dependency-map.md` for the full graph and `workflow-map.md` for how the six
project types and partial-scope requests select a specific path through it.

## Six Governing Facts About How This System Behaves

1. **Skills are independent contracts.** Each of the seventeen skills above is a self-contained
   Markdown/JSON definition with its own `RESPONSIBILITIES.md`, `INPUT_CONTRACT.md`,
   `OUTPUT_CONTRACT.md`, and the rest of the file set `skills/_foundation/SKILL_FILE_STANDARD.md`
   requires. No skill's behavior is defined by, or dependent on reading, another skill's internal
   files — only the artifacts routed to it.
2. **Orchestrator mediates execution.** No skill invokes another skill directly, under any
   circumstance. Every handoff — including into and out of `audit-agent` and `approval-agent` — is
   mediated by `orchestrator`'s `task-assignment` artifact. See `skill-dependency-map.md`'s
   Invocation Rule.
3. **A Constitution Check precedes workflow execution.** Once `orchestrator` selects a workflow
   (Workflow Selection), and before it assigns the first domain skill, it validates that
   workflow's gate list against `PROJECT_CONSTITUTION.md` Section 6 and records the result as a
   `constitution-check` artifact (`skill-manifest.json`'s `artifact_governance.constitution-check`;
   `skills/_foundation/CONSTITUTION_CHECK_STANDARD.md`; registered in
   `artifacts/registry/artifact-registry.json`). A `pass` result allows Workflow Execution to
   begin; a `fail` result blocks it and escalates to the human. This is a structural check of the
   *workflow shape*, not the artifact content `audit-agent` checks at each gate — the two are
   complementary, not redundant. Specified in `orchestrator/DECISION_RULES.md` (the rule) and
   `orchestrator/WORKFLOW.md` (Step 0, the execution sequence).
4. **Audit happens before approval.** Per `PROJECT_CONSTITUTION.md` Principle 4, no artifact
   reaches a human approval gate before `audit-agent` has run an independent, evidence-cited pass
   against the producing skill's own `REVIEW_CRITERIA.md`/`QUALITY_CHECKLIST.md`. `audit-agent`
   never fixes what it finds — it reports; a `fail` verdict routes the artifact back to the
   producing skill rather than proceeding to Approval Agent (`orchestrator/DECISION_RULES.md`'s
   Audit Escalation rule; `orchestrator/WORKFLOW.md` Steps 6.1–6.2). Every
   `workflows/*/workflow.json` file encodes this ordering via its `lifecycle_stages` field (stage
   3, before stage 4's Approval Agent Package) — see `workflow-map.md`.
5. **Human owns final approval.** Per Principle 3 and Principle 5, no skill — including
   `approval-agent` — may approve an artifact on a human's behalf, infer an outcome from silence,
   or round a conditional response up to an unconditional one. `approval-agent` assembles the
   package and structures the decision (`orchestrator/WORKFLOW.md` Steps 6.3–6.5); only the human
   renders it.
6. **Lifecycle Manager records decisions.** `project-lifecycle-manager` is the system's persistent
   ledger: every approval outcome (`approval-decision`, from `approval-agent`) is logged into
   `approval-log` (`orchestrator/WORKFLOW.md` Step 6.6); every accepted/rejected
   `technology-recommendation` and every resolved conflict becomes a `decision-record-<n>`. No
   other skill keeps its own independent long-term copy of this history (see each skill's
   `MEMORY_RULES.md`).

## Four Governance Layers

1. **`workflows/`** — named, reusable execution paths through the skill roster. A workflow is not
   a new skill; it is a documented sequencing of existing skills for a recognizable situation
   (new product, existing PRD, existing product, redesign, feature request, UX-only, UI-only,
   Figma-hand-off-only). Every `workflows/*/workflow.json` file implements the governed lifecycle
   (`lifecycle_stages` on every step; `audit-agent`/`approval-agent` invocation at every gate; the
   five gates — Business Analysis, Product Management, UX Research, UX Architecture, UI
   Specification — for full-pipeline workflows, correctly reduced for partial-scope ones) — see
   `workflow-map.md`. `orchestrator`'s own execution logic (`WORKFLOW.md`/`DECISION_RULES.md`)
   implements the same lifecycle end to end: Constitution Check (Step 0), the five mandatory
   gates, and the Audit Agent → Approval Agent → Human Approval → Project Lifecycle Manager
   sequence at Step 6. In every workflow that reaches an approved `ui-specification`,
   `design-prompt-generator` now runs as one additional, non-gated step between that gate and the
   Figma Hand-Off packaging step — the gate count itself is unchanged (still five, four, one, or
   zero per workflow, exactly as before). In six of the eleven workflows (`new-product`,
   `existing-product`, `redesign`, `feature-request`, `ui-only`, `figma-handoff`),
   `project-delivery-generator` then runs one further additional step after the workflow's
   terminal artifact, compiling `project-delivery-package` — also not a gate, but the one step in
   the system that pairs `audit_required: true` with `approval_required: false`, per its own
   registry entry. `existing-prd` and `ux-only` were not wired in this phase — see
   `docs/reports/project-delivery-generator-implementation-report.md` for the disclosed scoping decision.
2. **`artifacts/registry/`** — the catalog of every artifact family any skill produces, with
   producer/consumer/version/schema pointers and governance metadata
   (`approval_required`/`audit_required`/`blocking`/`review_stage`/`approval_stage`), so a
   contributor or a host model can discover what exists and how it is governed without reading
   all seventeen skills' `OUTPUT_CONTRACT.md` files individually. 31 artifact families, including
   `audit-report`, `approval-package`, `approval-decision`, `constitution-check`,
   `design-generation-prompt`, and its three conditional derivatives (`figma-design-prompt`,
   `implementation-context`, `component-generation-guide`).
3. **`architecture/`** (this folder) — human-readable explanation of how the pieces relate:
   skill dependencies, workflow selection, artifact flow. Synchronized to match the current
   `skills/` and `workflows/` implementation as of this revision.
4. **`extensions/`** — the sanctioned surface for adding custom skills, workflows, playbooks, or
   knowledge packs without modifying the core system.

`PROJECT_CONSTITUTION.md` states the immutable principles all of the above must respect.
`reports/archive/repository-tree.md` is the map of the whole repository.

## Documentation Currency

This is the fifth revision of this document, synchronized with the current state of `skills/`
and `workflows/` (Phase 4.2.4 — Project Delivery Generator Implementation, following the
`design-prompt-generator` integration completed in Phase 4.1.3.2/4.1.4). It:

- Does **not** change any pre-existing skill's responsibilities, files, or logic (`ui-designer`
  and `orchestrator` were touched only for the additive, authorized wiring described in
  `docs/reports/project-delivery-generator-implementation-report.md`).
- **Does** describe one newly-admitted skill and artifact this revision itself introduces:
  `project-delivery-generator` and `project-delivery-package`, added in this same phase per
  `PROJECT_CONSTITUTION.md` Section 7/Section 8, following the impact analysis
  (Phase 4.2.1), governance decision (Phase 4.2.2), and implementation plan (Phase 4.2.3) that
  preceded it.
- Does **not** modify any existing workflow's gate structure — it describes the additive,
  non-gated step `workflows/*/workflow.json` now carries in six of eleven workflows.
- **Does** state, as current fact rather than as a future target, that `orchestrator`'s own
  execution logic (`WORKFLOW.md`, `DECISION_RULES.md`) implements the Constitution Check and the
  full Audit → Approval → Human Approval → Project Lifecycle Manager sequence — this is the
  system's actual, current behavior as specified in those files, not a plan.
- **Does** state, as current fact, that `design-prompt-generator` is wired into seven of the
  eleven workflows (all but `ux-only`, `design-system-only`, `migration`, and
  `prompt-engineering-only`) as a non-gated transformation step between the UI
  Specification gate and Figma Hand-Off packaging — this is the system's actual, current behavior
  per each workflow's `workflow.json`, not a plan.

## CLI Specification Layer (Phase 0.5)

`runtime/cli/` is a complete, concrete specification for a future `ai-team` command-line
interface — the Initialization Wizard, Project Bootstrap system, automatic workflow selection
(reusing this document's own Selection Logic, never re-deriving it), and three CLI-generated
files (`project-context.yaml`, `workflow-plan.yaml`, `runtime-state.json`) with JSON Schemas and
worked examples. Phase 0.5.5 added `project.manifest.json`, the canonical per-project identity
record (`runtime/cli/project-manifest.md`), read by `ai-team open`/`status` before the three
generated files above. **Nothing in it is executable** — consistent with every other file under
`runtime/`, it is a specification for a future implementer, not a shipped tool. It changes no
skill's responsibility, no artifact's ownership, and no Constitution principle; `orchestrator`
remains the sole authority over workflow selection and skill sequencing. See `runtime/cli/
README.md` for its full boundary statement.

## Entry Layer (Phase 0.6)

`entry-layer/` is a specification, same non-executable tier as `runtime/cli/`, sitting in front of
the CLI: the bridge between a human's raw, unstructured request and `ai-team start`
(`runtime/cli/CLI_REFERENCE.md`'s Entry category). It converts free text into a structured
`entry_request` object — a **recommendation**, never a decision. `entry-layer/` is explicitly not
one of the 17 roster skills (no `SKILL.md`, not in `skills/index.json`) and explicitly does not
duplicate `project-intake`'s authoritative classification or `orchestrator`'s sole authority over
workflow selection — see `entry-layer/RESPONSIBILITIES.md`'s non-overlap statement. Updated
architecture flow:

```
User (raw request)
  -> Entry Layer (entry-layer/, recommendation only)
  -> AI Team CLI (ai-team start / ai-team init)
  -> Project Manifest (project.manifest.json, owned by the CLI, unchanged by this addition)
  -> Project Context (project-intake's classification, authoritative, final)
  -> Orchestrator (sole authority over workflow selection, unchanged)
  -> Workflow -> Skills -> Artifacts
```

This phase modifies no skill's responsibility, no artifact's ownership, and no Constitution
principle. Runtime, State Machine, Event Bus, and Policy Engine remain unimplemented and untouched
by this phase — Phase 1 (below) specifies the last three of those; none is executable yet.

## Runtime Engine Specification (Phase 1)

`runtime/engine/` completes the Runtime specification series (the five root-level
`runtime-*.md` design documents) into ten named modules — State Machine, Execution Context Store,
Gate Engine, Event Router, Policy Engine, Validator, Artifact Lifecycle Manager, Execution Logger,
Recovery Manager, Runtime API — plus the canonical execution-state, artifact-lifecycle
(four-value: `draft`/`in_review`/`approved`/`superseded`), five-gate, four-outcome-approval,
four-event, and validation-pipeline models a future implementation in any language can build
against. **Nothing under `runtime/engine/` is executable and no implementation language is
chosen** — consistent with every other document under `runtime/`. Runtime sits as a mediation
layer between `orchestrator`'s decisions and everything they touch:

```
Orchestrator (decides) -> Runtime (validates, records, blocks, or permits — never originates)
   -> Skills (produce artifacts)
```

Updated architecture flow, appending Runtime to the Phase 0.6 diagram above:

```
User -> Entry Layer -> AI Team CLI -> Project Manifest -> Project Context
   -> Orchestrator -> Workflow -> Skills -> Artifacts
   -> Runtime (specified, Phase 1 — validates every state change; not implemented, no code exists)
```

Runtime does not create artifacts, make business decisions, replace `orchestrator`, or replace
workflows — it validates, coordinates, tracks execution, enforces contracts, manages state,
manages approvals, and routes events. This phase modifies no skill's responsibility, no workflow's
execution logic, no artifact's ownership, and no Constitution principle; it changed only stale
skill/workflow/artifact/project-type counts in the pre-existing `runtime/` documents (14→17
skills, 8→11 workflows, 16→31 artifacts, six→eight project types, 18→20 contract files), disclosed
in full in `reports/phase-1/phase-1-runtime-implementation-report.md`. See `runtime/engine/README.md` for its full
boundary statement.
