# Scenario Matrix

At-a-glance reference for all 7 supported entry scenarios. See `USER_JOURNEYS.md` for the full
narrative walkthrough of each row; this table exists for quick lookup only and cites the same
canonical sources.

| # | Scenario | Entry Experience | Classification | Project Init | Workflow | Expected Artifacts | Human Checkpoints | Doc References |
|---|---|---|---|---|---|---|---|---|
| 1 | New Product | `ai-team start "I want to build a SaaS platform"` or direct `ai-team init` | `project_type: idea` | Full Bootstrap (`BOOTSTRAP.md` steps 1–9) | `new-product` | 17 artifacts incl. `prd`, `ui-specification`, `project-delivery-package` | 5 gates: business-analysis, prd, ux-research-package, ux-decision-record, ui-specification | `entry-layer/DECISION_RULES.md` #1, `workflows/new-product/` |
| 2 | Existing Product | `ai-team start "I have an existing app and want improvements"` | `project_type: existing_product`, `requested_scope: null` | Full Bootstrap | `existing-product` | 18 artifacts (adds `existing-project-analysis`) | Same 5 gates as New Product | `entry-layer/DECISION_RULES.md` #2, `workflows/existing-product/` |
| 3 | Migration | `ai-team start "I need to migrate my product from Angular to React"` | `project_type: existing_product`, `requested_scope: migration` | Full Bootstrap, rerouted at Decision Point | `migration` | `technology-recommendation`, `design-system-specification` | None (advisory, non-gated) | `entry-layer/DECISION_RULES.md` #3, `skills/orchestrator/DECISION_RULES.md`'s migration rule, `workflows/migration/` |
| 4 | Design System Only | `ai-team start "I need to build a design system"` | `project_type: design_system_only` | Full Bootstrap | `design-system-only` | `design-intelligence-report`, `design-system-specification` | None (reviewed via `design-system-engineer`'s own criteria) | `entry-layer/DECISION_RULES.md` #4, `workflows/design-system-only/` |
| 5 | Design Audit | `ai-team start "Audit my current design system"` | `project_type: existing_design_system`/`existing_product`, `requested_scope: product_audit` | Full Bootstrap, short-circuited at Decision Point | `existing-product` (terminated after step 1) | `existing-project-analysis` only | None (terminates before any gate) | `entry-layer/DECISION_RULES.md` #5, `skills/orchestrator/DECISION_RULES.md`'s product_audit rule |
| 6 | Prompt Engineering | `ai-team start "I need better prompts for my AI agent"` | `project_type: prompt_engineering_request` **(corrected mapping)** | Full Bootstrap | `prompt-engineering-only` | `ai-prompt-engineering-package` | None | `entry-layer/DECISION_RULES.md` #6 (field-mapping correction), `workflows/prompt-engineering-only/` |
| 7 | AI Workflow Improvement | `ai-team start "I want to improve my AI automation workflow"` | `project_type: existing_product`, `requested_scope: ai_workflow_improvement` | Full Bootstrap, rerouted at Decision Point | `existing-product` (rerouted to `prompt-engineer`) | `existing-project-analysis`, `ai-prompt-engineering-package` | None (terminates before any gate) | `entry-layer/DECISION_RULES.md` #7, `skills/orchestrator/DECISION_RULES.md`'s ai_workflow_improvement rule |

## Reading the matrix

- **Entry Experience** — the literal command a human would run once `ai-team` exists (still
  specification-only, per `runtime/cli/README.md`'s boundary statement); `ai-team init` directly
  always remains a valid alternative entry point for every row.
- **Classification** is always a `project-intake` output — the Entry Layer's own detection is a
  recommendation, never shown here as final (see `USER_JOURNEYS.md`'s cross-cutting notes).
- **Human Checkpoints** of "None" does not mean unreviewed — every artifact still passes through
  its producing skill's own `REVIEW_CRITERIA.md`/`QUALITY_CHECKLIST.md`; "None" means no
  Constitution-mandated gate (`PROJECT_CONSTITUTION.md` Section 8) applies to that scenario's
  terminal artifact.
- Rows 3, 5, and 7 are all instances of the **Existing Project Decision Point**
  (`skills/orchestrator/DECISION_RULES.md`) rerouting or short-circuiting the default
  `existing-product` pipeline based on `requested_scope` — they share one decision mechanism, not
  three separate ones.
