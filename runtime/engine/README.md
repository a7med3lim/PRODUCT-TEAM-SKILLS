# Runtime Engine Specification (Phase 1)

**Specification only. No runtime code exists.** This directory does not introduce a language,
storage technology, or API shape — it organizes and completes the already-approved Runtime design
(`reports/archive/runtime-architecture-blueprint.md`, `reports/archive/runtime-contract-design.md`, `reports/archive/runtime-foundation-alignment.md`,
`reports/archive/runtime-persistence-model.md`, `reports/archive/runtime-transformation-plan.md`, all at the repository root) into
the ten named modules this phase's mission requires, plus the canonical state/artifact-lifecycle/
gate/approval/event/validation/persistence models a future implementation in any language can
build against without making a single architectural decision of its own.

**Nothing in this directory redesigns anything.** Every rule, invariant, and boundary stated here
already exists in the five root-level `runtime-*.md` documents; this directory's job is
organization, completion (naming the four modules those documents implied but never gave their
own page — see `modules/README.md`), and connecting the already-approved design to the
already-implemented CLI/Entry Layer/Project Manifest layers built in Phases 0.5–0.8. Where this
phase found a genuine gap (the Runtime API surface — Section "What This Phase Adds," below), it is
disclosed as new content, never silently blended with the pre-existing six contracts.

## What Runtime Is (restated, not redefined)

> Runtime is a **mediation layer** between the Orchestrator's decisions and everything those
> decisions touch. Every action that would change project state passes through Runtime's checks
> before it is treated as having actually happened. Runtime itself proposes nothing.
> — `reports/archive/runtime-architecture-blueprint.md` Section 1

Runtime does **not**: create artifacts, make business decisions, replace `orchestrator`, or
replace workflows. Runtime **only**: validates, coordinates, tracks execution, enforces contracts,
manages state, manages approvals, routes events. See `../../reports/archive/runtime-contract-design.md`'s Runtime
Authority Contract (Contract 5) for the complete, binding MAY/MUST NEVER list this restates.

## Contents

- **[`ARCHITECTURE.md`](./ARCHITECTURE.md)** — the mediation-layer diagram, component boundaries,
  and the Orchestrator/Skill/Human integration boundaries, restated from
  `reports/archive/runtime-architecture-blueprint.md` with the ten-module structure layered on top.
- **[`RUNTIME_STATE.md`](./RUNTIME_STATE.md)** — the canonical execution state model (Persistence
  Model 1), already partially instantiated by `runtime/cli/schemas/runtime-state.schema.json`.
- **[`ARTIFACT_LIFECYCLE.md`](./ARTIFACT_LIFECYCLE.md)** — the four-value status lifecycle
  (`draft → in_review → approved → superseded`), no additional values.
- **[`GATE_MODEL.md`](./GATE_MODEL.md)** — the five mandatory gates, exactly as approved.
- **[`APPROVAL_MODEL.md`](./APPROVAL_MODEL.md)** — the four-value approval-agent outcome
  vocabulary, exactly as approved.
- **[`EVENT_MODEL.md`](./EVENT_MODEL.md)** — the four canonical events, no new event names.
- **[`VALIDATION_PIPELINE.md`](./VALIDATION_PIPELINE.md)** — the Validator → Policy → Gate →
  Execution sequence every task must pass.
- **[`PERSISTENCE.md`](./PERSISTENCE.md)** — how the six persistence models in
  `reports/archive/runtime-persistence-model.md` map onto the ten modules below, and onto the CLI's existing
  generated files.
- **[`modules/`](./modules/)** — one specification page per Runtime module (10 pages).
- **[`schemas/`](./schemas/)** — JSON Schemas for every Runtime-owned record type (event, gate
  record, artifact runtime record, lock, retry/recovery record) — schemas, not code. The state
  schema is not duplicated here; it is `runtime/cli/schemas/runtime-state.schema.json`, reused
  directly (see `RUNTIME_STATE.md`).
- **[`examples/`](./examples/)** — worked JSON instances showing an event and its resulting state
  changes, for a human or future implementer to check their own understanding against.

## What This Phase Adds (disclosed, not blended with the six pre-existing contracts)

The five root `runtime-*.md` documents specify **six contracts** (State Machine, Gate, Event,
Execution Context, Runtime Authority, Validation) and **six modules** (Validator, State Machine,
Gate Engine, Event Router, Execution Context Store, Policy Engine) plus two boundary layers
(Adapter Layer, Workspace/Output Layer absorbing the prior `runtime-components.md`'s 10
components). This phase's mission names **ten** modules. Reconciling the two, without inventing
any new rule:

| This phase's module | Relationship to already-approved design |
|---|---|
| State Machine | Unchanged — `reports/archive/runtime-contract-design.md` Contract 1, `reports/archive/runtime-architecture-blueprint.md` Section 3. |
| Execution Context Store | Unchanged — Contract 4, Section 3. |
| Gate Engine | Unchanged — Contract 2, Section 3 (absorbs Approval Manager). |
| Event Router | Unchanged — Contract 3, Section 3. |
| Policy Engine | Unchanged — Contract 5, Section 3. Now explicitly reads Project Manifest too (see `modules/05-policy-engine.md`'s Policy Inputs note — additive, not a boundary change). |
| Validator | Unchanged — Contract 6, Section 3. |
| **Artifact Lifecycle Manager** | **Named explicitly for the first time.** Already implicit — `reports/archive/runtime-persistence-model.md` Model 2 (Artifact Runtime Record) is exactly this module's owned state; it applies the State Machine Contract specifically to artifacts, the way `runtime-components.md`'s old "Artifact Manager" component did before the blueprint folded it into State Machine + Validator. This module gives that application its own page, per this phase's explicit module list. |
| **Execution Logger** | **Named explicitly for the first time.** Already implicit — `reports/archive/runtime-persistence-model.md` Model 4 (Event Store) is this module's owned state; it is the executable successor to `runtime-components.md`'s old "History Manager" component, which the blueprint's Section 3 absorption table never explicitly re-homed (a real gap this phase closes, not a redesign — see `modules/08-execution-logger.md`). |
| **Recovery Manager** | **Named explicitly for the first time.** Already implicit — `reports/archive/runtime-persistence-model.md` Models 5 (Lock) and 6 (Retry/Recovery), and the "Recovery Strategy" column present throughout `runtime-components.md` and `error-handling.md`'s conditions, were previously scattered rather than owned by one named module. |
| **Runtime API** | **New — the one genuinely new specification this phase contributes.** `reports/archive/runtime-architecture-blueprint.md` Sections 7–8 already describe the Orchestrator/Skill interaction boundary informally; this module formalizes it as a named, technology-agnostic operation set (what Runtime exposes, not how it's called) — see `modules/10-runtime-api.md`. |

No contract, invariant, gate count, approval vocabulary, event set, or state count changes by this
reconciliation — only the page structure changes, per this phase's explicit ten-module
requirement.

## Boundary Statement

Consistent with every other document in `runtime/`: **nothing under this directory is
executable**, no implementation language is chosen or implied anywhere in it, and no file outside
`runtime/engine/` (and the small set of stale-count corrections disclosed in
`reports/phase-1/phase-1-runtime-implementation-report.md`) was modified to produce it. `PROJECT_CONSTITUTION.md`,
`skills/orchestrator/*`, every `workflows/*/workflow.json`, and the five root `runtime-*.md`
contract/blueprint/persistence/alignment/transformation documents are unmodified — this directory
reads them as fixed, approved input.
