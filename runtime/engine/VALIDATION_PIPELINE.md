# Validation Pipeline

**Every task must pass:**

```
Validator → Policy → Gate → Execution
```

## Reconciling This Sequence With the Six Contracts' Own Dependency Summary

`reports/archive/runtime-contract-design.md`'s own Cross-Contract Dependency Summary states:

```
Validation Contract (6)
   ↓ (only validated artifacts/assignments proceed)
State Machine Contract (1)
   ↓ (only legal transitions are recorded)
Execution Context Contract (4)
   ↓ (authoritative state feeds gate eligibility checks)
Gate Contract (2)
   ↑ (gate decisions arrive as)
Event Contract (3)

Runtime Authority Contract (5) bounds all five simultaneously — not a sixth step, the limit
every other contract operates within.
```

These two descriptions are **not in tension** — they describe the same pipeline at two different
levels of resolution. This document's four-word sequence is the high-level summary; the six-contract
summary above is the detailed version. Reconciled:

| This page's stage | Detailed stage(s) | Module(s) |
|---|---|---|
| **Validator** | Validation Contract (6) | Validator (`modules/06-*.md`) |
| **Policy** | Runtime Authority Contract (5) — evaluated at this point and, per `reports/archive/runtime-architecture-blueprint.md` Section 6, cross-cuttingly wherever another module needs a predicate checked | Policy Engine (`modules/05-*.md`) |
| **Gate** | State Machine (1) → Execution Context (4) → Gate (2) | State Machine, Artifact Lifecycle Manager, Execution Context Store, Gate Engine (`modules/01`, `02`, `03`, `07`) |
| **Execution** | The permitted action is reported to Orchestrator via the Event Contract (3) | Event Router (`modules/04-*.md`) |

**Policy Engine is not a strictly sequential single stage** — it is consulted at the point named
above (after Validator, before the State Machine/Gate sequence proceeds) *and* wherever a module
inside the "Gate" stage needs a predicate checked mid-sequence (e.g. the Gate Engine consulting
Policy Engine to check "is the artifact's producing skill also the one being asked to approve it,"
Principle 5). Both descriptions are faithful; this table exists so a reader of either the
six-contract summary or this page's simpler sequence never concludes the other is wrong.

## The Four Stages, in Detail

### 1. Validator

Checks: `.json` validates against the producing skill's `OUTPUT_SCHEMA.json`; `.md`/`.json`
content parity; all six tracking fields present and correctly valued; the claimed status
transition is legal per `ARTIFACT_LIFECYCLE.md`. For a `task-assignment`: `inputs[]` exactly
matches the target skill's `INPUT_CONTRACT.md`. **Fail → returned to producer as `draft`, flow
ends. Pass → continue.**

### 2. Policy

Loads the relevant predicate set (registry governance fields for the artifact in question, plus
the Constitution-derived cross-cutting rules this action touches — see `modules/05-policy-engine.md`
for the full predicate list) and evaluates whether this specific action is allowed. **Fail →
refused, with the specific predicate and principle cited. Pass → continue.**

### 3. Gate

State Machine confirms the transition is legal (`ARTIFACT_LIFECYCLE.md`); Execution Context Store
records the new state (`RUNTIME_STATE.md`); Gate Engine checks whether this artifact carries
`approval_required`/`audit_required` and, if so, whether its gate is actually clear
(`GATE_MODEL.md`). **Open gate → dependent steps held, not eligible. Clear/no-gate → continue.**

### 4. Execution

The permitted action's consequence (new artifact accepted, newly-eligible steps, a gate outcome)
is reported to Orchestrator via the Event Router — a report, never a command. Orchestrator then
exercises its own judgment on what to do next; Runtime's part of this specific task's validation
ends here.

## Invariant

**Validation is binary and immediate — there is no "provisionally valid" state.** Something
either clears every applicable check and proceeds, or it does not proceed at all. This is what
makes every other model in this specification trustworthy: none of them can be correct if this
pipeline ever lets an unverified artifact or assignment through.

## Related

- [`../../reports/archive/runtime-contract-design.md`](../../reports/archive/runtime-contract-design.md) Section 6 (Validation
  Contract) and the Cross-Contract Dependency Summary.
- [`ARCHITECTURE.md`](./ARCHITECTURE.md)'s ten-module flow diagram.
