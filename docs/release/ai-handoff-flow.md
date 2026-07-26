# AI Hand-Off Flow

How output moves from this framework into an external AI design tool (a Figma-facing AI agent,
or any tool that consumes a structured design hand-off). This document traces the real artifact
chain already defined across Phases 2–3; it introduces no new artifacts or mechanisms.

## The Chain

```
Business Output
   ↓
Product Output
   ↓
UX Output
   ↓
UI Specification
   ↓
Figma Hand-Off Package
   ↓
External AI Design Tools
```

## Stage by Stage

### Business Output → Product Output

`business-analyst` produces `business-analysis` (problem, goals, stakeholders, risks,
opportunities). `product-manager` consumes it — along with `project-context` and, where
applicable, `design-intelligence-report`/`technology-recommendation` — to produce `prd` (MVP 1–4
staged scope, prioritized features, user stories, acceptance criteria). **Human approval gate**
after `prd`.

### Product Output → UX Output

`ux-researcher` consumes `prd` and `business-analysis` to produce `ux-research-package` (user
needs, personas, pain points, confidence-tagged insights). `ux-architect` consumes `prd`,
`ux-research-package`, and `design-intelligence-report` to produce `ux-decision-record`
(information architecture, user flows, navigation, screen inventory, UX rules). **Human approval
gate** after `ux-decision-record`.

### UX Output → UI Specification

`ui-designer` consumes `ux-decision-record`, `design-intelligence-report`, and
`technology-recommendation` to produce `ui-specification` — visual direction, component mapping,
screen specs, design tokens, UI rules. Every token and component mapping carries a `source` field
tracing back to `design-intelligence-report`, so nothing in the UI specification is invented
without grounding (`PROJECT_CONSTITUTION.md` principle 7). **Human approval gate** after
`ui-specification` — this is the last internal gate before external hand-off.

### UI Specification → Figma Hand-Off Package

Once `ui-specification` reaches `status: approved`, `ui-designer` populates the nine-stage
package under `templates/figma-hand-off/`:

| Stage | Content Source |
|---|---|
| `00-ai-design-instructions` | Build-agent instructions derived from `ui-specification` + `design-intelligence-report` |
| `01-business-context` | Summarized from `business-analysis` |
| `02-ux-context` | Summarized from `ux-decision-record` |
| `03-design-system-scan` | `design-intelligence-report` (audit/recovery inventory, or the approved foundation) |
| `04-ux-pattern-rules` | `ux-decision-record.ux_rules` |
| `05-screen-specifications` | `ui-specification.screen_specs`, one file per screen |
| `06-component-rules` | `ui-specification.component_mapping` + `ui_rules` |
| `07-design-token-rules` | `ui-specification.design_tokens`, one file per token category |
| `08-figma-build-instructions` | Assembly/build-order instructions synthesizing all prior stages |

This mapping is not new — it is the same mapping documented in
`skills/ui-designer/ARTIFACT_RULES.md` and worked through with real content in
`skills/ui-designer/examples/example-figma-handoff-stages-05-07.md`. This document exists to show
the mapping as one continuous chain rather than requiring a reader to assemble it from multiple
skill files.

### Figma Hand-Off Package → External AI Design Tools

The populated package is plain Markdown, organized by numbered stage, with every design decision
traceable to its source artifact. An external AI design tool (a Figma MCP-connected agent, a
Figma-plugin-driven AI, or any tool that accepts structured design instructions) consumes it by:

1. Reading `00-ai-design-instructions` first, as the entry point — analogous to how
   `skills/orchestrator/SKILL.md` is this framework's own entry point.
2. Reading `07-design-token-rules` to establish the token/variable foundation before building any
   screen.
3. Reading `05-screen-specifications` and `06-component-rules` together to build each screen
   using the established tokens and components.
4. Using `01-business-context` and `02-ux-context` as grounding narrative if the build tool
   supports design rationale/annotations, not as build instructions themselves.

No file format conversion is required — the package is already Markdown, which any text-capable
AI tool can read directly. If the target tool specifically requires JSON (e.g. a structured
Figma Variables import), the `.json` projection of `ui-specification` (`design_tokens`,
`component_mapping`, `screen_specs`) is the authoritative machine-readable source; the Markdown
stage files are a human-and-AI-readable presentation of that same JSON, never a divergent copy
(`PROJECT_CONSTITUTION.md` principle 3).

## Standalone Re-Packaging

If `ui-specification` is already approved and only the hand-off package needs to be produced or
refreshed (e.g. targeting a different build tool, or after a lapse in time), the
[`figma-handoff` workflow](../../workflows/figma-handoff/WORKFLOW.md) performs this single step
without re-running any design work — see `docs/workflows/figma-handoff.md` for the walkthrough.

## Verification

This document was checked against the real files it describes: `skills/ui-designer/ARTIFACT_RULES.md`,
`skills/ui-designer/OUTPUT_SCHEMA.json`, `skills/ui-designer/examples/example-figma-handoff-stages-05-07.md`,
`architecture/artifact-flow.md`, and `workflows/figma-handoff/WORKFLOW.md`. No new artifact, stage,
or mechanism was introduced — this is a consolidated view of chains that already exist across
those files.
