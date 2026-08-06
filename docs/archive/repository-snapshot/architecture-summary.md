# Architecture Summary

Analysis of `architecture/` (four documents: `system-overview.md`, `skill-dependency-map.md`,
`workflow-map.md`, `artifact-flow.md`), cross-checked against the actual current state of
`skills/`, `workflows/`, and `artifacts/registry/`.

## Current Architecture (per `system-overview.md`)

The stated pipeline shape is `Product → UX → UI → Handoff`. Concretely: `orchestrator` receives a
raw request, classifies it via `project-intake`, sequences `business-analyst` → `product-manager`
(Product), `ux-researcher` → `ux-architect` (UX), `ui-designer` (UI), then Figma Hand-Off
packaging (Handoff) — with `design-intelligence-analyzer` and `technology-advisor` feeding in as
needed, and `project-lifecycle-manager` tracking state throughout. This document explicitly frames
itself as describing "four governance layers": `workflows/` (named sequencing), `artifacts/registry/`
(artifact catalog), `architecture/` itself (this explanatory layer), and `extensions/` (the
sanctioned surface for future additions).

**This description covers only the original 10-skill roster.** `audit-agent` and `approval-agent`
do not appear anywhere in any of the four `architecture/` documents — verified by direct search,
zero matches. The architecture layer has not been updated since these two skills were added to
`skills/`.

## Skill Dependency Model (per `skill-dependency-map.md`)

States a linear "Core Chain": `orchestrator` invokes `project-intake` → `business-analyst` →
[`design-intelligence-analyzer` parallel with `technology-advisor`] → `product-manager` (human
approval) → `ux-researcher` → `ux-architect` (human approval) → `ui-designer` (human approval).
`project-lifecycle-manager` sits outside this chain, invoked by `orchestrator` on every state
transition. A "Dependency Table" lists each of the ten original skills' upstream reads and
downstream writes. An "Invocation Rule" restates the system-wide mediation principle: "No skill
invokes another skill directly... every arrow above is mediated by `orchestrator`'s
`task-assignment` artifact." An "Ownership Non-Overlap" section points to each skill's
`RESPONSIBILITIES.md` for the clearest boundary cases.

**Gap:** this document's Dependency Table has no row for `audit-agent` or `approval-agent`, and
the "Core Chain" diagram has no branch point where either would be invoked — even though both
skills' own `COLLABORATION_RULES.md` files declare `orchestrator` as their sole mediator, matching
this document's Invocation Rule in spirit, just not in the diagram itself.

## Artifact Flow (per `artifact-flow.md`)

A single flow diagram: `raw request → project-context → business-analysis → [design-intelligence-report
+ technology-recommendation, parallel] → prd → ux-research-package → ux-decision-record →
ui-specification → figma-hand-off-package`. States three governing rules: "Handoff Discipline" (a
skill reads an artifact only once `task-assignment` routes it; a skill that finds an artifact
insufficient raises a conflict rather than filling the gap), one designed "Feedback Loop"
(`ux-researcher` may surface a finding that should change `prd` scope, routed through
`orchestrator`), and "Grounding Chains" (design tokens/technology recommendations must always
trace to a named source, never invented).

**Gap:** this diagram terminates at `figma-hand-off-package` with no node for `audit-report`,
`approval-package`, or `approval-decision` — despite all three now being registered, real artifact
families in `artifacts/registry/artifact-registry.json`. The registry (data layer) and this
diagram (explanatory layer) currently disagree about how many artifact families the system has.

## Orchestrator's Role (per `workflow-map.md` and `skill-dependency-map.md`)

`orchestrator` is described as the sole selector and sequencer of workflows: `project-intake`
classifies the request into one of six canonical types, `orchestrator` maps that type to a default
`workflow-map.md` entry, and may switch to a partial-scope workflow (`ux-only`, `ui-only`,
`figma-handoff`) on explicit request if that workflow's precondition holds. `orchestrator` places
human approval gates at the phase boundaries every `workflows/*/workflow.json` already encodes
(after `prd`, after `ux-decision-record`, after `ui-specification`) and resolves conflicts raised
by any skill. Per `skill-dependency-map.md`'s Invocation Rule, `orchestrator` is the only skill
authorized to invoke another skill; every other skill only ever returns its artifact to
`orchestrator`.

**Gap, restated from `skill-audit-report.md`:** `orchestrator`'s own contract files
(`skill-manifest.json`, `WORKFLOW.md`, `DECISION_RULES.md`) contain zero references to
`audit-agent` or `approval-agent` — the architecture layer's silence on these two skills is
consistent with, not contradicted by, `orchestrator`'s own files.

## Overall Assessment

The architecture layer is internally consistent *for the ten-skill system it was written to
describe*, and has not been edited since. It is now stale relative to the actual 12-skill roster:
two skills, three registered artifact families, and the entire audit/approval mechanism those two
skills implement exist in `skills/` and `artifacts/registry/` but not in `architecture/`. See
`missing-gaps-report.md` for the full comparison against the target pipeline.
