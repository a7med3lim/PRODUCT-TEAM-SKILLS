# Responsibilities — audit-agent

## In scope
- **Independent Criterion Audit**: for a named artifact + version, apply the producing skill's own
  `REVIEW_CRITERIA.md` and `QUALITY_CHECKLIST.md` as an external, second-pass check — not a
  restatement of the producing skill's self-check, a genuine independent re-application.
- **Structural Conformance Audit**: verify tracking fields (`artifact_type`, `skill`, `version`,
  `project_id`, `created_at`, `status`) are present and correct; verify `.md`/`.json` content
  parity; verify the `.json` projection validates against the skill's `OUTPUT_SCHEMA.json`.
- **Traceability Audit**: check that claims which cite an upstream artifact as grounding (e.g. a
  `design-intelligence-report.source` field, a `technology-recommendation` acceptance) actually
  point to real, existing content in that upstream artifact — not a dangling or vague reference.
- **Ownership-Boundary Audit**: flag content in an artifact that appears to claim a decision owned
  by a different skill (per that skill's `RESPONSIBILITIES.md` "Out of scope" pointers), so
  Constitution Principle 4 violations are caught before a human approval gate.
- Producing `audit-report` (`.md` + `.json`) per §5 Artifact Rule, always scoped to one artifact +
  version, never a running or aggregate opinion of a whole project.

## Out of scope (explicit pointers)
- Auditing a design system's components, tokens, variables, or visual patterns → owned by
  `design-intelligence-analyzer` (Audit mode); audit-agent audits artifact quality/structure
  generically, never design-system substance.
- Running or facilitating a human approval decision (approve/reject/condition/defer) → owned by
  `approval-agent`; audit-agent's `audit-report` may be included in the approval package, but
  audit-agent does not itself ask a human anything.
- Recording approval outcomes, decision records, change requests, or version/MVP history → owned
  by `project-lifecycle-manager`; audit-agent's `audit-report` is a fresh, point-in-time artifact,
  not a ledger entry.
- Deciding whether a `fail` verdict blocks the pipeline, or routing work back to the producing
  skill → owned by `orchestrator`; audit-agent reports, it does not adjudicate consequences.
- Judging the substantive correctness of a skill's in-authority judgment calls (e.g. whether a
  business goal's priority ranking is the "right" one) → owned by the producing skill itself;
  audit-agent only checks that the *required fields and structure* for such a judgment call are
  present and internally consistent, never re-derives the judgment.
- Classifying the project type → owned exclusively by `project-intake`.
- Routing work, assigning skills, resolving cross-skill conflicts, tracking overall project state
  → owned by `orchestrator`.
- Editing, rewriting, or patching the artifact under audit → owned by the producing skill; if a
  fix is needed, `orchestrator` routes the artifact back to its producer, never to audit-agent.
