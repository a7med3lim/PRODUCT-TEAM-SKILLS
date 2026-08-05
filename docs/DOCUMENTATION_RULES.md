# Documentation Rules

Governance for every document under `docs/`, and the pattern every other documentation-bearing
directory in this repository (`skills/`, `workflows/`, `entry-layer/`, `runtime/cli/`,
`architecture/`) already follows. This page states the rule; it does not introduce a new one —
every rule below was already being followed, in practice, before this page existed to name it
(see Phase 0.7/0.8's own file sets for worked conformance).

## Naming Convention

- **Directories:** lowercase, hyphen-separated (`user-experience/`, `system-map/`), matching
  every existing top-level `docs/` subdirectory.
- **Files:** two casing conventions coexist by design, not by accident:
  - **`SCREAMING_SNAKE_CASE.md`** for a directory's own contract-shaped reference documents —
    files that define a structure other documents are expected to conform to (`USER_JOURNEYS.md`,
    `SCENARIO_MATRIX.md`, `ARTIFACT_CATALOG.md`, `DOCUMENTATION_RULES.md`,
    `KNOWLEDGE_INDEX.md`). This mirrors `entry-layer/`'s and `runtime/cli/`'s own file-naming
    pattern (`INPUT_CONTRACT.md`, `DECISION_RULES.md`, etc.).
  - **`kebab-case.md`** for one-subject-per-file reference pages (`docs/skills/prompt-engineer.md`,
    `docs/workflows/migration.md`) — the filename is always the exact `name` field from the
    canonical source (`skills/index.json`, a `workflow_id`), so a reader can always predict the
    filename from the subject's canonical identifier without guessing.
  - Every directory's `README.md` is always `README.md`, never `readme.md`/`Readme.md` — casing
    consistency here matters because it is the one filename referenced by name from outside its
    own directory constantly.

## MD/JSON Pairing Rule

- **A file pairs with a `.json` companion of the same basename when its content is structured
  enough to be machine-consumed independently of its prose** — a table, an index, a rule set, a
  matrix. `USER_JOURNEYS.md`/`.json`, `ARTIFACT_CATALOG.md`/`.json`, `KNOWLEDGE_INDEX.md`/`.json`
  are all pairs for this reason.
- **A `README.md` does not require a `.json` companion** unless its content is itself a
  structured index distinct from the directory's Contents list (compare: `entry-layer/README.json`
  exists because that README carries a `boundary_statement` object with fields no other file
  states; `docs/user-experience/README.md` and `docs/system-map/README.md` do not, since their
  content is purely navigational prose already mirrored by `docs/documentation-map.md`'s table).
  This is a judgment call made once per README, not a blanket rule — state the reason inline in
  the README when it's genuinely ambiguous.
- **A one-subject-per-file reference page** (`docs/skills/*.md`, `docs/workflows/*.md`) does not
  pair with its own `.json` — its "JSON companion," in effect, is the subject's own canonical
  `skill-manifest.json`/`workflow.json`, which this page links to rather than duplicates.
- **When a pair exists, the `.json` is always generated from or kept in lockstep with the `.md`**
  — never the reverse, and never allowed to drift. `docs/artifacts/ARTIFACT_CATALOG.md`/`.json`
  were built by generating both from the same source data in one pass, specifically to guarantee
  this.

## Ownership

- **Every document under `docs/` is owned by whichever phase/task last substantively wrote it** —
  ownership is not permanent per-directory; it transfers with each substantive edit. A
  documentation page's own prose should name the phase that last touched it only when that
  context materially helps a reader (e.g. "Phase 0.6 note:"), not as a matter of routine.
  Cosmetic edits (typo fixes, a broken link repaired) do not transfer ownership or require a
  phase-note.
- **`docs/` documents never originate authority.** Every claim in every page under `docs/` must
  trace to a canonical source outside `docs/` — a skill's own contract, a workflow's own
  `workflow.json`, the artifact registry, `PROJECT_CONSTITUTION.md`, or an
  architecture/`entry-layer`/`runtime` specification. If a `docs/` page and its canonical source
  ever disagree, **the canonical source is correct and the `docs/` page is stale** — fix the
  `docs/` page, never the reverse, and never resolve the disagreement by editing the canonical
  source to match a `docs/` page's wording.

## Update Responsibility

- **Whoever changes a canonical source is responsible for checking whether any `docs/` page now
  states something stale**, per the table each `docs/` subdirectory's own README maintains under
  "Relationship to existing documentation." This is a checking responsibility, not an automatic
  requirement to edit `docs/` in the same change — a canonical-source change that doesn't affect
  any existing `docs/` claim requires no `docs/` edit at all.
- **A new skill, workflow, or artifact family is not complete until its `docs/` coverage exists**
  — the counts in `docs/skills/README.md`/`docs/workflows/README.md`/`docs/artifacts/
  ARTIFACT_CATALOG.md` and the roster in `skills/index.json`/`workflows/`/
  `artifacts/registry/artifact-registry.json` must match. Phase 0.7 and Phase 0.8 both exist
  because this rule was violated for three phases running before being caught and fixed — the
  intent of stating the rule here is to make the next such gap a same-phase fix, not a
  future-phase backlog item.

## Versioning

- **`docs/` pages do not carry their own version numbers.** They describe the current state of
  whatever canonical source they point to; when that source's version changes, the `docs/` page is
  updated in place — there is no `docs/skills/prompt-engineer-v2.md`. This differs deliberately
  from artifact instances (which do carry `version`/`superseded` per
  `skills/_foundation/ARTIFACT_STANDARD.md`) and from skill/CLI specification files (which carry
  their own `VERSION.md`) — `docs/` is a reader-facing *view*, not a governed artifact or a
  versioned contract, so it has nothing of its own to version.
- **Phase completion reports** (`phase-N.N-*-report.md`/`.json`, at the repository root) are the
  one exception — they are frozen historical records of a specific phase's state at completion
  time, never edited after the fact even when a later phase changes the thing they described. A
  later `docs/` page superseding a claim in an old phase report is normal and does not require
  editing the old report.

## Deprecated Docs Handling

- **A `docs/` page is deprecated when its canonical source is removed or fundamentally
  restructured**, not merely when it becomes incomplete (an incomplete page is a gap to close, not
  a page to deprecate — see `docs/skills/README.md`'s own history: three missing pages were a gap,
  closed in Phase 0.8, never treated as grounds to deprecate the two existing sections).
- **Nothing under `docs/` has been deprecated to date.** If a future phase deprecates a page, the
  rule is: move it to a `deprecated/` subdirectory inside its own `docs/` area (not delete it —
  historical documentation stays discoverable), add a one-line banner at the top of the moved file
  stating what superseded it and linking there, and remove it from every index page
  (`docs/README.md`, `docs/documentation-map.md`, the relevant subdirectory `README.md`,
  `docs/KNOWLEDGE_INDEX.md`) in the same change. A page is never silently deleted — every removal
  is itself a documented, disclosed decision, consistent with this repository's broader posture of
  disclosing gaps rather than hiding them (every phase completion report's "Remaining Gaps"
  section is the same discipline applied to phase-level work).

## Related Documentation

- [`docs/documentation-map.md`](./documentation-map.md) — the full documentation area index this
  page's Ownership/Update Responsibility rules keep synchronized.
- [`docs/KNOWLEDGE_INDEX.md`](./KNOWLEDGE_INDEX.md) — the searchable index this page's Naming
  Convention makes predictable to build and extend.
- [`skills/_foundation/SKILL_FILE_STANDARD.md`](../skills/_foundation/SKILL_FILE_STANDARD.md),
  [`skills/_foundation/ARTIFACT_STANDARD.md`](../skills/_foundation/ARTIFACT_STANDARD.md) — the
  equivalent governance documents for skill contract files and artifact instances, which this
  page's Versioning section deliberately does not duplicate.
