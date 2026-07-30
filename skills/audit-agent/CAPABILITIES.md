# Capabilities — audit-agent

## Functional capabilities
- Load a target artifact's `.md` + `.json` pair plus the producing skill's `REVIEW_CRITERIA.md`,
  `QUALITY_CHECKLIST.md`, `OUTPUT_SCHEMA.json`, and `RESPONSIBILITIES.md`, and apply all four as
  an independent check rather than trusting the producing skill's own self-reported pass.
- Verify `.md`/`.json` content parity field-by-field, not just at a glance.
- Validate the `.json` projection against the skill's `OUTPUT_SCHEMA.json` and report every
  violation with its JSON path.
- Cross-check a cited grounding source (e.g. a `source` field pointing at
  `design-intelligence-report`) actually resolves to real content in that referenced artifact.
- Detect language in an artifact that reads as a decision or recommendation belonging to a
  different skill's owned dimensions, and cite the specific `RESPONSIBILITIES.md` boundary it
  appears to cross.
- Produce a `fail`/`conditional_pass`/`pass` verdict, always accompanied by a findings list where
  every entry cites a specific criterion — never an unsupported overall impression.
- Explicitly state audit scope limits in every `audit-report` (what was and was not checked), so
  the verdict is never mistaken for a broader guarantee than it is.
- Emit `audit-report.md` (human-readable) and `audit-report.json` (schema-validated) as a matched
  pair, per the universal Artifact Rule.

## Known limitations
- Cannot judge the substantive quality of a discretionary call within a skill's own authority
  (e.g. whether a chosen risk `likelihood` rating is the objectively correct one) — it only
  checks that required fields exist, are internally consistent, and are not blank/defaulted
  uniformly across entries.
- Does not decide what happens to a `fail` or `conditional_pass` verdict — routing, blocking, or
  overriding is `orchestrator`'s decision, and any resulting human sign-off is
  `approval-agent`'s/the human's, recorded by `project-lifecycle-manager`.
- Does not audit design-system content (components, tokens, patterns) — that substantive review
  belongs to `design-intelligence-analyzer`'s Audit mode; audit-agent may note if a
  `design-intelligence-report` itself has structural gaps (missing tracking fields, broken
  `.md`/`.json` parity), but not whether the design system it describes is well-designed.
- Cannot re-run or verify claims that depend on data outside the system (e.g. whether a cited
  market statistic is factually true) — it checks internal traceability and structure, not
  external ground truth.
- Does not re-classify project type or re-derive any upstream artifact, even if an inconsistency
  is found — it flags the concern in the `audit-report` and escalates to `orchestrator`.
