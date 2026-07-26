# Figma Hand-Off Package

The Figma Hand-Off package is the terminal deliverable of the full pipeline: a build-ready package
that an external Figma build step (human or tool) consumes to actually construct the interface.
Unlike every other artifact in the system, it is not a `<name>.md` + `<name>.json` pair — it's nine
numbered stage folders at the repo root under `templates/figma-hand-off/00-ai-design-instructions/`
through `08-figma-build-instructions/`. `ui-designer` is the only skill that populates it, and it
does so as the final step of its workflow, once `ui-specification` reaches `status: approved`.
Populating the package is additive — it never deletes or restructures the folder structure itself.

## Where it fits

`ui-specification` is the source of truth; the Figma Hand-Off package is a structured
re-projection of that same content into nine build-oriented stages. Every design token,
component-mapping, screen spec, or UX rule that ends up in the package has to already exist in
`ui-specification` — nothing new is decided while populating hand-off, which is what makes the
standalone `figma-handoff` workflow (below) safe to run repeatedly without re-opening design
decisions.

## The nine stages

`ui-designer` writes one stage per step, each derived strictly from the `ui-specification` content
it just composed:

| Stage | Content |
|---|---|
| `00-ai-design-instructions` | Build-agent-facing instructions: mode, reuse rules, pointer to the source of truth (existing system name, or Foundation Strategy id) |
| `01-business-context` | Condensed business goals/stakeholders relevant to visual/UI decisions, drawn from `business-analysis` as passed through `task-assignment` |
| `02-ux-context` | Condensed IA/flows/navigation summary from `ux-decision-record` |
| `03-design-system-scan` | The existing system's inventory (audit mode) or the Foundation Strategy's defined inventory (foundation-creation mode), verbatim from `design-intelligence-report` |
| `04-ux-pattern-rules` | UX rules from `ux-decision-record`, translated into pattern-level constraints for the build step |
| `05-screen-specifications` | Full screen specs: layout structure, content hierarchy, component instances, default visible states |
| `06-component-rules` | The component mapping, plus each component's full state set (default, hover, focus, active, disabled, error, loading, empty) |
| `07-design-token-rules` | The design token set (color, spacing, typography, radius, elevation, breakpoints) |
| `08-figma-build-instructions` | Sequencing/order-of-construction instructions for the external Figma build step: screen order, component build order, dependencies |

```mermaid
flowchart TD
    UISPEC["ui-specification\n(status: approved)"] --> S00[00 ai-design-instructions]
    UISPEC --> S01[01 business-context]
    UISPEC --> S02[02 ux-context]
    UISPEC --> S03[03 design-system-scan]
    UISPEC --> S04[04 ux-pattern-rules]
    UISPEC --> S05[05 screen-specifications]
    UISPEC --> S06[06 component-rules]
    UISPEC --> S07[07 design-token-rules]
    S00 --> S01 --> S02 --> S03 --> S04 --> S05 --> S06 --> S07 --> S08[08 figma-build-instructions]
    S08 --> BUILD[External Figma build tooling / human]
```

The stage order above is also the population order in `ui-designer`'s `WORKFLOW.md` step 11 — each
stage builds on content already established by the ones before it (business and UX context first,
then the system scan and pattern rules that constrain screen specs, then the screen specs
themselves, then component and token detail, with build sequencing last since it depends on
everything above it being final).

## How `ui-designer` populates it from `ui-specification`

Populating the package is the second half of `ui-designer`'s workflow, after `ui-specification`
itself is composed (steps 1–10): determine `reuse_mode` from `design-intelligence-report.mode`
(`audit` → `reuse_mode: strict`, existing vocabulary only; `foundation-creation` → `reuse_mode:
foundation`, the approved Foundation Strategy's vocabulary only), build the component mapping and
screen specs against that vocabulary, assemble tokens sourced only from
`design-intelligence-report`, and author UI rules per component. Only once that internal review
passes (`QUALITY_CHECKLIST.md`: every reference resolves, every inventory item is covered, no
placeholder content remains) does step 11 write the nine stages. `ui-specification` is submitted
`status: in_review` alongside the freshly populated package for the human-in-the-loop approval
gate; on approval, `ui-specification.status` moves to `approved`, which is what makes this
population "final" until a future rework/version cut re-populates it.

## The standalone `figma-handoff` workflow

Most of the time, hand-off population happens inline as the last step of a full pipeline. The
`figma-handoff` workflow exists for the narrower case: re-populating (or populating for the first
time) the package from an **already-approved** `ui-specification`, without re-running any design
work — used when the specification hasn't changed but the package needs to be generated,
regenerated, or retargeted at a different build-tool configuration.

- **Selection precondition:** the raw request explicitly asks for the hand-off package to be
  produced/refreshed **and** an approved `ui-specification` already exists for the `project_id`.
  If no approved specification exists, `orchestrator` rejects this workflow selection and routes
  to `ui-only` (or a full workflow) instead — see
  [`workflow-registry.md`](./workflow-registry.md#selection-flow).
- **Skills involved:** `ui-designer` only, re-reading the approved `ui-specification` and
  re-populating all nine stages with no new decisions made. `project-lifecycle-manager` is
  consulted only to confirm the referenced specification is still the current approved version.
- **Human approval:** none by default — packaging an already-approved specification is not a new
  design decision. If `orchestrator` detects that the referenced `ui-specification` is not the
  current approved version, it halts and requires human confirmation before proceeding on a
  stale/superseded spec.
- **Generated artifacts:** the populated package only. No new `.md`/`.json` artifact family is
  created, and `ui-specification` itself is read, never rewritten, by this workflow.
