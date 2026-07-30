# Responsibilities — project-delivery-generator

## In scope

- **Aggregating approved artifacts**: compiling `business-analysis`, `prd`,
  `ux-research-package`, `ux-decision-record`, `ui-specification`, `design-generation-prompt`,
  `figma-hand-off-package`, `decision-record-<n>`, and `approval-log` into one coherent,
  human-facing `project-delivery-package`.
- **Executive Summary synthesis**: condensing `business-analysis` and `prd` into a short,
  human-facing summary — every sentence traceable to a cited source field, never a new claim,
  requirement, or recommendation.
- **Version manifest construction**: recording the exact version of every source artifact packaged,
  so the package is diffable against any prior version and every claim is checkable against a
  specific artifact instance.
- **Delivery package documentation**: assembling the eight content sections (Executive Summary,
  Approved Requirements, UX Documentation, UI Specification, Design Prompt, Figma Handoff,
  Decisions History, Approval History) plus the Version Manifest, per `OUTPUT_CONTRACT.md`.
- **Source traceability enforcement**: ensuring every section-level and claim-level statement
  carries a `source_ref` (artifact type + version) — a statement with no traceable source is
  omitted, not invented.
- **Completeness transparency**: for any source artifact absent because the triggering workflow
  is partial-scope (e.g. `ui-only`, `figma-handoff`), marking that section explicitly
  absent-by-design in the package's completeness metadata, never silently dropping it.
- Producing `project-delivery-package` (`.md` + `.json`) per the universal Artifact Rule.
- Flagging to `orchestrator` when a required source artifact is missing, not yet `approved`, or
  internally contradictory in a way that prevents faithful compilation — rather than compiling
  around the gap.

## Out of scope (→ owned by another skill)

- Creating new requirements or product decisions of any kind → owned by `business-analyst`
  (`business-analysis`) and `product-manager` (`prd`); this skill restates their already-approved
  content, it never adds to or revises it.
- Defining UX research, information architecture, user flows, or the UX Decision Record → owned by
  `ux-researcher` (`ux-research-package`) and `ux-architect` (`ux-decision-record`).
- Creating UI designs, visual direction, component mapping, or design tokens → owned by
  `ui-designer` (`ui-specification`, `figma-hand-off-package`).
- Generating the AI execution prompt for design tools → owned by `design-prompt-generator`
  (`design-generation-prompt`).
- Recommending or selecting technology, framework, or architecture → owned by `technology-advisor`
  (`technology-recommendation`).
- Auditing or defining a design system's foundations or strategy → owned by
  `design-intelligence-analyzer` (`design-intelligence-report`).
- **Modifying any approved artifact** — this skill is strictly read-only toward every source
  artifact; a perceived defect in a source is raised to `orchestrator` as a conflict, never
  corrected directly.
- **Replacing any product/UX/UI skill's authority** — this skill has no authority over `prd`,
  `ux-decision-record`, or `ui-specification`'s content; it only restates what those skills already
  decided and had approved.
- **Approving anything, including its own output** → owned by the human, facilitated by
  `approval-agent` where a gate applies; this skill never approves, infers, or defaults an approval
  outcome, and its own artifact carries `approval_required: false` — it is not itself a governance
  authority.
- Independently auditing another skill's artifact → owned by `audit-agent`; this skill is itself
  subject to `audit-agent` review, it does not perform audits of others.
- Maintaining the permanent `decision-record`/`approval-log` ledger → owned by
  `project-lifecycle-manager`; this skill reads from that ledger, it does not write to it.
- Classifying the project type → owned by `project-intake`.
- Routing work, invoking other skills, resolving cross-skill conflicts, or deciding when this
  skill itself runs → owned by `orchestrator`.
