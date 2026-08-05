# Runtime Migration Mechanics

How to execute a migration `COMPATIBILITY.md`'s rules require — the *how*, given that document's
*whether/when*. **Still specification only: no migration tool, script, or code is described below,
only the procedure a future implementation must follow.**

## When a Migration Is Required

Per `COMPATIBILITY.md`: any Major-classified Runtime change that would invalidate an
already-valid schema instance, state record, or artifact. Never required for Patch; only
sometimes for Minor (an additive Minor change requires no migration by definition, since nothing
existing becomes invalid — if a proposed Minor change seems to need one, it is misclassified as
Minor and must be re-proposed as Major).

## Schema Migration Procedure

1. **Author an explicit field mapping.** For every field the new schema removes, renames, or
   re-types, state the old name/shape and the new name/shape, plus a default or derivation rule
   for any newly-required field a pre-existing record won't have.
2. **Validate the mapping is total.** Every valid instance of the old schema must have a defined
   path to a valid instance of the new schema — an unmapped case is not a migration, it's a data
   loss the Impact Analysis must surface explicitly (`CHANGE_MANAGEMENT.md`'s Major Impact
   Analysis requirement).
3. **Never mutate a record in place as the migration mechanism.** Per
   `runtime/engine/PERSISTENCE.md`'s append-only invariant: a migrated record is a **new**
   record, referencing the one it supersedes (the same `supersedes`-pointer pattern already
   established for `approval-log` corrections and superseded artifact versions) — never an
   in-place field rewrite of history.
4. **The old schema version remains valid for reading historical records indefinitely.** A schema
   migration changes what new records must look like; it never requires re-validating or
   discarding old records that were valid when written — this is what makes "rebuild state from
   history" (`PERSISTENCE.md` Section 8) still work after a migration.

## State Migration Procedure

1. **Confirm the project is at rest** (`COMPATIBILITY.md`'s State Migration Rule 2) — no
   in-flight operation, no held lock. A migration attempted against an active run is refused,
   mirroring the Recovery Manager's own lock-expiration posture (`runtime/engine/modules/
   09-recovery-manager.md`): the interrupted state is never assumed migratable mid-operation.
2. **Apply the Schema Migration Procedure, above, to the state record specifically** —
   `runtime-state.json` (or its future Model 2–6 siblings) is migrated the same way any other
   schema-bound record is: new record, old one retained and marked superseded, never edited in
   place.
3. **Re-derive, never hand-edit, the migrated record's `execution_state`.** Per
   `runtime/engine/RUNTIME_STATE.md`'s Authority Invariant, the migrated record's live-state
   fields must be re-derived from the Event Store (Model 4) replay, not manually reconstructed —
   this is the same "state can be rebuilt from history" guarantee applied to the migration moment
   itself, the strongest test that guarantee actually holds.

## Artifact Migration Procedure

**No new procedure — this is `skills/_foundation/ARTIFACT_STANDARD.md`'s existing new-version
rule, restated for clarity in the migration context:** a Runtime schema change affecting an
artifact's tracking-field shape does not migrate the artifact's *content* at all (Runtime never
touches artifact content, per `runtime/engine/ARCHITECTURE.md`'s storage boundary) — it only
affects the Artifact Runtime Record (Model 2) tracking that content, which follows the State
Migration Procedure above, applied to Model 2 specifically. The artifact's own `.md`/`.json` pair
is untouched by any Runtime migration, ever.

## Rollback

**No rollback mechanism is specified.** Per `COMPATIBILITY.md`'s State Migration Rule 3
("forward-only, no downgrade path") and `PERSISTENCE.md`'s append-only invariant, a migration is
not reversed by "undoing" it — if a Major change's migration proves wrong, the correct response is
a **new** Major change (with its own Impact Analysis, Approval, and forward migration) that
restores the desired shape, itself producing a new, forward-compatible record. This is a
deliberate consequence of the append-only design, not an oversight: an actual rollback mechanism
would require in-place history rewriting, which every persistence invariant in
`runtime/engine/PERSISTENCE.md` already forbids.

## Validation After Migration

A migration is not complete until it passes the same four Validation Gates
(`CHANGE_MANAGEMENT.md`) as any Major change, applied specifically to the migrated records:
contract validation (migrated records validate against the new schema), boundary validation (no
`boundary_never` rule newly violated by the migration itself), dependency validation (the
migration didn't introduce a reference to a since-removed field/module), documentation validation
(the migration is documented in the Major change's Release notes, per `VERSIONING.md`).

## Related

- [`COMPATIBILITY.md`](./COMPATIBILITY.md) — the rules that determine *when* a migration is
  required and what it must preserve.
- [`CHANGE_MANAGEMENT.md`](./CHANGE_MANAGEMENT.md) — the lifecycle stage (Implementation
  Specification) a migration plan is authored within.
- [`../runtime/engine/PERSISTENCE.md`](../runtime/engine/PERSISTENCE.md) — the append-only and
  rebuild-from-history invariants every procedure above depends on.
