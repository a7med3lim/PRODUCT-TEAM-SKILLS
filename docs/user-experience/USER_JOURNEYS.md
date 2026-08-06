# User Journeys — Idea to Delivered Project

The complete, step-by-step journey for each of the 7 supported entry scenarios
(`entry-layer/DECISION_RULES.md`), following the canonical stage sequence:

```
User Intent
   ↓
Entry Layer Detection
   ↓
Required Questions
   ↓
Project Manifest Creation
   ↓
Project Context Creation
   ↓
Workflow Selection
   ↓
Skills Execution
   ↓
Artifacts Produced
   ↓
Approval Points
   ↓
Completion
```

Every stage below cites the canonical document that actually governs it — this document narrates
the journey, it does not redefine any of the underlying rules. See `SCENARIO_MATRIX.md` for the
condensed table form of the same 7 journeys.

---

## 1. New Product

**User Intent:** *"I want to build a SaaS platform."*

1. **Entry Layer Detection** (`entry-layer/DECISION_RULES.md` Scenario 1) — no existing product,
   no repository/design-system reference detected → recommends `detected_intent: new_product`,
   `project_type: idea`.
2. **Required Questions** (`FAQ.md`'s New Product flow) — what are you building, target users,
   platform, language, brand, design requirements — asked via `ai-team start`'s follow-up step
   (`entry-layer/WORKFLOW.md` Step 3) and/or the Initialization Wizard's Project Classification
   phase (`runtime/cli/INIT_WIZARD.md`).
3. **Project Manifest Creation** — `ai-team init` writes `.ai-team/project.manifest.json`'s
   Identity + Repository Information at Bootstrap step 1a (`runtime/cli/BOOTSTRAP.md`).
4. **Project Context Creation** — `project-intake` classifies the raw answers into
   `project_type: idea` (Bootstrap step 3), `project-context.yaml` is written/re-written
   (steps 2/4), and `.ai-team/project-context.json` cache + manifest Classification section are
   updated (step 4a).
5. **Workflow Selection** — `architecture/workflow-map.md`'s Selection Logic maps `idea` →
   `new-product` workflow (Bootstrap step 5).
6. **Skills Execution** — `orchestrator`, `project-intake`, `project-lifecycle-manager`,
   `business-analyst`, `design-intelligence-analyzer`, `technology-advisor`, `product-manager`,
   `ux-researcher`, `ux-architect`, `ui-designer`, `design-prompt-generator`, `audit-agent`,
   `approval-agent`, `project-delivery-generator` (`workflows/new-product/workflow.json`
   `skills_involved`).
7. **Artifacts Produced** — `project-context`, `business-analysis`, `design-intelligence-report`,
   `technology-recommendation`, `prd`, `ux-research-package`, `ux-decision-record`,
   `ui-specification`, `design-generation-prompt`, `figma-design-prompt`,
   `implementation-context`, `component-generation-guide`, `figma-hand-off-package`,
   `audit-report`, `approval-package`, `approval-decision`, `project-delivery-package`.
8. **Approval Points** — after `business-analysis`, after `prd`, after `ux-research-package`,
   after `ux-decision-record`, after `ui-specification` (the five Constitution-mandated gates,
   `PROJECT_CONSTITUTION.md` Section 6).
9. **Completion** — `project-delivery-package` produced; `project.manifest.json`'s
   `lifecycle_summary` reflects the final `current_phase`/`last_completed_milestone`.

---

## 2. Existing Product Improvement

**User Intent:** *"I have an existing app and want improvements."*

1. **Entry Layer Detection** (Scenario 2) — has_shipped_product = true, no migration/audit/
   design-system-only language → `detected_intent: existing_product_improvement`,
   `project_type: existing_product`.
2. **Required Questions** (`FAQ.md`'s Existing Product flow) — repository, current technology,
   current problems, desired outcome.
3. **Project Manifest Creation** — same as Scenario 1, step 1a.
4. **Project Context Creation** — `project-intake` classifies as `existing_product`; since this
   `project_type` is one of the two existing-project types, the **Existing Project Decision
   Point** (`skills/orchestrator/DECISION_RULES.md`) evaluates `requested_scope` — here absent, so
   the pre-Phase-0.4 default applies (proceed to `existing-product` workflow).
5. **Workflow Selection** — `existing_product` → `existing-product` workflow.
6. **Skills Execution** — same roster as New Product, plus `existing-project-analyzer` as the
   conditional first step (`workflows/existing-product/workflow.json`).
7. **Artifacts Produced** — adds `existing-project-analysis` ahead of the New Product artifact
   list (same 15 downstream artifacts).
8. **Approval Points** — the same five gates as New Product.
9. **Completion** — `project-delivery-package` produced.

---

## 3. Product Migration

**User Intent:** *"I need to migrate my product from Angular to React."*

1. **Entry Layer Detection** (Scenario 3) — has_shipped_product = true, explicit
   migration/technology-change language → `detected_intent: product_migration`,
   `project_type: existing_product`, `requested_scope: migration`.
2. **Required Questions** — repository, current technology, target technology, migration
   constraints (`FAQ.md`'s Migration flow, an extension of the Existing Product question set).
3. **Project Manifest Creation** — as above.
4. **Project Context Creation** — `project-intake` classifies `existing_product` +
   `requested_scope: migration`; the Existing Project Decision Point's `migration` rule fires:
   **select the `migration` workflow template instead of `existing-product`**
   (`skills/orchestrator/DECISION_RULES.md`).
5. **Workflow Selection** — `migration` workflow.
6. **Skills Execution** — `orchestrator`, `project-lifecycle-manager`, `technology-advisor`,
   `design-system-engineer` (`workflows/migration/workflow.json`) — a deliberately narrow roster;
   no business-analysis/UX/UI pipeline, since migration is scoped to a technology plan, not a
   redesign.
7. **Artifacts Produced** — `technology-recommendation`, `design-system-specification`.
8. **Approval Points** — none (`workflows/migration/workflow.json`'s `human_approval_points` is
   empty — a deliberately non-gated, advisory-output workflow; see
   `PROJECT_CONSTITUTION.md` Section 6's gate list for why migration output — a technology
   recommendation — is advisory rather than gated, per Constitution Principle 8, Technology
   Advisory Only).
9. **Completion** — migration plan delivered; no `project-delivery-package` (out of this
   workflow's scope).

---

## 4. Design System Only

**User Intent:** *"I need to build a design system."*

1. **Entry Layer Detection** (Scenario 4) — is_design_system_only_request = true, no underlying
   product build reference → `detected_intent: design_system_only`,
   `project_type: design_system_only`.
2. **Required Questions** (`FAQ.md`'s Design System flow) — existing Figma, brand, platforms,
   tokens, framework.
3. **Project Manifest Creation** — as above.
4. **Project Context Creation** — `project-intake` classifies `design_system_only` directly (not
   an existing-project type, so the Existing Project Decision Point does not apply).
5. **Workflow Selection** — `design_system_only` → `design-system-only` workflow.
6. **Skills Execution** — `orchestrator`, `project-intake`, `project-lifecycle-manager`,
   `design-intelligence-analyzer`, `design-system-engineer`
   (`workflows/design-system-only/workflow.json`).
7. **Artifacts Produced** — `project-context`, `design-intelligence-report`,
   `design-system-specification`.
8. **Approval Points** — none (`human_approval_points` empty — the design system specification is
   reviewed via `design-system-engineer`'s own `REVIEW_CRITERIA.md`/`QUALITY_CHECKLIST.md`, not a
   Constitution gate, since it precedes any product-shaped artifact).
9. **Completion** — `design-system-specification` delivered.

---

## 5. Design Audit

**User Intent:** *"Audit my current design system."*

1. **Entry Layer Detection** (Scenario 5) — has_documented_design_system = true (or
   has_shipped_product = true with a design focus), explicit audit/review language →
   `detected_intent: design_audit`, `project_type: existing_design_system` (or
   `existing_product`, disambiguated by `project-intake`'s fuller signal set — see
   `entry-layer/DECISION_RULES.md`), `requested_scope: product_audit`.
2. **Required Questions** — existing Figma/design files, scope of the audit, known pain points
   (`FAQ.md`'s Design Audit flow).
3. **Project Manifest Creation** — as above.
4. **Project Context Creation** — `project-intake` classifies `existing_product`/
   `existing_design_system` + `requested_scope: product_audit`; the Existing Project Decision
   Point's `product_audit` rule fires: **terminate after `existing-project-analysis`** — do not
   select `business-analyst` or any further step (`skills/orchestrator/DECISION_RULES.md`).
5. **Workflow Selection** — `existing-product` workflow template, short-circuited at step 1.
6. **Skills Execution** — `orchestrator`, `project-intake`, `existing-project-analyzer`,
   `project-lifecycle-manager` only — the pipeline stops immediately after analysis.
7. **Artifacts Produced** — `project-context`, `existing-project-analysis` (optionally passed
   through `audit-agent`'s self-review tier, never a Constitution gate).
8. **Approval Points** — none — the decision point explicitly terminates before any gated
   artifact is reached.
9. **Completion** — `existing-project-analysis` delivered as the audit result.

---

## 6. Prompt Engineering

**User Intent:** *"I need better prompts for my AI agent."*

**Note:** this scenario uses the corrected field mapping established in Phase 0.6
(`entry-layer/DECISION_RULES.md`'s "Field-mapping correction" section) —
`project_type: prompt_engineering_request`, not a `requested_scope` value (no
`requested_scope: prompt_engineering` exists in the finalized enum).

1. **Entry Layer Detection** (Scenario 6) — is_prompt_engineering_only_request = true, no
   product/design-system build request → `detected_intent: prompt_engineering`,
   `project_type: prompt_engineering_request`.
2. **Required Questions** (`FAQ.md`'s Prompt Engineering flow) — AI model, current prompt,
   expected behavior, evaluation criteria.
3. **Project Manifest Creation** — as above.
4. **Project Context Creation** — `project-intake` classifies `prompt_engineering_request`
   directly (not an existing-project type).
5. **Workflow Selection** — `prompt_engineering_request` → `prompt-engineering-only` workflow.
6. **Skills Execution** — `orchestrator`, `project-intake`, `project-lifecycle-manager`,
   `prompt-engineer` (`workflows/prompt-engineering-only/workflow.json`).
7. **Artifacts Produced** — `project-context`, `ai-prompt-engineering-package`.
8. **Approval Points** — none (`human_approval_points` empty).
9. **Completion** — `ai-prompt-engineering-package` delivered.

---

## 7. AI Workflow Improvement

**User Intent:** *"I want to improve my AI automation workflow."*

1. **Entry Layer Detection** (Scenario 7) — has_shipped_product = true (an existing AI
   workflow/system), explicit workflow-improvement language, `system_category: ai-workflow` →
   `detected_intent: ai_workflow_improvement`, `project_type: existing_product`,
   `requested_scope: ai_workflow_improvement`.
2. **Required Questions** — current AI workflow description, pain points, desired outcome, AI
   model(s) in use (`FAQ.md`'s AI Workflow Improvement flow, borrowing from both the Existing
   Product and Prompt Engineering question sets).
3. **Project Manifest Creation** — as above.
4. **Project Context Creation** — `project-intake` classifies `existing_product` +
   `requested_scope: ai_workflow_improvement`; the Existing Project Decision Point's
   `ai_workflow_improvement` rule fires: **route directly to `prompt-engineer`** (skipping
   `business-analyst`/`product-manager`/UX/UI), carrying `existing-project-analysis` as the
   feature-description source; terminate at `ai-prompt-engineering-package`
   (`skills/orchestrator/DECISION_RULES.md`).
5. **Workflow Selection** — `existing-product` workflow template, rerouted directly to
   `prompt-engineer`.
6. **Skills Execution** — `orchestrator`, `project-intake`, `existing-project-analyzer`,
   `project-lifecycle-manager`, `prompt-engineer`.
7. **Artifacts Produced** — `project-context`, `existing-project-analysis`,
   `ai-prompt-engineering-package`.
8. **Approval Points** — none — this decision-point route terminates before any gated artifact.
9. **Completion** — `ai-prompt-engineering-package` delivered, informed by the existing project's
   analysis.

---

## Cross-cutting notes

- **Every journey above starts optionally at `ai-team start`** (Entry Layer, Phase 0.6) — a human
  can also skip straight to `ai-team init` and answer the Wizard directly; the Entry Layer only
  pre-fills, never gates, entry (`entry-layer/WORKFLOW.md`).
- **`entry_request`/`project-intake`'s classification are always a two-step process**: the Entry
  Layer's recommendation is never final; `project-intake` re-applies its own rules regardless of
  whether `ai-team start` ran first (`entry-layer/RESPONSIBILITIES.md`'s non-overlap statement).
- **Only two of the seven journeys reach a Constitution-gated approval point** (New Product,
  Existing Product Improvement) — the other five (Migration, Design System Only, Design Audit,
  Prompt Engineering, AI Workflow Improvement) are intentionally narrower, advisory, or
  short-circuited flows per `skills/orchestrator/DECISION_RULES.md`'s Existing Project Decision
  Point and each workflow's own scope.
