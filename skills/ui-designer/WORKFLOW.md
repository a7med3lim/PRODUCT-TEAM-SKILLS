# Workflow — ui-designer

Numbered process from receiving `task-assignment` to emitting `ui-specification` and the populated
Figma Hand-Off package.

1. **Receive `task-assignment`** from `orchestrator`, containing (or pointing to) `ux-decision-record`,
   `design-intelligence-report`, and `technology-recommendation` (if produced for this project).
   Validate against INPUT_CONTRACT.md / INPUT_SCHEMA.json. If a required input is missing or the
   `ux-decision-record` status is not `approved`, halt and escalate to `orchestrator`.

2. **Determine mode** from `design-intelligence-report.mode`:
   - `audit` (Existing Design System) → set `reuse_mode = strict`. Existing components/tokens are
     the only vocabulary available.
   - `foundation-creation` (no design system existed) → set `reuse_mode = foundation`. The approved
     Foundation Strategy in `design-intelligence-report` is the only vocabulary available.
   - Any other/ambiguous mode value → halt and escalate to `orchestrator`; do not guess.

3. **Cross-check `technology-recommendation`** (if present) against the mode's component vocabulary.
   If the recommended UI library conflicts with an existing system's actual stack (audit mode), flag
   the conflict to `orchestrator` per COLLABORATION_RULES.md instead of silently picking one.

4. **Draft visual direction**: tone and style references, grounded in the mode's source material
   (existing system's established visual language, or the Foundation Strategy's direction) — not
   personal taste.

5. **Build component mapping**: walk every item in `ux-decision-record`'s screen inventory; assign
   the specific component(s) from the available vocabulary (step 2) needed to realize each UX flow
   step and navigation element. Flag any screen-inventory item with no covering component as a gap.

6. **Write screen specifications**: for each screen in the inventory, define layout structure,
   content hierarchy, component instances (referencing the component mapping), and which states are
   visible by default.

7. **Assemble design tokens**: pull the color, spacing, typography, radius, elevation, and breakpoint
   tokens actually needed by the screen specs from `design-intelligence-report`. No token is added
   that isn't sourced from that report.

8. **Author UI rules**: for each interactive component used, define its state set (default, hover,
   focus, active, disabled, error, loading, empty as applicable); define responsive behavior per
   breakpoint; apply accessibility requirements (contrast, focus visibility, target size, order)
   referencing `design-intelligence-report`'s accessibility guidance.

9. **Internal review loop**: self-apply QUALITY_CHECKLIST.md. Verify every component/token
   reference resolves to something in the mode's vocabulary (no invented names), every screen in the
   inventory is covered, and no placeholder content remains. Fix and re-check before proceeding.

10. **Compose `ui-specification`**: assemble visual direction, component mapping, screen specs,
    design tokens, and UI rules into the `.md` + `.json` artifact per OUTPUT_CONTRACT.md /
    OUTPUT_SCHEMA.json, with required header fields (`artifact_type`, `skill`, `version`,
    `project_id`, `created_at`, `status: draft`).

11. **Populate the Figma Hand-Off package** (repo-root `templates/figma-hand-off/`), one write per
    stage. Stages `01`–`08` are each derived strictly from the `ui-specification` content just
    composed; stage `00` is populated from `design-generation-prompt` — produced by
    `design-prompt-generator` from this now-approved `ui-specification`, consumed here via
    `task-assignment`, never authored by `ui-designer` directly:
    - `00-ai-design-instructions` — the mode-selected (`reuse-existing`/`new-foundation`/
      `extend-existing`), execution-ready AI design instruction from
      `design-generation-prompt.design_intent`/`prompt_directives`/`constraints`, placed
      verbatim into this stage.
    - `01-business-context` — condensed business goals/stakeholders relevant to visual/UI decisions,
      drawn from `business-analysis` as passed through `task-assignment`.
    - `02-ux-context` — condensed IA/flows/navigation summary from `ux-decision-record`.
    - `03-design-system-scan` — the existing system's inventory (audit mode) or the Foundation
      Strategy's defined inventory (foundation-creation mode), verbatim from
      `design-intelligence-report`.
    - `04-ux-pattern-rules` — the UX rules from `ux-decision-record` translated into pattern-level
      constraints for the build step.
    - `05-screen-specifications` — the full screen specs from step 6.
    - `06-component-rules` — the component mapping from step 5, plus each component's state set from
      step 8.
    - `07-design-token-rules` — the design token set from step 7.
    - `08-figma-build-instructions` — sequencing/order-of-construction instructions for the external
      Figma build step (screen order, component build order, dependencies).

12. **Submit** `ui-specification` (status `in_review`) and the hand-off package to `orchestrator`
    for the human-in-the-loop approval gate (see COLLABORATION_RULES.md). On approval, status moves
    to `approved`; on rejection, `orchestrator` returns specifics and the workflow restarts at the
    relevant step (not necessarily step 1).
