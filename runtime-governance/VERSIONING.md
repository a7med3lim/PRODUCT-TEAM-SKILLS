# Runtime Versioning

Extends `skills/_foundation/VERSIONING_STANDARD.md`'s existing semver model
(`MAJOR.MINOR.PATCH`, three independent levels already established for skill contracts and the
repository as a whole) with the levels Runtime's own specification requires. **Same semver
semantics throughout — this document adds levels, it does not invent a new versioning scheme.**

## The Five Version Types

| Version type | What it tracks | Where recorded |
|---|---|---|
| **Runtime version** | `runtime/engine/`'s specification as a whole — the ten modules and their integration | New: `runtime/engine/VERSION.md` (to be created at first Release, per `CHANGE_MANAGEMENT.md`'s lifecycle — does not exist yet, since `runtime/engine/` has had no governed change since Phase 1) |
| **Contract version** | Each of the six contracts (`reports/archive/runtime-contract-design.md`'s State Machine, Gate, Event, Execution Context, Runtime Authority, Validation) independently | Per-contract, inside `reports/archive/runtime-contract-design.md`'s own section headers once a contract changes for the first time (not yet needed — all six are at their Phase 1 baseline) |
| **Schema version** | Each JSON Schema in `runtime/engine/schemas/` plus the reused `runtime/cli/schemas/runtime-state.schema.json` | The schema's own `$id`/a new `version` field, added at first Release (JSON Schema draft 2020-12 has no built-in version field; this repository's convention is an explicit `"version"` sibling key, matching `skill-manifest.json`'s pattern) |
| **Workflow version** | A `workflow.json`'s own shape (`execution_order`, `generated_artifacts`, gate list) | **Currently absent** — no `workflows/*/workflow.json` carries a `version` field today (confirmed by direct inspection). This is a disclosed, pre-existing gap, not something this phase fixes (fixing it would mean editing `workflow.json`, barred by every phase's standing instruction) — `CHANGE_MANAGEMENT.md`'s Major classification requires an Impact Analysis to note this gap explicitly whenever a workflow-shape change is proposed, until a future phase adds the field |
| **Artifact version** | A specific artifact *instance*'s version (e.g. `prd` v1 vs. v2 for one project) | Already fully specified — `skills/_foundation/ARTIFACT_STANDARD.md`'s `version` tracking field, unrelated to and independent of the four version types above (an artifact instance's version has nothing to do with which Runtime/Contract/Schema/Workflow version produced it, though `runtime/engine/PERSISTENCE.md` Model 2 does record which schema an instance was validated against) |

## Relationships Between the Five

```
Runtime version (whole spec)
   composed of
Contract versions (6, independent)
   +
Module pages (10, versioned implicitly via Runtime version — no separate module-version
   tracked, since a module page is a view into a contract + persistence model, not its own
   independently-versioned unit)
   +
Schema versions (5 + 1 reused, independent)

Workflow version (per workflow.json) -- orthogonal, not composed into Runtime version;
   Runtime enforces whatever gate/state shape a workflow declares, it does not version workflows

Artifact version (per artifact instance) -- orthogonal, tracked per project run, never
   composed into any of the above
```

**Why modules don't get their own version number:** a module page (`runtime/engine/modules/
01-*.md` through `10-*.md`) is a *presentation* of a contract or persistence model, not an
independently-changeable unit — per `runtime/engine/README.md`'s own reconciliation table, six of
the ten modules are direct contract mappings and the other four are persistence-model
applications. Versioning a module separately from the contract/model it presents would create two
numbers for one underlying fact, exactly the kind of duplicated-state risk `runtime-governance`
exists to prevent (see `COMPATIBILITY.md`'s "single source of truth" principle).

## Increment Rules (per level, semver semantics)

| Level | Patch | Minor | Major |
|---|---|---|---|
| Runtime version | A Patch-classified change anywhere in `runtime/engine/` | A Minor-classified change anywhere in `runtime/engine/` | A Major-classified change anywhere in `runtime/engine/` |
| Contract version | Wording/citation fix within that contract's section | A new invariant added to that contract without breaking an existing one | A contract's state/gate/event/outcome count or boundary changes |
| Schema version | Description-only edit (per `runtime/cli/schemas/project.manifest.schema.json`'s Phase 1.2 precedent) | A new optional field added | A required field added/removed/renamed, or a `const`/`enum` value changes |
| Workflow version | N/A until the field exists (see above) | N/A until the field exists | N/A until the field exists |
| Artifact version | N/A — governed entirely by `ARTIFACT_STANDARD.md`, unchanged by this document | N/A | N/A |

**Runtime version increments by the highest classification of any change since its last Release** —
a single Patch-classified change in one contract does not, by itself, force a Runtime Minor bump;
but if any change since the last Release was Minor or Major, the Runtime version bumps to match the
highest one, even if other concurrent changes were smaller (matching `skills/_foundation/
VERSIONING_STANDARD.md`'s existing precedent for skill contract versioning, applied here at the
Runtime-specification level).

## Related

- [`skills/_foundation/VERSIONING_STANDARD.md`](../skills/_foundation/VERSIONING_STANDARD.md) —
  the parent pattern this document extends.
- [`CHANGE_MANAGEMENT.md`](./CHANGE_MANAGEMENT.md) — Release is the lifecycle stage that triggers
  a version increment.
- [`COMPATIBILITY.md`](./COMPATIBILITY.md) — what a Minor vs. Major version bump implies for
  existing callers.
