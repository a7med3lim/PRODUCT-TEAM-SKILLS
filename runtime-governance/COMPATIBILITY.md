# Runtime Compatibility Rules

Policy only — what must remain true for an existing caller/schema/state/artifact to keep working
across a Runtime change. `MIGRATION.md` covers the mechanics of *how* to move something that this
document's rules say must move; this document covers *whether* a change is allowed to require that
move at all, and under what version bump.

## Single Source of Truth Principle

Every compatibility rule below traces back to one invariant already established in
`runtime/engine/PERSISTENCE.md`'s Section 8 (Persistence Invariants): **state can be rebuilt from
history, and nothing may hold a fact untraceable to a prior accepted event.** Compatibility is
this same invariant applied across *time* (a schema/state shape existing before a change) instead
of across *modules* (its original scope) — a future version must still be able to explain any
past-accepted record, even one recorded under an older schema.

## Runtime Backward Compatibility Rules

1. **A Patch or Minor Runtime version change must never invalidate a record that validated
   against the prior version.** A Minor schema change may only add optional fields with defaults;
   an existing record missing the new field remains valid.
2. **A Major Runtime version change may invalidate prior records only with an accompanying
   Migration plan** (`MIGRATION.md`), never silently. Per `CHANGE_MANAGEMENT.md`'s Major
   classification, a Migration plan is a required artifact before such a change may be Approved.
3. **No compatibility rule may weaken a Runtime boundary to preserve compatibility.** If
   maintaining backward compatibility would require Runtime to infer, default, or guess at a gap
   an old record leaves (e.g. a missing `lifecycle_status` under a new required field), the
   correct resolution is a Migration (explicit, human-visible), never a Runtime-side default that
   papers over missing information — this would violate `runtime/engine/GATE_MODEL.md`'s "never
   infer, default, or time out" invariant, extended here to compatibility handling specifically.
4. **A module's `boundary_never` list may only grow (add a prohibition), never shrink (remove
   one), under Minor classification.** Removing a `boundary_never` entry is *always* Major,
   regardless of how small it looks, since it is definitionally an authority expansion —
   `reports/phase-1/phase-1.1-runtime-integration-audit.md`'s Check 1 (zero violations found) is the baseline this
   rule exists to keep true indefinitely, not just at the moment of that audit.

## Schema Migration Rules

1. **Additive-only for Minor:** a Minor schema change adds an optional field, widens an enum
   (adds a value, never removes one), or relaxes a constraint (e.g. `minLength` decreasing). It
   never removes a field, narrows an enum, or tightens a constraint that an existing valid record
   might now fail.
2. **Breaking changes require a version bump and a migration mapping:** a Major schema change
   (field removal/rename, enum value removal, constraint tightening) must ship with an explicit
   old-field → new-field mapping (`MIGRATION.md`'s Schema Migration Procedure), never a "just
   re-validate and see what breaks" posture.
3. **The four canonical enums are frozen except at Major:** the four artifact lifecycle states,
   the five gate names, the four approval outcomes, and the four event types may only change under
   Major classification, with a Constitution Section 7 amendment check first (per
   `CHANGE_MANAGEMENT.md`'s Major approval requirement) — these are the values every existing
   skill contract and workflow already depends on (`reports/archive/runtime-foundation-alignment.md`'s entire
   purpose was establishing these as the one true model; changing them casually would re-open
   exactly the drift that document exists to prevent).

## State Migration Rules

1. **`runtime-state.json` (Persistence Model 1) instances are versioned by the schema they
   validated against**, per `runtime/engine/PERSISTENCE.md` Model 2's `registry_reference`-style
   pattern extended to state records — a state record created under Schema v1.0 remains a valid
   historical record even after Schema v1.1 ships; it is never silently rewritten in place.
2. **An in-flight execution (a project mid-run) must never be migrated live.** Per
   `runtime/engine/modules/09-recovery-manager.md`'s Lock Model, a state migration is only
   performed on a project at rest (`execution_state: complete`, or explicitly paused with no
   in-flight operation) — migrating state out from under an active gate/lock would violate the
   same concurrency invariant `RUNTIME_STATE.md` already establishes.
3. **State migration is always forward-only.** There is no "downgrade" path specified — per
   `PERSISTENCE.md`'s append-only Event Store invariant, history is never rewritten, so a state
   migration produces a new, forward-compatible record; it does not attempt to reconstruct an
   older shape from a newer one.

## Artifact Migration Rules

1. **Artifact migration is already fully specified and unchanged by this document** —
   `skills/_foundation/ARTIFACT_STANDARD.md`'s existing rule ("a materially revised `approved`
   artifact is always a new version instance entering at `draft`, never an in-place edit") is the
   complete artifact migration rule. This document does not add to it; it only confirms Runtime's
   Artifact Lifecycle Manager (`runtime/engine/modules/07-*.md`) enforces this rule unchanged
   across any Runtime version.
2. **A Runtime schema change never retroactively invalidates an already-`approved` artifact.**
   Per Runtime Backward Compatibility Rule 2, above, only a documented Migration may do that, and
   only for genuinely Major changes.

## What Requires No Migration

Stated explicitly to prevent over-caution: a Patch change (by definition, per
`CHANGE_MANAGEMENT.md`) never requires a migration of any kind — schema, state, or artifact. If a
proposed Patch appears to require one, it is misclassified and must be re-proposed as Minor or
Major.

## Related

- [`MIGRATION.md`](./MIGRATION.md) — the mechanics these rules require when a Major change ships.
- [`VERSIONING.md`](./VERSIONING.md) — the version numbers these rules' "Minor"/"Major" language
  refers to.
- [`../runtime/engine/PERSISTENCE.md`](../runtime/engine/PERSISTENCE.md) — the source invariants
  every rule above traces back to.
