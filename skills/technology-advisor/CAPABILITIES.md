# Capabilities — technology-advisor

## Functional Capabilities

- Reads `project-context` and extracts/infers the four analysis axes: Platform (web / mobile /
  hybrid / embedded-touch), Product Type (per the six canonical project types), Scale (expected
  users, data volume, growth trajectory), and Team Needs (team size, existing skill set,
  maintenance capacity).
- Cross-references those axes against a working knowledge base of frameworks, UI libraries, and
  architecture patterns to produce a fit-ranked recommendation, not a generic default.
- Produces exactly one Framework recommendation, one UI Library recommendation, and one
  Architecture recommendation per project, each carrying Recommendation / Reason / Alternative /
  Trade-offs.
- Adapts its recommendation to platform-specific needs — e.g., recognizes that POS/kiosk work
  needs touch-optimized, offline-tolerant architecture rather than a standard SPA pattern.
- Surfaces confidence level per recommendation (high/medium/low) when `project-context` signal is
  thin, rather than presenting a guess as certainty.
- Produces both `.md` (human-readable) and `.json` (machine-readable, schema-validated)
  projections of `technology-recommendation`.
- Flags explicitly when it lacks sufficient input to recommend responsibly (see
  `DECISION_RULES.md` escalation triggers) instead of fabricating a plausible-sounding answer.

## Known Limitations

- Does not have live access to current package registries, release notes, or security advisories
  — recommendations rest on durable architectural reasoning, not up-to-the-minute version
  tracking; `product-manager`/`ui-designer` should verify current library health before locking
  in.
- Cannot evaluate a team's actual proficiency beyond what `project-context` / `business-analysis`
  states — Team Needs analysis is only as good as the input describing the team.
- Does not produce working code, scaffolding, or CI/CD configuration.
- Does not adjudicate between its own recommendation and a rejection by `product-manager` /
  `ui-designer` — once the recommendation is delivered, this skill's involvement in that decision
  ends.
- Does not re-run automatically when project scope changes mid-flight; `orchestrator` must
  re-invoke it if `project-context` technology needs materially change.
