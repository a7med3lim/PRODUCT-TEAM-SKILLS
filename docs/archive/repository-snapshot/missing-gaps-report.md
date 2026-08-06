# Missing / Gaps Report

Comparison of the current repository against the target pipeline specified for this snapshot:

```
Orchestrator
  ↓
Constitution Check
  ↓
Discovery
  ↓
Business Analyst
  ↓
Audit
  ↓
Human Approval
  ↓
Product Manager
  ↓
Audit
  ↓
Approval
  ↓
UX Researcher
  ↓
Audit
  ↓
Approval
  ↓
UX Architect
  ↓
Audit
  ↓
Approval
  ↓
UI Designer
  ↓
Audit
  ↓
Approval
  ↓
Figma Prompt Generator
```

This is a read-only comparison. Nothing below was fixed; every finding was verified directly
against current repository state (skill files, `workflow.json` contents, `architecture/*.md`
contents), not inferred.

## Missing Agents

- **No "Constitution Check" agent or discrete stage.** Nothing in `orchestrator`'s `WORKFLOW.md`,
  any `workflow.json`, or `architecture/` implements a runtime compliance check against
  `PROJECT_CONSTITUTION.md` as a step between Orchestrator and the first domain agent.
  Constitution conformance today is an authoring convention every skill's own files are expected
  to follow, not a checkable pipeline stage owned by any agent.
- **"Discovery" has no distinctly-named agent** — the closest existing equivalent is
  `project-intake`, which classifies the request into one of six canonical project types and
  extracts six context dimensions. This may be a naming difference rather than a functional gap;
  noted for completeness.
- **"Figma Prompt Generator" does not exist as an admitted agent.** The closest analogue is
  `ui-designer`'s own `figma-hand-off-package` output (bundled into its pre-approval work) and the
  standalone `figma-handoff` workflow (re-packages an already-approved `ui-specification` on
  request). Two governance proposals already anticipate a dedicated agent for this role under two
  different names: `PROJECT_CONSTITUTION_AMENDMENT_V1.md` Section 5 named it "Figma Handoff Prompt
  Agent"; `PROJECT_CONSTITUTION_AMENDMENT_V1.1.md` Section 3 renamed it "Design Handoff Agent" for
  tool-neutrality, producing `design-handoff.md`/`.json` with a `target_tool` field. **Neither
  amendment is approved**, and no skill folder for either name exists under `skills/`.
- **`audit-agent` and `approval-agent` exist as fully-specified skills but are not invoked
  anywhere.** They are complete, Foundation-compliant skill definitions (verified in
  `docs/archive/skill-audit/skill-compliance-matrix.json`) that no `workflow.json`, no `orchestrator` file,
  and no `architecture/*.md` document currently references or invokes. They are present in the
  roster but dormant in the pipeline.

## Missing Artifacts

- **No "Figma Prompt" / "Design Handoff" artifact family is registered.** `artifacts/registry/`
  has 19 families; none is named `figma-prompt`, `design-handoff`, or equivalent. The closest
  registered artifact, `figma-hand-off-package`, is explicitly flagged in the registry as "Not a
  `.md`/`.json` artifact" — a populated template-folder deliverable, not a schema-validated
  artifact pair, and it is produced *before* the UI gate rather than after it as the target implies.
- **No "Constitution Check" artifact** (e.g., a compliance-verification record) is registered
  anywhere.
- **`audit-report`, `approval-package`, and `approval-decision` are registered but never
  produced in practice** — no `workflow.json` names any of the three in its `execution_order`, so
  while the artifact *contracts* exist, no current workflow run would actually generate an
  instance of any of them.

## Missing Workflow Steps

Verified directly against all 8 `workflow.json` files (see `workflow-inventory.md` for the full
per-workflow breakdown):

- **Every workflow places exactly 3 human-approval gates** (after `prd`, `ux-decision-record`,
  `ui-specification`). The target pipeline calls for 5 (adding Business Analyst and UX Researcher)
  — matching `PROJECT_CONSTITUTION_AMENDMENT_V1.1.md` Section 1's proposed mandatory-gate list,
  which is not yet implemented in any `workflow.json`.
- **No workflow step anywhere invokes `audit-agent`.** Zero occurrences of `audit-agent` across
  all 8 `workflow.json` files (confirmed by direct search).
- **No workflow step anywhere invokes `approval-agent`.** Zero occurrences of `approval-agent`
  across all 8 `workflow.json` files (confirmed by direct search). Every existing gate is
  currently described (in `orchestrator/WORKFLOW.md`) as `orchestrator` presenting the artifact to
  the human directly.
- **No workflow has a step after the UI gate producing a distinct hand-off artifact.** In every
  full-pipeline workflow, `ui-designer`'s single step produces both `ui-specification` and
  `figma-hand-off-package` together, pre-gate — the target's final `Figma Prompt Generator` node
  implies a distinct step that runs only *after* the UI approval, which no workflow currently has.
- **No workflow has a "Constitution Check" step** immediately following Orchestrator, before the
  first domain agent.

## Responsibility Conflicts

**None found.** This snapshot re-confirms the finding already established across two prior
audits (`reports/archive/AUDIT_REPORT.md`, `docs/archive/skill-audit/skill-audit-report.md`): zero artifact families
claimed by more than one skill across all 12 skills' `skill-manifest.json` `artifacts` fields, and
zero identical responsibility strings across skills. The gap identified throughout this report is
entirely one of missing *wiring* — agents and artifacts that are fully specified but not
referenced by the orchestration/workflow/architecture layers — not of two skills disagreeing about
who owns what.

## Governance Gaps

- **Architecture documents are stale relative to the skill roster.** All four `architecture/*.md`
  files describe only the original 10 skills; `audit-agent` and `approval-agent` appear in zero of
  them (see `architecture-summary.md`).
- **`orchestrator`'s own contract is the least Foundation-compliant in the roster.** It is the only
  skill still on the legacy `skill-manifest.json` shape and the only one without a Foundation
  Contract Summary in its `SKILL.md` (see `docs/archive/skill-audit/skill-compliance-matrix.json`) —
  meaning the one skill responsible for routing to every other skill is currently the hardest of
  the twelve to introspect programmatically.
- **Eight domain skills assert more audit/approval integration in their compiled `SKILL.md` than
  their own `COLLABORATION_RULES.md` actually states** — a documentation-layer inconsistency
  already identified in `docs/archive/skill-audit/skill-audit-report.md`, restated here because it
  directly affects how reliably this pipeline could be automated against its own stated contracts
  today.
- **Two governance amendments are drafted but not approved.** `PROJECT_CONSTITUTION_AMENDMENT_V1.md`
  and `PROJECT_CONSTITUTION_AMENDMENT_V1.1.md` between them already specify most of what would
  close the gaps above (mandatory 5-gate approval flow, the Agent Execution Lifecycle, the renamed
  hand-off agent, the `approval-decision` artifact's required fields) — but per
  `PROJECT_CONSTITUTION.md` Section 9 (Change Management), neither takes effect until reviewed and
  approved. The governance design work is further along than the governance's actual, operative
  state.

## Summary

Every gap in this report is a **wiring gap, not a design gap**: the target pipeline's missing
pieces (Constitution Check, five approval gates, Audit before every gate, a distinct post-approval
hand-off stage) are either already fully specified in a pending amendment, already exist as a
dormant, uninvoked skill, or are a short, well-scoped addition to an otherwise complete and
internally consistent 12-skill roster. Closing this report's findings is a sequencing and
integration task against `orchestrator`, `workflows/`, and `architecture/` — not a task of
resolving conflicting or duplicated skill responsibilities, of which this snapshot found none.
