# Artifact Rules — product-manager

Specializes the universal Artifact Rule (shared spec §5) to this skill's three artifacts.

## Artifact: `prd`

- Ships as a pair: `PRD.md` (human-readable, for a person to review/approve at the orchestrator's
  human approval gate) and `PRD.json` (machine-readable, validated against `OUTPUT_SCHEMA.json`,
  for `ux-researcher`, `ux-architect`, `ui-designer`, and `orchestrator` to consume
  programmatically). Note the artifact identifier is `prd` in every cross-reference and rule
  document; the file names themselves use the capitalized form `PRD.md` / `PRD.json`.
- `PRD.md` and `PRD.json` must carry identical content — the Markdown is a readable rendering of
  the same fields (strategy summary, prioritized features, MVP 1–4 plan, user stories, acceptance
  criteria, technology decision, open questions, assumptions), never a separate narrative that
  could drift from the JSON.
- Not numbered/repeatable — one `prd` per `project_id` per active version. Revisions bump
  `version` and set `status` accordingly; they do not create a new artifact name.
- Every emitted instance carries the required fields per §5: `artifact_type` (`"prd"`), `skill`
  (`"product-manager"`), `version`, `project_id`, `created_at`, `status`
  (`draft`/`in_review`/`approved`/`superseded`).
- Status lifecycle: emitted as `draft` → set to `in_review` once submitted to the orchestrator's
  human approval gate → `approved` once the gate passes → a subsequent revision marks the prior
  version `superseded` and the new version starts again at `draft`.
- `product-manager` never marks its own artifact `approved` — that transition follows human
  approval routed through `orchestrator`.

## Artifacts: `brand-guidelines` and `localization-rules` (new)

- Each ships as a `.md`+`.json` pair, same identical-content rule as `prd`.
- Non-numbered/singleton-per-project, same supersession model as `prd`.
- Produced alongside `prd` in the same invocation — not a separately triggered step.
- Neither is a Constitution-gated artifact (`approval_required: false`) — both are reviewed as
  supporting context wherever `prd` is reviewed, not at a separate human gate.
- Every emitted instance carries the same required tracking fields as `prd`
  (`artifact_type`/`skill`/`version`/`project_id`/`created_at`/`status`).
