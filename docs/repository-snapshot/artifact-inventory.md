# Artifact Inventory

Read directly from `artifacts/registry/artifact-registry.json` (registry version 1.0, 19 artifact
families). Status lifecycle is the four-value enum every artifact schema in this repository
carries as its `status` tracking field (`draft` → `in_review` → `approved` → `superseded`), per
`PROJECT_CONSTITUTION.md` Section 4 and `skills/_foundation/ARTIFACT_STANDARD.md`; a finer
ten-state process refinement of this lifecycle is proposed (not yet in force) in
`PROJECT_CONSTITUTION_AMENDMENT_V1.1.md` Section 2.

| Artifact | Owner Skill | Producer | Consumers | `.md`/`.json` | Status Lifecycle |
|---|---|---|---|---|---|
| `workflow-plan` | orchestrator | orchestrator | project-lifecycle-manager, human | Both (registry `schema_location` present) | draft → in_review → approved → superseded |
| `task-assignment` | orchestrator | orchestrator | invoked-skill (per assignment) | Both | draft → in_review → approved → superseded |
| `project-status` | orchestrator | orchestrator | human, project-lifecycle-manager | Both | draft → in_review → approved → superseded |
| `project-context` | project-intake | project-intake | orchestrator, business-analyst, design-intelligence-analyzer, technology-advisor, product-manager, ux-researcher, ux-architect, ui-designer | Both | draft → in_review → approved → superseded |
| `mvp-plan` | project-lifecycle-manager | project-lifecycle-manager | orchestrator, product-manager | Both | draft → in_review → approved → superseded (singleton, updated in place with new version per change) |
| `change-request` | project-lifecycle-manager | project-lifecycle-manager | orchestrator, product-manager, ux-architect, ui-designer | Both | **Numbered** (`change-request-<n>`) — draft → in_review → approved/rejected → applied; immutable once applied |
| `decision-record` | project-lifecycle-manager | project-lifecycle-manager | all-skills | Both | **Numbered** (`decision-record-<n>`) — immutable once recorded |
| `approval-log` | project-lifecycle-manager | project-lifecycle-manager | orchestrator, human | Both | Append-only singleton — entries never edited, only added |
| `design-intelligence-report` | design-intelligence-analyzer | design-intelligence-analyzer | product-manager, ux-architect, ui-designer | Both | draft → in_review → approved → superseded |
| `technology-recommendation` | technology-advisor | technology-advisor | product-manager, ui-designer | Both | draft → in_review → approved → superseded (advisory-only; acceptance recorded separately as a `decision-record`) |
| `business-analysis` | business-analyst | business-analyst | product-manager, ux-researcher, design-intelligence-analyzer | Both | draft → in_review → approved → superseded |
| `prd` | product-manager | product-manager | ux-researcher, ux-architect, ui-designer, orchestrator | Both (file naming override: `PRD.md`/`PRD.json`) | draft → in_review → approved → superseded — **mandatory human-approval gate** |
| `ux-research-package` | ux-researcher | ux-researcher | ux-architect, product-manager (feedback loop via orchestrator) | Both | draft → in_review → approved → superseded |
| `ux-decision-record` | ux-architect | ux-architect | ui-designer | Both | draft → in_review → approved → superseded — **mandatory human-approval gate** |
| `ui-specification` | ui-designer | ui-designer | orchestrator, human, figma-hand-off-package (packaging step) | Both | draft → in_review → approved → superseded — **mandatory human-approval gate** |
| `figma-hand-off-package` | ui-designer | ui-designer | external-figma-build-tooling, human | **Neither** — registry states `schema_location: null`; not a `.md`/`.json` pair. Lives at `templates/figma-hand-off/00-ai-design-instructions` … `08-figma-build-instructions` | Populated only after `ui-specification` is approved |
| `audit-report` | audit-agent | audit-agent | orchestrator, approval-agent | Both | draft → in_review → approved → superseded (tracks the report's own review state, not the audited artifact's) |
| `approval-package` | approval-agent | approval-agent | human | Both | draft → in_review → approved → superseded |
| `approval-decision` | approval-agent | approval-agent | project-lifecycle-manager, orchestrator | Both | Immutable once finalized (non-`deferred` outcome); a re-review produces a new pair, not an edit |

## Notes

- **17 of 19 artifacts ship as a genuine `.md`+`.json` pair**, per `PROJECT_CONSTITUTION.md`
  Section 4 and Principle 1 (Artifact First). The sole documented exception is
  `figma-hand-off-package`, explicitly recorded in the registry as "Not a `.md`/`.json` artifact"
  — a structured template-folder deliverable instead.
- **Ownership is fully non-overlapping.** No artifact family in the registry is claimed by more
  than one skill (verified in a prior audit pass; unchanged since).
- **Three artifacts carry the registry's own `added_note` flag** (`audit-report`,
  `approval-package`, `approval-decision`): each states explicitly that it was "added in a Phase 1
  skills-foundation evolution" and is "not yet wired into `architecture/artifact-flow.md` or any
  `workflow.json`." This is registry-documented, not an inference — see `missing-gaps-report.md`.
- **Numbered vs. singleton artifacts:** `change-request` and `decision-record` are the two
  registry-flagged numbered families (`numbered: true`); every other artifact is a singleton per
  `project_id`, versioned via its `status`/`version` fields rather than a numeric filename suffix.
