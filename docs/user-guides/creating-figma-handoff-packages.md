# Creating Figma Hand-Off Packages

## What the Figma Hand-Off package is

The Figma Hand-Off package is the system's final deliverable — the build-ready output an external
Figma build step (or a human designer) consumes. It's not a `.md`+`.json` artifact pair like
everything else in the system; it's nine numbered stage folders under the repo-root shared path
`templates/figma-hand-off/00-ai-design-instructions/` through `08-figma-build-instructions/`
(`skills/ui-designer/ARTIFACT_RULES.md`). `ui-designer` is the only skill that populates it, and it
does so as the final step of its own workflow — never as a standalone action by any other skill.

## The nine stages

Each stage is derived strictly from the `ui-specification` `ui-designer` just composed — nothing
in the package is invented independently of that artifact (`skills/ui-designer/WORKFLOW.md`, step
11):

| Stage | Content |
|---|---|
| `00-ai-design-instructions` | Build-agent-facing instructions: mode, reuse rules, and a pointer to the exact source of truth (existing system name, or Foundation Strategy id) |
| `01-business-context` | Condensed business goals/stakeholders relevant to visual/UI decisions, drawn from `business-analysis` |
| `02-ux-context` | Condensed IA/flows/navigation summary from `ux-decision-record` |
| `03-design-system-scan` | The existing system's inventory (Audit mode) or the Foundation Strategy's defined inventory (Foundation Creation mode), verbatim from `design-intelligence-report` |
| `04-ux-pattern-rules` | The UX rules from `ux-decision-record`, translated into pattern-level constraints for the build step |
| `05-screen-specifications` | The full per-screen specs: layout structure, content hierarchy, component instances, default-visible states |
| `06-component-rules` | The component mapping, plus each component's state set (default, hover, focus, active, disabled, error, loading, empty) |
| `07-design-token-rules` | The design token set (color, spacing, typography, radius, elevation, breakpoints) |
| `08-figma-build-instructions` | Sequencing/order-of-construction instructions: screen order, component build order, dependencies |

## How ui-designer populates it from an approved ui-specification

Population is gated on approval, not draft status: the package is populated once
`ui-specification` reaches `status: approved` — that transition is literally what triggers it
(`skills/ui-designer/ARTIFACT_RULES.md`). The path to get there runs through `ui-designer`'s full
workflow:

1. Determine `reuse_mode` from `design-intelligence-report.mode` — `strict` (Audit: existing
   components/tokens are the only vocabulary) or `foundation` (Foundation Creation: the approved
   Foundation Strategy is the only vocabulary). No other mode value is accepted without escalating
   to `orchestrator`.
2. Draft visual direction, grounded in that mode's source material.
3. Build the component mapping against the ux-decision-record's screen inventory, flagging any
   screen-inventory item with no covering component as a gap rather than inventing one.
4. Write per-screen specifications, assemble design tokens (every token sourced from
   `design-intelligence-report`, never invented), and author UI rules (states, responsive
   behavior, accessibility).
5. Compose `ui-specification` (`status: draft`), submit for the human approval gate
   (`status: in_review`).
6. On approval (`status: approved`), populate all nine hand-off stages, one write per stage,
   strictly from the content just composed.

Every `design_tokens` entry and every `component_mapping` entry in `ui-specification` carries a
non-empty `source` field — pointing back into `design-intelligence-report`, or, for component
mappings, the enum `existing-system` / `foundation-strategy`. A token or mapping with no traceable
source fails `ui-designer`'s own `QUALITY_CHECKLIST.md` — this is the same grounding discipline
(Constitution Principle 7) that governs `design-intelligence-analyzer`, applied here to what
actually ends up in the hand-off package.

Populating the package is additive: it never deletes or restructures the folder structure itself,
even on re-population after a revision.

## Re-packaging without redoing design work: the figma-handoff workflow

Sometimes the `ui-specification` hasn't changed, but you need the hand-off package produced,
regenerated, or re-targeted at a different build-tool configuration. For that, use the standalone
`figma-handoff` workflow rather than running the full pipeline again.

`figma-handoff` is not tied to a single project type — it's selected when your request explicitly
asks for the package to be produced/refreshed **and** an approved `ui-specification` already
exists for the `project_id`. It's a single-step workflow: `ui-designer` re-reads the approved
`ui-specification` — making no new design decisions — and (re)populates all nine stages per the
same mapping above. `project-lifecycle-manager` is consulted only to confirm the referenced
`ui-specification` is actually the current approved version before packaging proceeds
(`workflows/figma-handoff/WORKFLOW.md`).

No new `.md`/`.json` artifact family is created by this workflow — the `ui-specification` is read,
not rewritten. There's no human approval gate by default, since repackaging a stable, already-
approved specification isn't a new design decision. The one exception: if the referenced
`ui-specification` turns out **not** to be the current approved version (e.g. it's been superseded
by a change-request-driven revision since you last checked), `orchestrator` halts and requires
human confirmation before packaging a stale/superseded spec.

If no approved `ui-specification` exists yet for the `project_id`, `orchestrator` rejects
`figma-handoff` as a selection and falls back to `ui-only` (or a full workflow) instead
(`architecture/workflow-map.md`) — there's nothing to repackage if nothing's been approved.

## Versioning and supersession

`ui-specification` versions via semver, tracked by `ARTIFACT_RULES.md`: additive
screens/tokens/rules are a minor bump, a token/component removal or renamed screen spec is a major
bump, visual-copy or clarification fixes are a patch bump. On rework, the prior approved version is
marked `status: superseded` only once the new version itself reaches `approved` — and the Figma
Hand-Off package is re-populated from that newly approved version at that point, not before.

## What to watch for

- If you ask for a hand-off package on a project with no approved `ui-specification` yet, expect
  `orchestrator` to redirect you to `ui-only` or a full workflow rather than produce an empty or
  speculative package.
- After any change-request-driven revision to `ui-specification` (see
  [Handling Change Requests](./handling-change-requests.md)), only the affected hand-off stages
  are re-populated as part of that change's own workflow — but if you separately invoke
  `figma-handoff` afterward, it re-populates from whatever the *current* approved version is, which
  is the safest way to make sure the package reflects the latest state.
- The nine-stage structure itself is fixed shared infrastructure, not something `ui-designer`
  restructures per project — if a stage looks empty or thin, that's a gap in `ui-specification`'s
  content for that stage, not a sign the package format is optional.
