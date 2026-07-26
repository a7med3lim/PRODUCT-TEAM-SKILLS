# Output Contract — technology-advisor

## Artifact

`technology-recommendation`, emitted as `technology-recommendation.md` +
`technology-recommendation.json` (identical content, per the universal Artifact Rule).

Consumed by `product-manager` and `ui-designer`, routed through `orchestrator`.

## Required Structure

The artifact carries the standard artifact metadata plus three recommendation blocks:

1. **Metadata** — `artifact_type` (`"technology-recommendation"`), `skill`
   (`"technology-advisor"`), `version`, `project_id`, `created_at`, `status`
   (`draft`/`in_review`/`approved`/`superseded`).

2. **Analysis** — the four axes as actually derived for this project:
   - `platform`
   - `product_type` (copied verbatim from `project-context`, never re-classified)
   - `scale`
   - `team_needs`
   Each axis carries a `signal` value and a `confidence` (`high`/`medium`/`low`), with `unknown`
   used explicitly when no signal was available.

3. **Recommendations** — exactly three items: `framework`, `ui_library`, `architecture`. Each
   item is a hard-required 4-part structure:
   - **Recommendation** — the specific technology/pattern being recommended.
   - **Reason** — why it fits, tied explicitly to one or more of the four analysis axes.
   - **Alternative** — a named, credible alternative that was considered.
   - **Trade-offs** — what is given up by choosing the Recommendation over the Alternative, and
     any risk worth flagging.
   Plus a per-item `confidence` (`high`/`medium`/`low`).

   No recommendation item may omit any of the four parts. This is a hard requirement, not a
   style preference — an item missing Reason, Alternative, or Trade-offs fails
   `QUALITY_CHECKLIST.md` and must not be emitted.

## Quality Bar

- Every claim in Reason/Trade-offs must trace back to a stated analysis axis — no generic
  "industry best practice" filler.
- Confidence ratings must be honest: low-signal axes produce low-confidence recommendations, not
  false certainty.
- Framing throughout is advisory ("recommend," "would choose," "consider") — never directive
  ("must use," "the stack is").
- `.md` and `.json` projections carry identical content; `.json` validates against
  `OUTPUT_SCHEMA.json`.
- No placeholder language, no empty required fields.
