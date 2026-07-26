# Input Contract — design-intelligence-analyzer

## Required input

- **`task_assignment`** — the invocation object from `orchestrator` (per `task-assignment`
  artifact), including `project_id` and the skill's assigned task.
- **`project_context`** — the `project-context` artifact from `project-intake`, at minimum
  containing:
  - `project_type` (one of the six canonical types, §3 of the shared spec) — drives mode
    selection; this skill does not re-classify it.
  - `platform_signal` (if known) — web / native / hybrid / unspecified.
  - Design-relevant notes captured at intake (e.g., "has a documented design system named X",
    "existing product, no design system", "greenfield idea").

## Preconditions by mode

| Mode | Precondition |
|---|---|
| Audit | `project_context` (or attached documentation references) must describe or point to the existing design system's components/tokens/variables/patterns/libraries. If evidence is too sparse to audit, this skill reports the gap rather than fabricating an inventory. |
| Recovery | `project_context` must describe or point to Existing Screens (a screen inventory, descriptions, or references) sufficient to identify repeated elements. |
| Foundation Creation | `project_context` must at minimum state platform signal and audience notes. `business-analysis` and `ux-research-package` are strongly preferred but not hard-blocking — their absence is flagged as reduced confidence (see DECISION_RULES.md), not a hard failure. |
| Strategy | `project_context` must flag Platform/UI Library/Design Approach as undecided; `technology-recommendation`, if already produced, is optional context. |

## Optional input

- **`business_analysis`** — the `business-analysis` artifact, when already produced. Required as a
  grounding source for Foundation Creation whenever available; its absence degrades confidence but
  does not block.
- **`ux_research_package`** — the `ux-research-package` artifact, when already produced. Same
  treatment as `business_analysis`.
- **`technology_recommendation`** — the `technology-recommendation` artifact, when already
  produced. Used only for coherence-checking in Strategy mode, never adopted as this skill's own
  authority.
- **`knowledge_refs`** — references into `knowledge/industries` and `knowledge/accessibility`
  relevant to the project's industry and target audience.

## Rejection conditions

This skill returns a blocking gap to `orchestrator` (does not proceed to produce a report) when:
- `project_context.project_type` is absent or not one of the six canonical types.
- The mode implied by `project_type` cannot be determined even after applying the inheritance
  rules in DECISION_RULES.md (e.g., a `Redesign` with no indication of the prior system's state).
- Audit mode is selected but zero design-system evidence is supplied (an audit cannot run against
  nothing — this differs from Foundation Creation, where absence of a system is the expected
  starting condition).
