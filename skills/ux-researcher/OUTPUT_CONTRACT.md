# Output Contract — ux-researcher

**Scope note (Expansion — UX Research Psychology Layer):** this skill produces two artifacts.
`ux-research-package` (Artifact 1) is unchanged. `user-psychology-profile` (Artifact 2) is a new,
always-produced-alongside-it artifact carrying the eight psychology analyses this expansion adds
(Mental Models, Cognitive Load, Decision-Making, Trust, Motivation, Emotional Journey, Behavioral
Triggers, Friction). Both are synthesized from the same evidence base and the same evidence
discipline — this expansion adds no new upstream input and no live-research capability; it
structures psychology-specific synthesis that was previously either absent or informally folded
into `research_insights`.

## Artifact 1 — `ux-research-package` (unchanged)
Emitted as `ux-research-package.md` (human-readable) and
`ux-research-package.json` (machine-readable), same content, per the universal Artifact Rule.

## Required fields (JSON projection)
- `artifact_type`: `"ux-research-package"`.
- `skill`: `"ux-researcher"`.
- `version`: semver string for this artifact instance.
- `project_id`: the active project's identifier.
- `created_at`: ISO 8601 timestamp.
- `status`: one of `draft`, `in_review`, `approved`, `superseded`.
- `evidence_disclosure`: a mandatory, explicit statement that this package is synthesized from
  supplied inputs and knowledge packs, not from live/primary user research, unless primary
  research data was explicitly supplied as input (in which case it names what was supplied).
- `user_needs`: array of need statements, each traceable to a `prd` or `business-analysis`
  source reference.
- `personas`: array of persona objects — `name`, `goals`, `frustrations`, `context_of_use`, and an
  `assumptions` list for any inferred (non-directly-evidenced) trait.
- `pain_points`: array of pain point objects — description, severity, affected persona(s), and
  `linked_flow` (a `prd` flow/feature name, or `null` with a reason if unlinked).
- `research_insights`: array of insight objects — statement, `confidence` (`low`/`medium`/`high`),
  `evidence_basis`, and optional `design_implication` (what this suggests for `ux-architect`).
- `prd_feedback`: array (possibly empty) of feedback items where research implies `prd` scope
  should change — each with a description and rationale, routed to `orchestrator`, never applied
  directly to the `prd`.
- `open_gaps`: array of explicitly flagged evidence gaps (e.g., "no data on user device context")
  that a human reviewer or future primary research should close.

## Quality bar (Artifact 1)
- Every `user_needs`, `pain_points`, and `research_insights` entry must be traceable to a specific
  input source or explicitly marked as an assumption/inference — no unattributed claims.
- No fabricated user quotes, statistics, or study data. If a number is stated, its source must be
  named; if no source exists, no number is invented.
- Personas must be specific enough to differentiate design decisions between them — near-duplicate
  personas must be merged.
- `confidence` ratings must be consistent with the evidence actually cited, not with how important
  the insight is.
- `.md` and `.json` projections must carry identical content, differing only in format.
- Output must validate against `OUTPUT_SCHEMA.json`.

## Artifact 2 — `user-psychology-profile` (new)
Emitted as `user-psychology-profile.md` + `.json`, always alongside `ux-research-package` (same
invocation, same evidence base). Consumed by `ux-architect` (optional context for flow/IA
decisions) and, automatically whenever available, by `design-prompt-generator` (for
`figma-design-prompt`'s `experience_context.user_journey` field — see
`skills/design-prompt-generator/INPUT_CONTRACT.md`).

### Required fields (both projections)
Tracking fields: `artifact_type` (`"user-psychology-profile"`), `skill` (`"ux-researcher"`),
`version`, `project_id`, `created_at`, `status`, `evidence_disclosure` (same discipline as
Artifact 1).

Content fields — each an array of entries, every entry traceable to `prd`/`business-analysis`/
`ux-research-package`'s own personas or explicitly marked an inference:
- `mental_models`: how target personas already expect the domain/interaction to work (existing
  habits, prior tools, conceptual metaphors) — `{model_name, description, applies_to_personas,
  source}`.
- `cognitive_load_analysis`: where a flow/screen risks overloading working memory —
  `{flow_or_screen, load_factors, severity (low/medium/high), source}`.
- `decision_making_analysis`: what influences a persona's choice at a specific decision point —
  `{decision_point, influencing_factors, persona, source}`.
- `trust_analysis`: factors that build or erode trust for a persona — `{trust_factor,
  concern_or_strength, persona, source}`.
- `motivation_analysis`: intrinsic/extrinsic drivers behind persona behavior — `{motivator_type
  (intrinsic/extrinsic), description, persona, source}`.
- `emotional_journey`: emotional state across a flow's stages — `{stage, emotion, trigger,
  persona, source}`.
- `behavioral_triggers`: stimuli expected to prompt a specific user action — `{trigger_type,
  description, expected_behavior, source}`.
- `friction_analysis`: points of resistance or drop-off risk — `{friction_point, cause, severity
  (low/medium/high), linked_flow (nullable), source}`.
- `open_gaps`: array of strings — evidence gaps in the psychology analysis specifically, same
  honesty discipline as Artifact 1's `open_gaps`.

### Quality bar (Artifact 2)
- Every entry in every one of the eight arrays carries a non-empty `source` resolving to `prd`,
  `business-analysis`, or this skill's own `ux-research-package` (its personas/pain points) — never
  a fabricated psychological claim with no cited basis.
- Nothing here overrides or restates `research_insights`' conclusions differently — the two
  artifacts describe the same evidence from two angles (general UX insight vs. psychology-specific
  structure), never contradicting each other.
- Any of the eight arrays may be empty (never fabricated to appear complete) when the supplied
  input genuinely doesn't support that analysis category — recorded in `open_gaps`, not invented.
- `.md` and `.json` projections must carry identical content.
- Output must validate against `OUTPUT_SCHEMA.json`'s `user_psychology_profile` `$def`.
