# Approval Model (Canonical)

**`approval-agent` vocabulary only.**

## The Four Outcomes

- `approved`
- `approved_with_conditions`
- `rejected`
- `deferred`

## Canonical Source

`skills/approval-agent/OUTPUT_CONTRACT.md`'s `approval-decision.outcome` enum, matching
`skills/orchestrator/WORKFLOW.md` Step 6.7's actual branching logic. Per
`reports/archive/runtime-foundation-alignment.md` Conflict 2, this is the vocabulary two independently-read,
current-generation files already agree on — **not** `PROJECT_CONSTITUTION.md` Section 5's
`Approved`/`Needs Revision`/`Rejected`/`Blocked`, and **not**
`skills/orchestrator/INPUT_CONTRACT.md`'s stale `approve`/`reject`/`request_changes`. Neither of
those two other vocabularies is ever actually produced by `approval-agent`; a Runtime built
against either would misclassify every real decision it receives.

## Branch Logic (unchanged from `WORKFLOW.md` Step 6.7)

| Outcome | Effect |
|---|---|
| `approved` | Proceed — `in_review → approved` (`ARTIFACT_LIFECYCLE.md`) |
| `approved_with_conditions` | Proceed with recorded conditions — `in_review → approved`, conditions carried forward |
| `rejected` | Return to producer — `in_review → draft`, re-enter at Audit once revised |
| `deferred` | Hold, no re-assignment — `in_review → in_review` (no-op); gate remains open |

## Invariant

**Runtime never infers, defaults, or times out to an outcome.** No `approval-decision` exists
until a human's actual response produces it — Runtime holding a gate open indefinitely is not
itself a decision, and is never treated as one. This binds Runtime more strictly than it binds
`approval-agent` itself, per `PROJECT_CONSTITUTION.md` Principle 3 (Human In The Loop) and
Principle 5 (No Self Approval) together.

## Payload Shape Requirement

The `human_gate_response` event's payload (see `EVENT_MODEL.md`) must already be a **structured**
`approval-decision` object — never a raw, uninterpreted human reply Runtime itself classifies.
Interpreting a raw reply into one of the four outcomes above is `approval-agent`'s responsibility,
per `WORKFLOW.md` Step 6.5, not Runtime's and not Orchestrator's.

## Owning Module

**Gate Engine** (`modules/03-gate-engine.md`) applies the branch logic; **Event Router**
(`modules/04-event-router.md`) validates the payload shape before the Gate Engine ever sees it.

## Related

- [`../../reports/archive/runtime-contract-design.md`](../../reports/archive/runtime-contract-design.md) Section 2 (Gate
  Contract), Section 3 (Event Contract).
- [`../../reports/archive/runtime-foundation-alignment.md`](../../reports/archive/runtime-foundation-alignment.md) Conflict 2, in
  full.
- [`GATE_MODEL.md`](./GATE_MODEL.md) — where these outcomes apply.
