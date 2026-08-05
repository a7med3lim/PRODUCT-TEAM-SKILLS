# Runtime Engine Examples

Worked JSON instances showing how the schemas in `../schemas/` and `runtime/cli/schemas/
runtime-state.schema.json` populate for two of the four canonical events
(`../EVENT_MODEL.md`), walking the exact flows `../EVENT_MODEL.md` describes in prose. These are
illustrative instances, not additional rules — every field and value traces back to a schema
already defined elsewhere in `runtime/engine/`.

## Contents

- **[`artifact-completed-flow.json`](./artifact-completed-flow.json)** — a `prd` artifact reaching
  `in_review`, its Gate Record opening at `open_pending_audit`, and the resulting Runtime State.
- **[`human-gate-response-flow.json`](./human-gate-response-flow.json)** — a human `approved`
  decision clearing that same gate, the `prd`'s Artifact Runtime Record reaching `approved`, and
  the resulting Runtime State showing the newly-eligible next step.

## Scenario

Both examples continue one illustrative run: a `new-product` workflow (`workflows/new-product/`)
has produced `business-analysis` (already `approved`) and is now producing `prd` — the second of
the five mandatory gates (`../GATE_MODEL.md`).
