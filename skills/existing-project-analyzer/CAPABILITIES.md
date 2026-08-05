# Capabilities — existing-project-analyzer

## Functional capabilities
- Categorize the existing system (SaaS / Website / Mobile App / Design System / Codebase / mixed)
  from `project-context`'s description and platform fields.
- Produce a source-traceable Gap Analysis against any stated goal, when one is available.
- Produce a Technical Analysis and Architecture Report from supplied documentation, code excerpts,
  or descriptions — never inventing technical detail not evidenced.
- Produce a UX Audit and UI Audit as findings against the current experience/interface.
- Produce a Dependency Map naming what changing one part of the system would affect.
- Produce an Improvement Roadmap (advisory sequencing) and Migration Report (scope/risks) without
  designing or executing any change itself.
- Emit `existing-project-analysis.md`/`.json` as a content-identical pair, per the universal
  Artifact Rule.

## Known limitations
- **No live system access.** This skill cannot crawl a live site, execute code, or run static
  analysis tools — it works only from what is explicitly supplied (documents, exports, described
  behavior, code excerpts). Every finding must disclose this.
- Cannot analyze a category claimed in `project-context` with no corresponding material supplied
  — this is a blocking escalation to `orchestrator`, not a guessed analysis.
- Does not perform the detailed design-system token/component audit — that remains
  `design-intelligence-analyzer`'s; this skill's design-system observations are structural/
  high-level only.
- Does not recommend a specific technology, framework, or migration path — only states what a
  migration would need to address.
- Cannot verify a finding's severity empirically (e.g. via load testing) — severities are
  evidence-based judgments, not measured results, and must be stated as such.
