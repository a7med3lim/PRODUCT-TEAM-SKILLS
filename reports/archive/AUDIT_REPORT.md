# Audit Report — Governed AI Product Team Skills Framework

Scope: read-only audit. Nothing in the repository was modified to produce this report.

## 1. Existing Skills Structure

`skills/` contains 12 skill folders plus one non-skill scaffolding folder:

| Folder | Type | SKILL.md | Responsibilities stated | Inputs/Outputs stated | Handoff rules stated |
|---|---|---|---|---|---|
| `orchestrator` | skill | ✅ | ✅ (`RESPONSIBILITIES.md`) | ✅ | ✅ (`COLLABORATION_RULES.md`) |
| `project-intake` | skill | ✅ | ✅ | ✅ | ✅ |
| `project-lifecycle-manager` | skill | ✅ | ✅ | ✅ | ✅ |
| `business-analyst` | skill | ✅ | ✅ | ✅ | ✅ |
| `design-intelligence-analyzer` | skill | ✅ | ✅ | ✅ | ✅ |
| `technology-advisor` | skill | ✅ | ✅ | ✅ | ✅ |
| `product-manager` | skill | ✅ | ✅ | ✅ | ✅ |
| `ux-researcher` | skill | ✅ | ✅ | ✅ | ✅ |
| `ux-architect` | skill | ✅ | ✅ | ✅ | ✅ |
| `ui-designer` | skill | ✅ | ✅ | ✅ | ✅ |
| `audit-agent` | skill | ✅ | ✅ | ✅ | ✅ (declared, not invoked — see §3, §5) |
| `approval-agent` | skill | ✅ | ✅ | ✅ | ✅ (declared, not invoked — see §3, §5) |
| `_foundation` | standard, not a skill | n/a | n/a | n/a | n/a |

Every skill folder follows the same 20-file contract (`IDENTITY.md`, `MISSION.md`,
`RESPONSIBILITIES.md`, `CAPABILITIES.md`, `INPUT_CONTRACT.md`+`INPUT_SCHEMA.json`,
`OUTPUT_CONTRACT.md`+`OUTPUT_SCHEMA.json`, `DECISION_RULES.md`, `COLLABORATION_RULES.md`,
`MEMORY_RULES.md`, `ARTIFACT_RULES.md`, `REVIEW_CRITERIA.md`, `QUALITY_CHECKLIST.md`,
`THINKING_FRAMEWORK.md`, `WORKFLOW.md`, `VERSION.md`, `SKILL.md`, `README.md`,
`skill-manifest.json`, plus `examples/`, `references/`, `templates/`). Structural consistency
across the roster is high — no skill deviates from this file shape.

**Handoff rules are declared but not universally enforced.** Every skill's `COLLABORATION_RULES.md`
states "no skill invokes another skill directly — every handoff is mediated by `orchestrator`."
For the original ten skills, this is backed by `orchestrator`'s own `WORKFLOW.md`/`workflow.json`
entries. For `audit-agent` and `approval-agent`, the rule is stated in their own files but
**`orchestrator` has no corresponding step that invokes either of them** (verified: no reference
to `audit-agent` or `approval-agent` anywhere in `skills/orchestrator/`). Their handoff rules are
therefore currently aspirational, not operative.

## 2. Existing Governance

- **`PROJECT_CONSTITUTION.md`** — 8 immutable principles: Product-First Architecture,
  Human-in-the-Loop Approval, Every Artifact Has `.md`+`.json`, Clear Ownership, Advisory-Only
  Technology Advisor, Reuse Before New Foundations, No Ungrounded Decisions, Proposal Review for
  Architecture Changes. These are stated as *principles a skill's own files must conform to* —
  there is no discrete enforcement mechanism (script, validator, or dedicated pipeline stage) that
  checks conformance; conformance is currently a matter of how each skill's Markdown is authored.
- **`architecture/`** — four docs (`system-overview.md`, `skill-dependency-map.md`,
  `workflow-map.md`, `artifact-flow.md`) declared as the "source of truth" for how skills relate.
  **These four docs describe only the original ten skills.** None references `audit-agent` or
  `approval-agent`, their artifacts, or their place in the pipeline (verified: zero matches for
  either name anywhere under `architecture/`). The skill-dependency graph, the workflow-selection
  logic, and the artifact-flow diagram are all stated in terms of the ten-skill pipeline only.
- **`workflows/`** — 8 named workflows (`new-product`, `existing-prd`, `existing-product`,
  `redesign`, `feature-request`, `ux-only`, `ui-only`, `figma-handoff`), each a `WORKFLOW.md` +
  `workflow.json` pair. Every workflow's `human_approval_points` lists exactly three gates: after
  `prd`, after `ux-decision-record`, after `ui-specification`. **No workflow includes `audit-agent`
  or `approval-agent` as a step** (verified: zero matches under `workflows/`).

## 3. Existing Orchestrator

- **Where it exists:** `skills/orchestrator/` — a full 20-file skill definition like every other
  skill (it is not special-cased as code or a separate system; it is itself a Markdown/JSON
  contract, per the framework's "model-agnostic, no runtime code" design).
- **What it does** (per its own `WORKFLOW.md`, 9 numbered stages): Receive → Classify (invoke
  `project-intake`) → Plan (select workflow, place gates) → Assign (emit `task-assignment` per
  step, respecting dependencies, allowing parallel steps) → Receive artifact/monitor → Gate
  (present artifact to human, hold downstream work, record outcome via
  `project-lifecycle-manager`) → Resolve conflict → Handle change request → Complete.
  `DECISION_RULES.md` states the canonical pipeline explicitly as: `project-intake →
  business-analyst → [design-intelligence-analyzer] → [technology-advisor] → product-manager →
  ux-researcher → ux-architect → ui-designer`, and states the **mandatory gates** as exactly three:
  after `prd`, after `ux-decision-record`, after `ui-specification`.
- **Missing responsibilities** (relative to the target pipeline in this prompt):
  1. **No Constitution/compliance stage.** `orchestrator`'s `WORKFLOW.md` has no step that checks
     an artifact or a skill invocation against `PROJECT_CONSTITUTION.md` as a discrete gate — the
     Constitution is referenced elsewhere as a governing document, but `orchestrator` itself has
     no numbered stage equivalent to the target's "Constitution Rules" step between itself and
     Discovery.
  2. **No audit step anywhere in `WORKFLOW.md`.** Stage 6 ("Gate") goes straight from "artifact
     received" to "present to human" — there is no sub-step that assigns the artifact to
     `audit-agent` first, no field in `task-assignment` referencing an `audit-report`, and no
     escalation rule for a `fail`/`conditional_pass` verdict.
  3. **No knowledge of `approval-agent`.** Stage 6 has `orchestrator` itself "present the artifact
     and a structural summary to the human" — the actual package-assembly and decision-capture
     mechanics now defined in `skills/approval-agent/` are not referenced; `orchestrator` still
     describes doing this work itself.
  4. **Only 3 of the target's 5 gates are recognized.** `DECISION_RULES.md`'s "Mandatory gates"
     list has no entry after `business-analysis` or after `ux-research-package` — the target
     pipeline places a Human Approval step after every domain skill (Business Analyst, Product
     Manager, UX Researcher, UX Architect, UI Designer); `orchestrator` currently only gates
     Product Manager, UX Architect, and UI Designer's outputs.
  5. **No distinct "Figma Handoff Prompt" stage.** `WORKFLOW.md` stage 9 ("Complete") treats the
     `figma-hand-off` package as already bundled into `ui-designer`'s own output, produced
     *before* the UI gate, not as a separate step triggered *after* approval.

## 4. Artifact System

- **Registry** (`artifacts/registry/artifact-registry.md` + `.json`) is the most up-to-date
  governance document in the repository: it lists 17 artifact families across all 12 skills,
  including `audit-report`, `approval-package`, and `approval-decision` — each explicitly annotated
  as "not yet wired into `architecture/artifact-flow.md` ... or any `workflow.json`."
- **Artifact definitions**: every artifact family has an owning skill's `OUTPUT_SCHEMA.json`, and
  every skill's manifest (`skill-manifest.json`) now states an `artifacts` field naming its owned
  families (added in a prior migration pass) — no artifact family is claimed by more than one
  skill (verified programmatically in the prior migration report).
- **Generated files**: none. This is a specification-only repository — no runtime has executed any
  skill, so no actual project's artifact instances (`.md`/`.json` pairs for a real `project_id`)
  exist anywhere in the repo. `examples/` and each skill's own `examples/` folder contain
  hand-authored illustrative instances, not generated output.
- **Registry vs. architecture drift**: the registry (data-oriented, per-artifact) already reflects
  the 12-skill roster; `architecture/artifact-flow.md` (diagram-oriented, per-pipeline) does not.
  This is the same gap stated in §2 from a different angle — two documents that are both supposed
  to describe "how artifacts move" now disagree on how many skills exist.

## 5. Identified Gaps

### Duplicated responsibilities
**None found.** A prior automated pass checked all 12 skills' `artifacts` and `responsibilities`
fields for overlap: zero artifact families claimed by more than one skill, zero identical
responsibility strings across skills, and every `RESPONSIBILITIES.md` "out of scope" pointer
resolves to a real, distinct owning skill.

### Missing agents (relative to the target pipeline)
- **No dedicated "Constitution Rules" / compliance-check agent or stage.** The target places this
  immediately after Orchestrator, before Discovery. Today, Constitution conformance is an
  authoring convention every skill is expected to follow, not a runtime-checkable stage owned by
  any skill or invoked by `orchestrator`.
- `audit-agent` and `approval-agent` **exist** as skills but are **not yet agents in the running
  sense** — nothing currently invokes them (see §3). They are fully specified but functionally
  dormant relative to the target pipeline, which assumes both run after every domain skill.

### Missing outputs
- **No "Figma Handoff Prompt" artifact family.** The registry's closest artifact is
  `figma-hand-off-package` (nine populated template stages, owned by `ui-designer`, produced
  alongside `ui-specification` before the UI gate). The target names a distinct final output — a
  "prompt" — produced *after* the UI Designer's own approval gate, which does not exist as a named
  artifact anywhere in `artifacts/registry/`.
- **No `audit-report` or `approval-package`/`approval-decision` instances are produced anywhere in
  the actual pipeline sequencing** (`workflow.json` files) even though the artifact families are
  registered — an artifact family existing in the registry is not the same as a workflow step that
  actually produces one.

### Missing review loops
- `business-analysis` (Business Analyst's output) has no audit step anywhere in the current
  pipeline or registry consumer list.
- `ux-research-package` (UX Researcher's output) has no audit step anywhere in the current
  pipeline.
- `prd`, `ux-decision-record`, and `ui-specification` are the only three artifacts with a
  documented human gate, and even those three have **no documented audit step preceding the gate**
  — `audit-agent` is not named as a precondition of any of the three existing mandatory gates in
  `orchestrator/DECISION_RULES.md` or any `workflow.json`.

### Missing approval flow
- Target: 5 Human Approval gates (after Business Analyst, Product Manager, UX Researcher, UX
  Architect, UI Designer).
- Current: 3 Human Approval gates (after Product Manager's `prd`, after UX Architect's
  `ux-decision-record`, after UI Designer's `ui-specification`), stated identically across every
  one of the 8 `workflows/*/WORKFLOW.md` files and in `orchestrator/DECISION_RULES.md`.
- **Gap: 2 gates missing** — after Business Analyst (`business-analysis`) and after UX Researcher
  (`ux-research-package`) — plus, for all 5 (existing 3 and target's 2 new ones), no gate currently
  has an `audit-agent` pass wired in before it, and no gate's mechanics reference `approval-agent`
  (the gate is still described as `orchestrator` presenting the artifact directly to the human).

## Target-vs-Current Pipeline Comparison

```
Target:                                  Current:
User                                     User
 ↓                                        ↓
Orchestrator                             Orchestrator
 ↓                                        ↓
Constitution Rules        [MISSING — no discrete stage; Constitution is an authoring convention]
 ↓                                        ↓
Discovery                                project-intake  (name differs; scope roughly equivalent)
 ↓                                        ↓
Business Analyst                         business-analyst
 ↓                                        ↓
Audit                     [MISSING — audit-agent exists but is not invoked here or anywhere]
 ↓                                        ↓
Human Approval             [MISSING — no gate after business-analysis in any workflow]
 ↓                                        ↓
Product Manager                          product-manager                       [+ design-intelligence-analyzer /
                                                                                    technology-advisor feed in, not in target diagram]
 ↓                                        ↓
Audit                     [MISSING — audit-agent not invoked]
 ↓                                        ↓
Human Approval                           ✅ gate exists (after prd)
 ↓                                        ↓
UX Researcher                            ux-researcher
 ↓                                        ↓
Audit                     [MISSING]
 ↓                                        ↓
Human Approval             [MISSING — no gate after ux-research-package in any workflow]
 ↓                                        ↓
UX Architect                             ux-architect
 ↓                                        ↓
Audit                     [MISSING]
 ↓                                        ↓
Human Approval                           ✅ gate exists (after ux-decision-record)
 ↓                                        ↓
UI Designer                              ui-designer
 ↓                                        ↓
Audit                     [MISSING]
 ↓                                        ↓
Human Approval                           ✅ gate exists (after ui-specification)
 ↓                                        ↓
Figma Handoff Prompt       [PARTIAL — figma-hand-off-package exists, but is bundled into
                            ui-designer's pre-gate output, not a distinct post-approval artifact
                            named "prompt"]
```

## Summary

The repository has strong, consistent **skill-level** structure (12 uniformly-shaped skill
definitions, zero duplicated responsibilities, a clean artifact-ownership registry) but a **stale
governance layer**: `architecture/` and `workflows/` still describe only the original ten-skill
pipeline with three approval gates, while `audit-agent`, `approval-agent`, and their artifacts
exist only as unreferenced, uninvoked skill definitions. The target pipeline in this prompt
requires closing three distinct gaps to become real: (1) a Constitution/compliance stage that does
not exist today in any form, (2) wiring `audit-agent` into every domain skill's handoff as a
precondition of its gate, and (3) two additional Human Approval gates (after Business Analyst and
after UX Researcher) plus rerouting all gate mechanics through `approval-agent` instead of
`orchestrator` doing it directly. No responsibility conflicts or duplications stand in the way of
any of this — the gap is entirely one of missing *wiring* (in `orchestrator`, `architecture/`, and
`workflows/`), not missing or conflicting skill definitions.
