# Runtime Change Management

Elaborates `PROJECT_CONSTITUTION.md` Section 7's four-stage sequence (`Proposal → Review →
Approval → Implementation`) into the specific detail Runtime's own artifacts require. Every stage
below maps onto one of the Constitution's four; none replaces or reorders them.

## Change Classification

Every proposed Runtime change is exactly one of three categories, determined by what it touches —
never by how large the diff looks.

### Patch Change

**Definition:** Corrects a defect in an existing contract/module/schema description without
changing any state, gate, event, approval, or module boundary — a clarification, a fixed cross-
reference, a typo, a stale count. Nothing a caller of Runtime would need to change behavior for.

| | |
|---|---|
| **Approval requirement** | One human reviewer confirms the change is description-only (no field/enum/boundary change). No Architecture Review stage required (see the lifecycle below — Patch changes skip stage 3). |
| **Required artifacts** | A Change Proposal stating the defect and the corrected text. No Impact Analysis document required, though the proposer must still state "no impact" explicitly. |
| **Validation required** | Contract validation only (does the corrected text still match its governing contract?). Boundary/dependency/documentation validation are not required for a pure Patch, since nothing structural moved. |

### Minor Capability Change

**Definition:** Adds new, additive detail within an existing module's already-approved boundary —
a new field on an existing schema (with a default, never breaking an existing consumer), a new
worked example, a new named operation on the Runtime API that composes existing contracts without
adding a new one, an expanded predicate list in the Policy Engine that cites an already-existing
Constitution principle. **Never** a new module, a new contract, a new canonical state/gate/event/
outcome value, or a changed module boundary.

| | |
|---|---|
| **Approval requirement** | A human reviewer, informed by a completed Impact Analysis (below). Architecture Review is required but may be lightweight — confirming the addition doesn't cross into Major territory. |
| **Required artifacts** | A Change Proposal, an Impact Analysis (all 8 areas addressed, even if most are "no impact"), and an Implementation Specification (the exact MD/JSON diff proposed). |
| **Validation required** | Contract validation, boundary validation, and documentation validation. Dependency validation only if the change touches a module's declared Inputs/Outputs/Dependencies table. |

### Major Architecture Change

**Definition:** Anything Minor's exclusion list names — a new module, a new contract, a change to
the canonical four-state lifecycle/five-gate model/four-outcome vocabulary/four-event set, a
change to any module's boundary (`boundary_never` list), a change to which layer owns which state
(`runtime-governance` itself, or `runtime/engine/RUNTIME_STATE.md`'s Cross-File Authority Rule).

| | |
|---|---|
| **Approval requirement** | Two human reviewers minimum, one of whom must be the Runtime architecture owner (per `README.md`'s Ownership section) — the same "no self-approval" logic Constitution Principle 5 applies elsewhere is applied here to the review composition itself: the proposer may not be the sole approver. Full Architecture Review stage required, with an explicit Constitution Section 7 amendment check (does this change require the Constitution itself to change? If yes, halt this process and route to Section 7 directly, first). |
| **Required artifacts** | A Change Proposal, a complete Impact Analysis (all 8 areas, each substantively addressed, not defaulted to "no impact"), an Architecture Review record (citing which of the six contracts or ten modules are affected and how each remains internally consistent), an Implementation Specification, and a Migration plan (`MIGRATION.md`) if any existing schema/state/artifact shape changes. |
| **Validation required** | All four gates: contract, boundary, dependency, and documentation validation — none may be skipped or deferred. |

## The Seven-Stage Lifecycle

```
Proposal
   ↓
Impact Analysis
   ↓
Architecture Review        <- skipped for Patch changes
   ↓
Approval
   ↓
Implementation Specification
   ↓
Validation
   ↓
Release
```

Mapped onto Constitution Section 7's four stages:

| This lifecycle | Constitution Section 7 stage |
|---|---|
| Proposal | Proposal |
| Impact Analysis, Architecture Review | Review |
| Approval | Approval |
| Implementation Specification, Validation, Release | Implementation |

**1. Proposal** — states the change, its classification (Patch/Minor/Major, self-assessed by the
proposer, confirmed or corrected during Review), and the specific file(s) it would touch.

**2. Impact Analysis** — evaluates the proposed change against all 8 areas below (see "Impact
Analysis" section). Required in full for Minor and Major; a one-line "no impact, because..."
per area is the minimum acceptable content even for Patch-adjacent Minor changes.

**3. Architecture Review** — a human (Minor) or two humans including the architecture owner
(Major) examines the Impact Analysis against every one of Runtime's six contracts
(`reports/archive/runtime-contract-design.md`) and confirms no `boundary_never` rule is violated by any of the ten
modules. Skipped for Patch changes (Section "Change Classification," above).

**4. Approval** — a human decision, recorded per Constitution Section 6, extended here: the
approval record states the change's classification and confirms every required artifact
(Section "Change Classification") is present. No change proceeds to Implementation Specification
without this record existing.

**5. Implementation Specification** — the approved change is written into the actual `runtime/`
files (still specification-only — MD/JSON, no code) as a concrete diff, not merely described.

**6. Validation** — all Validation Gates required for the change's classification (Section
"Validation Gates," below) must pass before Release.

**7. Release** — the change is merged into the canonical `runtime/`/`runtime-governance/`
documents, its version numbers incremented per `VERSIONING.md`, and — for Major changes only — a
`phase-N-*-report.md`/`.json` pair documenting it, matching this repository's established pattern
for every architectural phase to date.

## Impact Analysis

Every Runtime change, at Minor classification or above, must evaluate impact on all 8 areas below.
"No impact" is an acceptable answer for any area, but it must be stated, not omitted.

| Area | What to check |
|---|---|
| **Constitution** | Does this change require a new or reinterpreted principle? (If yes: halt, this is out of Runtime governance's authority — route to `PROJECT_CONSTITUTION.md` Section 7 first, per Major's approval requirement above.) |
| **Orchestrator** | Does this change alter what Orchestrator may decide, or what Runtime enforces on Orchestrator's proposals? (Per `runtime/engine/ARCHITECTURE.md`'s Orchestrator Integration Boundary — must remain unchanged by any Runtime-governance-approved change; a change requiring this boundary to move is itself a Constitution-Section-7-level change, not a Runtime one.) |
| **Entry Layer** | Does this change affect `entry-layer/`'s recommendation surface or its non-authority over classification? (Entry Layer precedes Runtime's engagement entirely — most changes have no impact here by construction.) |
| **CLI** | Does this change alter any `runtime/cli/CLI_REFERENCE.md` command's behavior or its Runtime Engine mapping (`start`/`intake`/`init`/`create`/`open`/`status`/`continue`)? |
| **Skills** | Does this change alter what any skill's `INPUT_CONTRACT.md`/`OUTPUT_CONTRACT.md` must supply, or `skills/orchestrator/RESPONSIBILITIES.md`'s "Relationship to Runtime" section? |
| **Workflows** | Does this change alter any workflow's gate count, `execution_scope`, or `exit_condition` (per each workflow's "Runtime Contract (Phase 1.2)" block)? |
| **Artifacts** | Does this change alter the four-state lifecycle, the five gates, or any artifact registry governance field's meaning? |
| **Documentation** | Does this change require updating `docs/system-map/RUNTIME_MAP.md`, `docs/KNOWLEDGE_INDEX.md`, or any `runtime/engine/` cross-reference? |

## Validation Gates

Before any Runtime change is Released, the gates required by its classification (Section "Change
Classification," above) must all pass:

| Gate | Checks |
|---|---|
| **Contract validation** | The change is consistent with all six contracts in `reports/archive/runtime-contract-design.md` — no new, unowned rule; every enforcement action still traces to a specific contract. |
| **Boundary validation** | No module's `boundary_never` list is violated; Runtime still never decides, never owns business logic, never generates artifacts, never expands its own authority (per `reports/phase-1/phase-1.1-runtime-integration-audit.md`'s Check 1, re-applied here as a standing gate for every future change, not a one-time audit). |
| **Dependency validation** | The module dependency graph (`runtime/engine/modules/*.json`'s `dependencies` fields) remains a clean DAG — no circular dependency introduced (the same check `reports/phase-1/phase-1-runtime-implementation-report.md` performed once, now a standing gate for every Minor/Major change). |
| **Documentation validation** | Every new/changed rule has a corresponding MD+JSON pair (where the pairing rule in `docs/DOCUMENTATION_RULES.md` applies), and `docs/system-map/RUNTIME_MAP.md`/`docs/KNOWLEDGE_INDEX.md` are updated if the change is discoverable-by-question. |

A change failing any required gate is rejected automatically (per `README.md`'s Ownership
section) and returned to Proposal — this is not a human approval decision, it is the same
Validator/Policy Engine pattern `runtime/engine/` already specifies, applied to Runtime's own
change process.

## Change Proposal Artifact Shape

Not a new governed artifact family in `artifacts/registry/` (this directory governs Runtime's own
specification, not the product pipeline's artifact set) — a lightweight record, `.md`+`.json`
pair, living at `runtime-governance/proposals/<proposal-id>.md`/`.json` once a real proposal
exists (no example is fabricated here, since none has been proposed yet). Required fields:
`proposal_id`, `classification` (Patch/Minor/Major), `summary`, `affected_files`,
`impact_analysis` (the 8-area table), `architecture_review` (Minor/Major only),
`approval_record` (approver(s), date, classification confirmed), `validation_gate_results`.

## Related

- [`PROJECT_CONSTITUTION.md`](../PROJECT_CONSTITUTION.md) Section 7 — the parent process.
- [`VERSIONING.md`](./VERSIONING.md) — how a Released change increments version numbers.
- [`RUNTIME_REGISTRY.md`](./RUNTIME_REGISTRY.md) — the module/contract/schema metadata an Impact
  Analysis checks against.
