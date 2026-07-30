# Review Criteria — design-prompt-generator

Criteria `orchestrator`, `audit-agent` (if routed there), or a human reviewer applies before
accepting a `design-generation-prompt`.

## Content criteria
1. **Exactly one mode.** `mode` is exactly one of `reuse-existing`/`new-foundation`/
   `extend-existing`; `design_intent`'s populated fields match that mode's required shape (per
   `OUTPUT_SCHEMA.json`'s conditional rules), with no blended-mode content.
2. **Mode rationale is evidenced.** `mode_rationale` states which specific input
   (`design_system_status` value, or a named `design-intelligence-report` finding) drove the mode
   selection — not a generic restatement of the mode name.
3. **Every directive is sourced.** No `prompt_directives` entry has an empty or vague `source` —
   each resolves to a real field in `ui_specification` or a supplied
   `design-intelligence-report`.
4. **No invented content.** Nothing in `design_intent`/`prompt_directives` describes a design
   decision not already present in an upstream artifact — this skill restates, it does not author.
5. **Target-agnostic core stays target-agnostic.** `design_intent` and `prompt_directives` contain
   no engine-specific syntax or vocabulary; any such phrasing lives only in `engine_adaptations`.
6. **Engine adaptations are additive only.** Every `engine_adaptations` entry's `notes` phrase
   existing `design_intent`/`prompt_directives` content differently — none introduces new content
   absent from the core.
7. **Constraints match the mode.** `constraints` reflects the specific "avoid" instructions
   appropriate to the selected mode (e.g. `reuse-existing` avoids unnecessary invention;
   `extend-existing` avoids duplication).
8. **Honest gaps.** `open_questions` captures anything this skill could not resolve given the
   supplied input — never silently omitted.

## Structural criteria
9. Tracking fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status`) are
   present and correct.
10. `.md` and `.json` are content-identical.
11. `.json` validates against `OUTPUT_SCHEMA.json`, including the mode-dependent `design_intent`
    conditional shape.
12. On regeneration, `version` is incremented per `ARTIFACT_RULES.md`'s semver policy, and the
    artifact notes what changed relative to the prior version.

## Rejection handling
If a `design-generation-prompt` fails any criterion above, `orchestrator` returns it to
design-prompt-generator with the specific criterion cited; design-prompt-generator re-runs
`WORKFLOW.md` from the relevant step rather than patching only the cited issue in isolation.
