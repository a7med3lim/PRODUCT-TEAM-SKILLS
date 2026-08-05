# Decision Rules — Entry Layer

## Field-mapping correction (flagged up front, per this phase's "STOP AND REPORT BEFORE
MODIFYING" instruction)

Scenario 6 below (Prompt Engineering) was originally specified with `requested_scope:
prompt_engineering`. That value **does not exist** in the already-finalized `requested_scope`
enum (`product_audit`, `product_enhancement`, `migration`, `design_system_extraction`,
`documentation_recovery`, `full_evolution`, `ai_workflow_improvement` — established in Phase 0.4).
The real, finalized routing for a standalone prompt-engineering request is
**`project_type: prompt_engineering_request`** with `requested_scope: null`, established in Phase
0.4/0.5 and already wired through `workflows/prompt-engineering-only/`. This document uses the
corrected mapping. All 6 other scenarios match the task's literal specification exactly — no
other correction was needed.

## Decision Boundary (read before applying any rule below)

> **Entry Layer may:** recommend classification.
> **Entry Layer must NOT:** make workflow decisions.
>
> Allowed: *"Detected existing_product + migration."*
> Not allowed: *"Run migration workflow."*
>
> `orchestrator` remains the authority.

Every rule below produces a **recommended** `detected_intent`/`project_type`/`requested_scope`
triplet — never a workflow selection, never a skill invocation. The output is always handed to
`project-intake` (via the CLI) for final, authoritative classification.

## Signal reuse

These rules reuse the same underlying signals `project-intake/DECISION_RULES.md` already defines
(has_prd, has_shipped_product, has_documented_design_system, is_discrete_addition,
is_intentional_overhaul, is_design_system_only_request, is_prompt_engineering_only_request), plus
the `requested_scope`-narrowing signals from Phase 0.4. No new signal is invented here — the Entry
Layer applies a lighter-weight, earlier pass over the same signal vocabulary.

## The 7 supported entry scenarios

### 1. New Product
- **Example:** *"I want to build a SaaS product."*
- **Signal:** no existing product, no existing repository/design-system reference.
- **Recommended `detected_intent`:** `new_product`
- **Recommended `project_type`:** `idea`
- **Recommended `requested_scope`:** `null`

### 2. Existing Product
- **Example:** *"I have an existing app and want improvements."*
- **Signal:** has_shipped_product = true, no migration/audit/design-system-only language.
- **Recommended `detected_intent`:** `existing_product_improvement`
- **Recommended `project_type`:** `existing_product`
- **Recommended `requested_scope`:** `null` (left for `project-intake` to narrow further, e.g. to
  `product_enhancement`/`full_evolution`, once more detail is gathered)

### 3. Product Migration
- **Example:** *"I need to migrate my product from Angular to React."*
- **Signal:** has_shipped_product = true, explicit migration/technology-change language.
- **Recommended `detected_intent`:** `product_migration`
- **Recommended `project_type`:** `existing_product`
- **Recommended `requested_scope`:** `migration`

### 4. Design System Only
- **Example:** *"I need to build a design system."*
- **Signal:** is_design_system_only_request = true, no reference to an underlying product build.
- **Recommended `detected_intent`:** `design_system_only`
- **Recommended `project_type`:** `design_system_only`
- **Recommended `requested_scope`:** `null`

### 5. Design Audit
- **Example:** *"Audit my current design."*
- **Signal:** has_documented_design_system = true (or has_shipped_product = true with a design
  focus), explicit audit/review language, no build/change request.
- **Recommended `detected_intent`:** `design_audit`
- **Recommended `project_type`:** `existing_design_system` (or `existing_product` if the audit
  target is a product's design rather than a standalone design system — `project-intake`
  disambiguates using its own fuller signal set)
- **Recommended `requested_scope`:** `product_audit`

### 6. Prompt Engineering — **corrected mapping, see note above**
- **Example:** *"I need better prompts for my AI agent."*
- **Signal:** is_prompt_engineering_only_request = true, no product/design-system build request.
- **Recommended `detected_intent`:** `prompt_engineering`
- **Recommended `project_type`:** `prompt_engineering_request` *(corrected from the literal spec's
  `requested_scope: prompt_engineering`, which does not exist in the finalized enum)*
- **Recommended `requested_scope`:** `null`

### 7. AI Workflow Improvement
- **Example:** *"I want to improve my AI automation workflow."*
- **Signal:** has_shipped_product = true (an existing AI workflow/system), explicit
  workflow-improvement language, `system_category: ai-workflow` per Phase 0.4.
- **Recommended `detected_intent`:** `ai_workflow_improvement`
- **Recommended `project_type`:** `existing_product`
- **Recommended `requested_scope`:** `ai_workflow_improvement`

## Confidence

`confidence` is a plain 0.0–1.0 float reflecting how cleanly the raw request matched exactly one
scenario's signal set. Multiple-signal matches (e.g. text that reads as both Migration and Design
Audit) lower `confidence` and should trigger a follow-up question (`WORKFLOW.md` Step 3) rather
than a forced pick. `confidence` is never used as a gate condition anywhere downstream — it is
informational only, for the human reviewing `entry_request` via `ai-team intake`.
