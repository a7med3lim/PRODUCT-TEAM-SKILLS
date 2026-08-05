# Workflow: design-system-only

## Purpose

Build or extend a design system with no accompanying product idea, PRD, or shipped product to
design around — "I want a design system, not a product."

## When to Use

- **Fresh entry:** `project-context.project_type == "design_system_only"`.
- **From an existing product:** `orchestrator`'s Existing Project Decision Point
  (`skills/orchestrator/DECISION_RULES.md`) selects this template when
  `project-context.requested_scope == "design_system_extraction"` — entered at step 2, since
  `existing-project-analyzer` already ran in `workflows/existing-product` and its
  `existing-project-analysis` is carried in as optional grounding rather than re-produced.

## Required Inputs

- The raw user request (fresh entry), or `existing-project-analysis` (extraction entry).

## Skills Involved (in order)

1. `project-intake` — classifies as `design_system_only` (fresh entry only; skipped on the
   extraction entry, which already has `project-context`). *(Stages 1, 2, 7 only.)*
2. `design-intelligence-analyzer` — runs in **Foundation Creation** mode if no existing system was
   referenced, **Audit** mode if a documented system was referenced, or **Recovery** mode if
   entered via `design_system_extraction` against an undocumented existing system. Produces
   `design-intelligence-report`. **Owns:** audit, analysis, foundation assessment. **Does not
   own:** tokens, components, variables, or implementation architecture — that is
   `design-system-engineer`'s. *(Stages 1, 2, 7 only — not a governed gate.)*
3. `design-system-engineer` — consumes `design-intelligence-report` as its mandate; produces
   `design-system-specification` (Token Architecture, Component Architecture, Variable
   Architecture, Implementation Mapping — Style Dictionary/Storybook/Figma Variables — Engineering
   Guide, Migration Guide, Governance Policy). **Owns:** tokens, components, variables,
   implementation architecture. **Does not own:** audit/analysis/foundation assessment (step 2's
   job) or screens/layouts/visual execution (`ui-designer`'s job — not invoked in this workflow,
   since there is no product to design screens for). *(Stages 1, 2, 7 only — not a governed gate.)*

No `business-analyst`, `product-manager`, `ux-researcher`, `ux-architect`, or `ui-designer` step —
there is no product to build business/UX/UI scope for.

## Execution Order

Sequential: `project-intake` → `design-intelligence-analyzer` → `design-system-engineer` →
Complete.

## Human Approval Points

**None.** Neither `design-intelligence-report` nor `design-system-specification` is a
`PROJECT_CONSTITUTION.md` Section 8 gate — both carry `approval_required: false` in the artifact
registry. A human may still read either artifact directly; no workflow step blocks on it. This is
a deliberate scoping decision (see `reports/phase-0/phase-0.4-gap-closure-audit.md` Section on Remaining Gaps for
the disclosed rationale): adding a sixth Constitution gate would be a governance change, out of
this phase's scope absent a confirmed governance violation.

## Generated Artifacts

`project-context` (fresh entry only), `design-intelligence-report`, `design-system-specification`.
