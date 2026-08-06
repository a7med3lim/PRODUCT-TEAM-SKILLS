# Collaboration Rules — design-prompt-generator

## Upstream inputs
- **`orchestrator`** → `task-assignment` (the only channel through which this skill is invoked;
  carries `project_context`, `ui_specification`, and any supplied optional context — see
  `INPUT_CONTRACT.md`).
- **`ui-designer`** → `ui-specification` (required; must be `status: "approved"`), consumed via
  the assembled `task-assignment`, never fetched directly.
- **`design-intelligence-analyzer`** → `design-intelligence-report` (optional), when
  `orchestrator` supplies it, used to refine mode determination and directive sourcing.
- **`ux-architect`** → `ux-decision-record` (optional context), when supplied.
- **`technology-advisor`** → `technology-recommendation` (optional context), when supplied.
- **`project-intake`** → `project-context` (required; specifically `design_system_status`), read
  via the assembled `task-assignment`.
- **`business-analyst`** → `business-analysis` (optional), and **`product-manager`** → `prd`
  (optional) — consumed only for `figma-design-prompt`'s `project_overview.business_goal` and
  `acceptance_criteria` fields, when that artifact is requested (see `INPUT_CONTRACT.md`).
- **`ux-researcher`** → `ux-research-package` (optional, for `project_overview.target_users`) and
  `user-psychology-profile` (optional, produced automatically whenever `ux-researcher` runs, for
  `experience_context.user_journey`) — consumed whenever requested/available.
- **`product-manager`** → `brand-guidelines` (optional, for `project_overview.brand_reference`)
  and `localization-rules` (optional, for the `localization` field) — consumed whenever supplied.
- If a project's workflow never ran the producing skill (e.g. `ui-only` never runs
  `ux-researcher`), the corresponding output field is recorded `absent_by_design`/`null` with a
  reason (see `RESPONSIBILITIES.md`), never blocked on.
- Any skill's decision content arrives **only via `orchestrator`**, never directly — this skill
  does not query `ui-designer`, `design-intelligence-analyzer`, or any other skill on its own.

## Downstream consumers
- **`ui-designer`** — consumes `design-generation-prompt` to populate the Figma Hand-Off package's
  `00-ai-design-instructions` stage, per `ui-designer/ARTIFACT_RULES.md`. This does not change
  `ui-designer`'s ownership of the hand-off package — `ui-designer` still authors and populates
  it; `design-generation-prompt` is one upstream input among the several already feeding it.
- **External AI design tools** (Figma AI, Claude, Figma Make, MCP-based workflows, future engines)
  — consume `design-generation-prompt` indirectly, via the Figma Hand-Off package `ui-designer`
  assembles, never directly from this skill.
- **Figma AI / Figma MCP workflows** — consume `figma-design-prompt` (conditional, when
  `target_engines` requests it), routed by `orchestrator`; always as a supplement to the Figma
  Hand-Off package, never a replacement for it.
- **External AI coding tools** (Cursor, v0, Bolt, Lovable, and similar) — consume
  `implementation-context` (conditional, when `target_engines` names a code-generation-capable
  target), routed by `orchestrator`.
- **External AI UI generators** — consume `component-generation-guide` (conditional, when
  `component_generation_requested` is `true`), routed by `orchestrator`.
- **Human** — reviews any produced artifact (directly, or as part of the Figma Hand-Off package
  review) before it reaches an external tool.
- **`orchestrator`** — reads every produced artifact to track project state and route the next
  step.

## Conflict handling
- This skill never overrides another skill's artifact. If it finds `ui_specification` or
  `design_intelligence_report` insufficient to write a needed directive, it records the gap in
  `open_questions` and surfaces it to `orchestrator` — it never fills the gap by inventing content.
- This skill never invokes another skill directly, ever — all recommended routing (e.g. "resolve
  ambiguous design_system_status") is a recommendation returned to `orchestrator`, which issues the
  actual `task-assignment`.
- If `ui-designer` disputes how its `ui-specification` content was represented in a generated
  directive, the dispute is raised to `orchestrator`, which may request regeneration with
  corrected source mapping.

## Human-in-the-loop touchpoints
- This skill does not itself sit at a Constitution Section 6 human approval gate — its artifact is
  reviewed as part of, or ahead of, the Figma Hand-Off package's own review, per whichever workflow
  step it is wired into (see `docs/reports/design-prompt-generator-workflow-impact.md`).
- A human reviewing the Figma Hand-Off package sees this artifact's content in stage
  `00-ai-design-instructions`, as populated by `ui-designer` — this skill does not interact with
  the human directly.
