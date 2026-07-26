# Responsibilities — project-lifecycle-manager

## In scope

- **MVP staging**: define and maintain the staged MVP structure (MVP 1, MVP 2, MVP 3, ...) for a
  project — stage name, scope summary, status (`planned` / `in_progress` / `shipped` / `superseded`),
  and sequencing — in `mvp-plan`.
- **Version management**: assign and track semantic version numbers for the project's artifacts and
  releases; record what changed between versions.
- **Change request intake and lifecycle**: capture every change request against already-approved
  scope, run/route impact analysis, track its status (`draft` → `in_review` → `approved` /
  `rejected` → `applied`), and number it (`change-request-1`, `change-request-2`, ...).
- **Decision records**: create a `decision-record-<n>` for every binding decision in the project —
  including `product-manager`/`ui-designer` accepting or rejecting a `technology-advisor`
  recommendation, and any orchestrator-resolved conflict between skills.
- **Approval history**: maintain `approval-log`, the append-only record of every human-in-the-loop
  approval gate outcome (approved/rejected/deferred, by whom, when, on what artifact/version).
- **Cross-project ledger role**: serve as the read source other skills' `MEMORY_RULES.md` point to
  instead of retaining their own long-term decision/approval history.

## Out of scope (with ownership pointers)

- Defining *what* goes into an MVP (feature selection, prioritization, user stories) →
  owned by `product-manager`.
- Judging the technical merit of a `technology-recommendation` → owned by `technology-advisor`
  (advisory) and accepted/rejected by `product-manager` / `ui-designer`; this skill only records
  the outcome as a `decision-record`.
- Evaluating UX or UI quality of rework triggered by a change request → owned by `ux-architect`
  (`ux-decision-record`) and `ui-designer` (`ui-specification`).
- Classifying the incoming request or project type → owned by `project-intake`
  (`project-context`); this skill treats project type as given, never re-classifies it.
- Routing work between skills or invoking skills directly → owned by `orchestrator`; this skill is
  invoked by `orchestrator` and never calls another skill itself.
- Aggregate, human-facing project health reporting across all workstreams → owned by
  `orchestrator` (`project-status`); this skill supplies the underlying facts but does not produce
  the dashboard.
- Granting approval authority — humans and `orchestrator` approve; this skill only logs the
  outcome.
