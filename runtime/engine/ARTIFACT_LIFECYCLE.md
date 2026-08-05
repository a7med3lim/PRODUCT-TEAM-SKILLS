# Artifact Lifecycle (Canonical)

**Exactly four states. No additional lifecycle values.**

```
(none) → draft → in_review → approved → superseded
                     ↑___________|  (rejected: back to draft)
                     |___________|  (deferred: no-op, held)
```

## Canonical Source

`skills/_foundation/ARTIFACT_STANDARD.md`'s four-value model, confirmed by
`reports/archive/runtime-foundation-alignment.md` Conflict 1 as **the only one of three competing Constitution-era
descriptions that is actually implemented** — every skill's `OUTPUT_CONTRACT.md` encodes this
exact enum in its `status` field, without exception. `PROJECT_CONSTITUTION.md` Section 4's
six-stage prose (`Draft → Review → Audit → Approval → Approved → Consumed`) and Section 5's
five-stage review sequence are **narrative about what happens while status is `in_review`** — not
additional states this lifecycle tracks. A Runtime built against the six-stage diagram would
reject every real artifact in the system by expecting transitions no artifact ever produces
(`reports/archive/runtime-foundation-alignment.md`'s single highest-severity finding).

## States

| State | Meaning |
|---|---|
| `draft` | First emission, or returned for revision after a failed audit/rejection |
| `in_review` | Self Review complete; undergoing Audit Review and/or awaiting a Gate decision |
| `approved` | Cleared its applicable gate (see `GATE_MODEL.md`) |
| `superseded` | A newer version of the same artifact family reached `approved` |

## Legal Transitions

| From | To | Trigger |
|---|---|---|
| *(none)* | `draft` | First emission, passing Validator (`modules/06-validator.md`) |
| `draft` | `in_review` | Producing skill's Self Review completes with no blocking finding |
| `in_review` | `approved` | No gate applies and Audit passes, **or** a gate applies and a human `approved`/`approved_with_conditions` outcome is recorded |
| `in_review` | `draft` | Audit verdict `fail`, or human outcome `rejected` |
| `in_review` | `in_review` (no-op) | Human outcome `deferred` — gate remains open |
| `approved` | `superseded` | A new version of the same artifact family reaches `approved` |

## Invariants

- No state is ever skipped, in either direction.
- Exactly one `approved` (non-`superseded`) instance of a given artifact family may exist per
  `project_id` at any time.
- A materially revised `approved` artifact is always a **new version instance** entering at
  `draft` — never an in-place edit.
- On disagreement between this lifecycle's tracked state and any other component's belief, this
  lifecycle's record (maintained by the Artifact Lifecycle Manager, `modules/07-*.md`) is
  authoritative.

## Non-Goals

This lifecycle does not decide *whether* content is good enough to advance — that judgment belongs
to Self Review, Audit Review, and the human. It only enforces that whatever they decided is
reflected as a legal transition, never an illegal one.

## Owning Module

**Artifact Lifecycle Manager** (`modules/07-artifact-lifecycle-manager.md`), applying the general
**State Machine** contract (`modules/01-state-machine.md`) specifically to artifact instances.

## Related

- [`../../reports/archive/runtime-contract-design.md`](../../reports/archive/runtime-contract-design.md) Section 1 (State Machine
  Contract) — the complete, unabridged source.
- [`../../reports/archive/runtime-foundation-alignment.md`](../../reports/archive/runtime-foundation-alignment.md) Conflicts 1 and
  4 — why this is the correct canonical source, in full.
- [`GATE_MODEL.md`](./GATE_MODEL.md) — what must be true for `in_review → approved` to fire.
