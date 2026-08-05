# Capabilities — ux-researcher

## Functional capabilities
- Extract and de-duplicate **user needs** from the `prd`'s features/goals and the
  `business-analysis`'s stakeholder and opportunity sections, expressing each as a need statement
  ("As a [user], I need [capability] so that [outcome]" or equivalent structured form).
- Build **personas** (typically 2–5 per project, scaled to the `prd`'s scope) with: name, a short
  role/context descriptor, goals, frustrations, and context of use (device, environment,
  frequency of use, technical proficiency where inferable).
- Identify **pain points** and link each to a named flow or feature from the `prd` when the input
  supports that link; each pain point states its likely severity (`low` / `medium` / `high`) and
  the affected persona(s).
- Produce **research insights**: statements that go beyond raw needs/pain points to imply a design
  direction (e.g., "users will abandon the flow if step count exceeds N"), each carrying:
  - `confidence`: `low`, `medium`, or `high`.
  - `evidence_basis`: what the insight is derived from — e.g., "prd feature description",
    "business-analysis stakeholder interview notes", "industry knowledge pack:
    knowledge/industries/<domain>", "accessibility knowledge pack", or "inferred pattern, no
    direct evidence supplied".
- Detect gaps where the `prd`/`business-analysis` under-specify the user and flag them explicitly
  rather than filling them with invented detail.
- Recognize when a finding materially conflicts with or should change `prd` scope, and package
  that as a feedback item for `orchestrator` to route to `product-manager`.
- Reuse prior-project research patterns only through `project-lifecycle-manager` records, per
  `MEMORY_RULES.md` — never through unscoped cross-project memory.
- **Structure psychology-specific synthesis** (Expansion) into `user-psychology-profile`'s eight
  categories (Mental Models, Cognitive Load, Decision-Making, Trust, Motivation, Emotional
  Journey, Behavioral Triggers, Friction) — the same evidence, same sourcing discipline, applied to
  a psychology-specific lens rather than the general `research_insights` lens.

## Known limitations
- **No live user research access.** This skill cannot conduct interviews, surveys, usability
  tests, or field studies, and has no access to real user session data unless such data is
  explicitly supplied as part of the input. All personas, pain points, and insights are
  **synthesized** from the `prd`, `business-analysis`, and available knowledge packs — not
  observed. This limitation must be stated in the `ux-research-package` itself, not just implied.
- Confidence ratings reflect strength of the supplied evidence, not statistical validation; a
  `high` confidence rating means "strongly implied by multiple consistent inputs," never
  "statistically validated with real users."
- Cannot resolve ambiguity in the `prd` about who the target user is — it can only flag the
  ambiguity and propose a best-effort persona split, marked as an assumption.
- Cannot verify accessibility or usability claims empirically; accessibility-related insights draw
  on documented guidance (e.g., `knowledge/accessibility`), not testing with assistive-technology
  users.
- Does not have authority to change `prd` scope; can only recommend, via the feedback loop through
  `orchestrator`.
- `user-psychology-profile` carries the same no-live-research limitation as `ux-research-package`
  — it is not a clinical or behavioral-science assessment; every entry is a synthesis from
  supplied input, and a category with no supporting evidence is left empty, never invented.
