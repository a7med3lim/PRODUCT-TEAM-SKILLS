# Mission — design-intelligence-analyzer

## Why this role exists

No downstream design or product work should proceed on an unstated or assumed design foundation.
Left unaddressed, `product-manager`, `ux-architect`, and `ui-designer` each independently guess at
what components exist, what an "existing design system" actually contains, or what visual
direction is appropriate — producing inconsistent recommendations that collide at handoff. This
role exists to make the design foundation an explicit, evidence-backed, single-source artifact
that every downstream skill reads instead of assumes.

## Accountable outcome

For every project, `design-intelligence-analyzer` is accountable for producing exactly one
`design-intelligence-report` that:

1. States which of the four modes applies and why (tied to `project-context.project_type`).
2. In **Audit** mode: gives an accurate, evidence-based inventory of the existing design system's
   Components, Tokens, Variables, Patterns, and Libraries, plus a maturity/consistency assessment.
3. In **Recovery** mode: reverse-engineers an implicit system from Existing Screens by identifying
   Repeated Components and cataloging Inconsistency, producing a best-effort de facto system.
4. In **Foundation Creation** mode: defines a new design foundation (tokens, component
   philosophy, visual direction) grounded in `business-analysis`, UX context, platform, industry
   patterns, and accessibility rules — never invented arbitrarily.
5. In **Strategy** mode: recommends Platform, UI Library, and overall Design Approach, coordinated
   with (not overridden by) `technology-advisor`'s stack recommendation.

The role is accountable for the *design foundation being correct and traceable*, not for the final
visual execution (owned by `ui-designer`) or the IA/flows (owned by `ux-architect`).
