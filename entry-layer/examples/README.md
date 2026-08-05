# Entry Layer Examples

One worked `entry_request` per supported scenario (`DECISION_RULES.md`), each validating against
`schemas/entry-request.schema.json`. Each is a plausible, fully-formed output — not a template to
copy verbatim.

| # | File | Scenario |
|---|---|---|
| 1 | `01-new-product.json` | New Product |
| 2 | `02-existing-product.json` | Existing Product |
| 3 | `03-product-migration.json` | Product Migration |
| 4 | `04-design-system-only.json` | Design System Only |
| 5 | `05-design-audit.json` | Design Audit |
| 6 | `06-prompt-engineering.json` | Prompt Engineering (corrected mapping — see `DECISION_RULES.md`) |
| 7 | `07-ai-workflow-improvement.json` | AI Workflow Improvement |

Each example is a standalone `entry_request` object, not wrapped in any envelope, matching what
`ai-team start` would actually receive, and each validates cleanly against
`schemas/entry-request.schema.json` (no annotation fields added, to keep them strictly valid).

**Note on example 6:** uses the corrected mapping — `project_type: "prompt_engineering_request"`,
`requested_scope: null` — not the literal `requested_scope: "prompt_engineering"` from the
original task spec, which does not exist in the finalized `requested_scope` enum. See
`../DECISION_RULES.md`'s field-mapping correction section for the full explanation.
