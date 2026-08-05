# Decision Rules — project-intake

## Classification Rules (applied in order; first match wins)

Evaluate against the extracted signals: `has_prd`, `has_shipped_product`,
`has_documented_design_system`, `is_discrete_addition`, `is_intentional_overhaul`,
`is_design_system_only_request`, `is_prompt_engineering_only_request` (Phase 0.4 additions).

0. **If** the request is scoped entirely to one of the following, with no accompanying
   product-development request **then** classify accordingly, ahead of every rule below (these
   are narrower than any of the six original types and would otherwise be miscategorized as
   **Idea** by rule 2):
   - The request asks only to build, extend, or improve a design system (tokens, components,
     variables, naming, multi-brand/theme/platform architecture) with no product idea, no PRD, and
     no shipped product driving it (`is_design_system_only_request`) **then** classify as
     **`design_system_only`**.
   - The request asks only for prompt engineering — system/developer prompts, prompt templates,
     evaluation, optimization, agent prompt definitions — for an AI capability, with no
     accompanying request to define or build a product around it
     (`is_prompt_engineering_only_request`) **then** classify as **`prompt_engineering_request`**.
   - **If both signals are present** (e.g. "build me a design system AND help me write prompts for
     my AI feature," with no product context), prefer whichever the request's own emphasis names
     first, set confidence to `medium`, and record the secondary request as an `open_question` —
     `project-intake` never classifies into two types at once.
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

## `requested_scope` Derivation (Phase 0.4 — only when `project_type` resolves to
`existing_product` or `existing_design_system`)

Evaluate the request against these narrower-scope signals, in order; first match wins; **no
match sets `requested_scope: "full_evolution"`** (the pre-Phase-0.4 default — this rule is
strictly additive and never changes classification behavior for a request that doesn't name a
narrower scope):

1. **If** the request asks only for an assessment/review/report on the existing system, with no
   stated intent to act on it yet **then** `requested_scope: "product_audit"`.
2. **Else if** the request asks only to recover or document an undocumented system (patterns,
   tokens, components) with no further product work implied **then**
   `requested_scope: "documentation_recovery"`.
3. **Else if** the request is specifically about moving the product/system to a new
   platform/stack/framework (the words "migrate"/"migration"/"port to"/"move to" or equivalent)
   **then** `requested_scope: "migration"`.
4. **Else if** the request asks only to extract, formalize, or build out the design system from
   the existing product, with no other product-scope work implied **then**
   `requested_scope: "design_system_extraction"`.
5. **Else if** the request is specifically about improving an existing AI feature/workflow
   already in the product (chatbot, AI search, agent, etc.) **then**
   `requested_scope: "ai_workflow_improvement"`.
6. **Else if** the request asks for a scoped set of improvements/enhancements without implying a
   ground-up re-evaluation of the whole product **then** `requested_scope: "product_enhancement"`.
7. **Else** (the request is broad/unscoped, or explicitly asks for full re-evaluation) **then**
   `requested_scope: "full_evolution"`.

`requested_scope` is recorded with the same `confidence`/`rationale` discipline as `project_type`
— a `low`-confidence scope determination is still recorded (never omitted), with the ambiguity
named in `open_questions` so `orchestrator`'s Existing Project Decision Point can still act on it
rather than guessing silently.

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
