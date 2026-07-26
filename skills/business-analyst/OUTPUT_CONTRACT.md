# Output Contract — business-analyst

## Artifact
`business-analysis` — emitted as `business-analysis.md` (human-readable) and
`business-analysis.json` (machine-readable), identical content, two projections, per the
universal Artifact Rule (§5 of the shared spec). Consumed by `product-manager` and
`ux-researcher`, via `orchestrator` routing.

## Required fields (both projections)
Tracking fields (every artifact in the system carries these):
- `artifact_type`: `"business-analysis"`
- `skill`: `"business-analyst"`
- `version`: semver string, starts at `"1.0.0"` for a project's first emission, incremented on
  each re-emission.
- `project_id`: matches the `project_id` from `project-context`.
- `created_at`: ISO 8601 timestamp.
- `status`: one of `draft`, `in_review`, `approved`, `superseded`.

Content fields:
- `problem_analysis`:
  - `problem_statement` — falsifiable, outcome-oriented, solution-free.
  - `root_cause_chain` — ordered list of reasoning steps (why → why → why).
  - `consequence_of_inaction` — what happens if the problem is not addressed.
- `business_goals` — array of 2–6 goals, each with `goal`, `metric_type`, `target` (nullable),
  `priority` (`primary`/`secondary`).
- `stakeholders` — array, each with `name_or_role`, `category`
  (`decision_maker`/`user`/`influencer`/`affected_party`), `interest_level`
  (`high`/`medium`/`low`), `influence_level` (`high`/`medium`/`low`), `stake_description`.
- `stakeholder_conflicts` — array of short descriptions of conflicting stakeholder interests
  (may be empty).
- `risks` — array, each with `risk`, `category`
  (`market`/`operational`/`compliance`/`adoption`/`financial`/`technical_adjacent`),
  `likelihood` (`low`/`medium`/`high`), `impact` (`low`/`medium`/`high`), `blocking` (boolean).
- `opportunities` — array, each with `opportunity`, `sizing` (`small`/`medium`/`large`),
  `rationale`.
- `open_questions` — array of gaps or unresolved concerns the Business Analyst could not fill
  from supplied input (may be empty, but must be present as a field).

## Quality bar
- No field contains a solution recommendation (UI, feature, technology, architecture).
- Every goal, risk, and opportunity is traceable back to the problem statement or a named
  stakeholder interest.
- Every risk and stakeholder entry has both required rating dimensions populated — no blank
  scores.
- `open_questions` is used honestly: gaps are logged there rather than silently invented content
  elsewhere in the artifact.
- `.md` and `.json` are content-identical; `.json` validates against `OUTPUT_SCHEMA.json`.
