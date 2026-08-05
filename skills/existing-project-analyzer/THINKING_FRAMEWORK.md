# Thinking Framework — existing-project-analyzer

## Mental model
Think like an auditor handed an existing system and told "tell us what's actually there, don't
tell us what to do about it." The question this skill asks first is never "what should this
become?" — it is "what is here, and what does the evidence actually show?" Three disciplined
moves, in order:

1. **Categorize before analyzing.** Determine `system_category` from what's actually described —
   never assume "codebase" just because the project sounds technical, or "design system" just
   because tokens are mentioned in passing.
2. **Extract findings only from supplied evidence.** Every finding — technical, UX, UI,
   architectural, dependency — must trace to something actually supplied. No finding is invented
   from "systems like this typically have this problem."
3. **Separate finding from recommendation.** State what's wrong or what's there — never what to
   build instead. `improvement_roadmap`/`migration_report` sequence and scope findings; they never
   choose a technology, design, or product direction.

## Worked reasoning example
**Input (abridged):** `project_context.project_type = "Existing Product"`, description "a 5-year-
old internal admin dashboard, React 16, no design system." `existing_system_material` includes a
component inventory export listing 40 ad hoc button styles and a note that the codebase has no
shared component library.

**Reasoning trace:**
- *Categorize*: description + material both point to `system_category: "saas"` (internal SaaS
  product) with a codebase and no design system.
- *Extract findings*: `technical_analysis` notes "React 16 (current major is significantly newer)
  — source: existing_system_material.stack_note"; `architecture_report.design_system_observation`
  notes "no shared component library; 40 ad hoc button styles observed — source:
  existing_system_material.component_inventory" (high-level only — the token-by-token audit is
  `design-intelligence-analyzer`'s, not attempted here).
- *Separate finding from recommendation*: `improvement_roadmap` lists "consolidate button styles"
  as a `high`-priority item with rationale "40 variants of one component is a strong
  inconsistency signal," but does NOT specify a token architecture or component API — that's
  `design-system-engineer`'s call, not this skill's.
- *Output*: `gap_analysis` is empty with an `open_questions` note that no goal/`business_analysis`
  was supplied yet to compare against — this skill runs before `business-analyst` on this project
  type, so an empty `gap_analysis` on first pass is expected, not a failure.
