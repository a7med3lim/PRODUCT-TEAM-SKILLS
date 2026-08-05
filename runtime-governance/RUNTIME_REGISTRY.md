# Runtime Registry

The single catalog of every governed Runtime component — modules, contracts, and schemas — with
the metadata `CHANGE_MANAGEMENT.md`'s Impact Analysis and Architecture Review stages check
against. Modeled directly on `artifacts/registry/artifact-registry.json`'s existing pattern
(one registry, one canonical entry per governed thing, machine-readable + narrative pair) applied
to Runtime's own internal components rather than the product pipeline's artifacts.

## Required Metadata

| Component type | Required fields |
|---|---|
| **Module** | `module_id`, `name`, `owns` (which contract/persistence model), `spec_file`, `dependencies`, `version` |
| **Contract** | `contract_id`, `name`, `source` (section in `reports/archive/runtime-contract-design.md`), `version` |
| **Schema** | `schema_id`, `file`, `models` (which persistence model it instantiates), `version` |

A future entry (a new module, contract, or schema admitted via `CHANGE_MANAGEMENT.md`'s Major
classification) is incomplete and may not be admitted without all required fields for its type —
the same "floor, not ceiling" posture `PROJECT_CONSTITUTION.md` Section 8 (Extension Rules)
already applies to admitting a new skill, applied here to admitting a new Runtime component.

## Modules (10)

| ID | Name | Owns | Dependencies |
|---|---|---|---|
| 1 | State Machine | Contract 1 | Validator (06) |
| 2 | Execution Context Store | Contract 4, Persistence Model 1 | State Machine (01) |
| 3 | Gate Engine | Contract 2, Persistence Model 3 | Artifact Lifecycle Manager (07), Policy Engine (05), Event Router (04) |
| 4 | Event Router | Contract 3 | Validator (06) |
| 5 | Policy Engine | Contract 5 | none |
| 6 | Validator | Contract 6 | none |
| 7 | Artifact Lifecycle Manager | Persistence Model 2 | Validator (06), State Machine (01) |
| 8 | Execution Logger | Persistence Model 4 | Event Router (04), Artifact Lifecycle Manager (07), Gate Engine (03) |
| 9 | Recovery Manager | Persistence Models 5, 6 | Execution Context Store (02), Gate Engine (03), Execution Logger (08) |
| 10 | Runtime API | Surface over Contracts 1–6 | none |

All 10 at version `1.0.0` (Phase 1 baseline — no governed change since). Dependency graph
confirmed a clean DAG (no cycle) as of `reports/phase-1/phase-1-runtime-implementation-report.md`'s validation —
`CHANGE_MANAGEMENT.md`'s Dependency Validation gate re-confirms this on every future Minor/Major
change, not just once.

## Contracts (6)

| ID | Name | Source |
|---|---|---|
| 1 | State Machine Contract | `reports/archive/runtime-contract-design.md` Section 1 |
| 2 | Gate Contract | `reports/archive/runtime-contract-design.md` Section 2 |
| 3 | Event Contract | `reports/archive/runtime-contract-design.md` Section 3 |
| 4 | Execution Context Contract | `reports/archive/runtime-contract-design.md` Section 4 |
| 5 | Runtime Authority Contract | `reports/archive/runtime-contract-design.md` Section 5 |
| 6 | Validation Contract | `reports/archive/runtime-contract-design.md` Section 6 |

All 6 at version `1.0.0` (Phase 1 baseline).

## Schemas (6 — 5 owned, 1 reused)

| ID | File | Instantiates |
|---|---|---|
| `runtime-event` | `runtime/engine/schemas/runtime-event.schema.json` | Persistence Model 4 (Event Store) |
| `gate-record` | `runtime/engine/schemas/gate-record.schema.json` | Persistence Model 3 (Gate Record) |
| `artifact-runtime-record` | `runtime/engine/schemas/artifact-runtime-record.schema.json` | Persistence Model 2 (Artifact Runtime Record) |
| `lock-record` | `runtime/engine/schemas/lock-record.schema.json` | Persistence Model 5 (Lock) |
| `retry-record` | `runtime/engine/schemas/retry-record.schema.json` | Persistence Model 6 (Retry and Recovery) |
| `runtime-state` | `runtime/cli/schemas/runtime-state.schema.json` | Persistence Model 1 — **reused directly, not owned by `runtime/engine/`** (see `runtime/engine/RUNTIME_STATE.md`) |

Five schemas at `1.0.0` (Phase 1 baseline); `runtime-state` at `1.0.0` with a Phase 0.5 baseline
and a Phase 1.2 description-only clarification (per `VERSIONING.md`'s Patch-level increment rule
for description-only schema edits).

## How This Registry Is Kept Current

Per `CHANGE_MANAGEMENT.md`'s Release stage: any Minor or Major change admitting a new module,
contract, or schema (or bumping an existing one's version) updates this registry's entry in the
same Release that ships the change — never as a separate, later catch-up pass. This is the same
discipline `docs/DOCUMENTATION_RULES.md`'s Update Responsibility section already states for the
rest of the repository's documentation, applied here to Runtime's own component catalog.

## Related

- [`../artifacts/registry/artifact-registry.md`](../artifacts/registry/artifact-registry.md) — the
  pattern this registry follows, for the product pipeline's artifacts rather than Runtime's own
  components.
- [`CHANGE_MANAGEMENT.md`](./CHANGE_MANAGEMENT.md) — the process that adds entries here.
- [`VERSIONING.md`](./VERSIONING.md) — what each entry's `version` field means and how it
  increments.
