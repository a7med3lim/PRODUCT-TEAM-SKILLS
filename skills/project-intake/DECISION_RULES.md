# Decision Rules — project-intake

## Classification Rules (applied in order; first match wins)

Evaluate against the extracted signals: `has_prd`, `has_shipped_product`,
`has_documented_design_system`, `is_discrete_addition`, `is_intentional_overhaul`.

1. **If** the input includes a structured PRD-like document (explicit requirements, goals, user
   stories, or acceptance criteria sections, or is self-identified as a PRD) **then** classify as
   **PRD**, regardless of whether a shipped product also exists (a PRD for a net-new initiative
   inside an existing company still classifies as PRD — the presence of a formal spec takes
   precedence because it changes how `product-manager` should engage).
2. **Else if** no shipped product is referenced at all **then** classify as **Idea**.
3. **Else if** a shipped product exists **and** a documented, reusable design system is
   explicitly referenced (named system, style guide, component library, tokens) **then**:
   - **if** the request is a discrete, additive change **then** classify as **Feature Request**
     (Design System Status = documented is still recorded; `design-intelligence-analyzer` will
     audit it).
   - **else if** the request is an intentional overhaul of UX/UI **then** classify as
     **Redesign**.
   - **else** (the request is about the system/product broadly, not a specific change) classify
     as **Existing Design System**.
4. **Else if** a shipped product exists **without** a documented design system:
   - **if** the request is a discrete, additive change **then** classify as **Feature Request**.
   - **else if** the request is an intentional overhaul of UX/UI **then** classify as
     **Redesign**.
   - **else** classify as **Existing Product**.
5. **If** signals conflict (e.g., both "discrete addition" and "overhaul" language present) **then**
   prefer **Redesign** only if the overhaul language covers multiple core flows/screens; prefer
   **Feature Request** if the change is confined to one flow/feature — and set confidence to
   `medium` or lower, with the conflict recorded in the rationale and as an open question.

## Confidence Levels

- **High** — signals are explicit and non-contradictory (e.g., an attached PRD; an explicit
  "we already have X live with Y users").
- **Medium** — classification is well-supported but one dimension is inferred rather than stated
  (e.g., platform assumed from product category).
- **Low** — two or more signals conflict, or the request is too short/vague to confidently
  distinguish between two adjacent types (most often Idea vs. Feature Request, or Existing
  Product vs. Existing Design System). Low confidence always produces an open question and
  `status: "draft"`.

## Decision Authority

- `project-intake` **decides alone**: the `project_type` classification, the content and
  completeness of the six context dimensions, confidence level, and open questions. No other
  skill may override this classification directly.
- `project-intake` **does not decide**: whether the project is worth pursuing, what the MVP
  actually contains, what technology to use, or what the design direction should be — those
  remain silent/unset in `project-context` beyond the raw signal captured.
- **Escalation triggers** (raise to `orchestrator`, do not resolve unilaterally):
  - Classification confidence is `low`.
  - The raw request is self-contradictory about whether a product already exists.
  - The raw request supplies no usable signal for 3 or more of the six required dimensions.
  - A re-invocation (due to `change-request`) would change `project_type` from its previously
    approved value — this always requires `orchestrator`-mediated human confirmation before the
    new `project-context` supersedes the old one.
