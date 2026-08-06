# AI Product Team Skills System — v1.2.0

**Governance Hardening & Delivery Layer.** An additive release on top of the unchanged v1.1.0
architecture: the governance model that was previously partly contract-only (`audit-agent` and
`approval-agent` existed but weren't wired into `orchestrator`'s execution logic) is now fully
live end to end, and the pipeline gains two new capabilities — an AI design execution bridge and
a final, human-facing delivery compiler — without changing what any existing skill decides or
owns.

## Overview

This release closes out Phases 4.1 and 4.2: Architecture Freeze v1.0, full governance wiring,
and two new additive skills (`design-prompt-generator` and `project-delivery-generator`), each
admitted through the same disciplined, multi-stage process — impact analysis, governance
decision, implementation, workflow integration, documentation synchronization, and an
independent post-implementation audit — with every stage's report preserved in `docs/`.

## Architecture Summary

- **14 skills** (up from 10 at v1.1.0): the original 10 domain/coordination roles, plus
  `audit-agent`, `approval-agent`, `design-prompt-generator`, and `project-delivery-generator`.
- **22 artifacts** (up from 20 at v1.1.0): every original artifact family unchanged, plus
  `design-generation-prompt` and `project-delivery-package`.
- **8 workflows**, unchanged in count and gate structure: `new-product`, `existing-prd`,
  `existing-product`, `redesign`, `feature-request`, `ux-only`, `ui-only`, `figma-handoff`.
- **5 audited, human-approval-gated artifacts**: Business Analysis, PRD, UX Research, UX
  Decision Record, UI Specification — unchanged from v1.0.0, now provably run through the full
  Audit → Approval → Human Approval → Project Lifecycle Manager Record sequence rather than that
  sequence existing only as unwired skill contracts.
- **`PROJECT_CONSTITUTION.md`** — unchanged content (all 8 principles, all 10 sections); gained
  only Version/Ratified/Effective Date metadata and a Change History section in an earlier phase
  of this same governance-hardening effort.

## 14 Skills

| # | Skill | Status this release |
|---|---|---|
| 1–10 | `orchestrator`, `project-intake`, `project-lifecycle-manager`, `design-intelligence-analyzer`, `technology-advisor`, `business-analyst`, `product-manager`, `ux-researcher`, `ux-architect`, `ui-designer` | Unchanged since v1.0.0/v1.1.0 — zero diff to any contract file. |
| 11 | `audit-agent` | Existed since v1.1.0-era work as a contract-only skill; **now fully wired** into `orchestrator/WORKFLOW.md` and every workflow's `lifecycle_stages`. |
| 12 | `approval-agent` | Same — fully wired this release. |
| 13 | `design-prompt-generator` | **New this release.** Transforms an approved `ui-specification` into a mode-selected (`reuse-existing`/`new-foundation`/`extend-existing`), execution-ready AI design instruction. Non-gated; no new approval authority. |
| 14 | `project-delivery-generator` | **New this release.** Compiles the final `project-delivery-package` from whichever already-approved artifacts a project produced. The first artifact in the system audited (`audit_required: true`) without a human approval gate (`approval_required: false`). |

## 22 Artifacts

20 unchanged artifact families (governance metadata now complete and consistent across all of
them — a normalization also completed this release), plus:

- **`design-generation-prompt`** — owned by `design-prompt-generator`; non-gated, non-audited
  transformation of an approved `ui-specification`.
- **`project-delivery-package`** — owned by `project-delivery-generator`; non-gated but audited,
  compiling Executive Summary, Approved Requirements, UX Documentation, UI Specification, Design
  Prompt, Figma Handoff, Decisions History, Approval History, and a required Version Manifest.

## Workflow Summary

All 8 workflows retain their exact pre-release gate counts — **no gate was added, removed, or
split**:

| Workflow | Gates | New steps this release |
|---|---|---|
| `new-product` | 5 | `design-prompt-generator` + `project-delivery-generator`, both appended, both non-gated |
| `existing-prd` | 5 | None — not wired into the Delivery Layer this release (see Known Limitations) |
| `existing-product` | 5 | Same as `new-product` |
| `redesign` | 5 | Same as `new-product` |
| `feature-request` | 4 | Same, with `project-delivery-generator` placed after the existing version-bump step |
| `ux-only` | 4 | None — never reaches `ui-specification`, so neither new skill applies |
| `ui-only` | 1 | `design-prompt-generator` + `project-delivery-generator` (necessarily partial package) |
| `figma-handoff` | 0 | `design-prompt-generator` (added in Phase 4.1) + `project-delivery-generator` (added in Phase 4.2) |

## Governance Summary

- **Audit Before Approval (Principle 4) is now demonstrably live**, not just contractually
  specified: every one of the five gated artifacts routes through an independent `audit-agent`
  pass before `approval-agent` ever assembles a package for the human.
- **No new approval authority anywhere.** Both new skills are explicitly barred from approving
  anything, overriding a human decision, or replacing any existing skill's ownership boundary —
  verified by an independent post-implementation audit for each.
- **`project-delivery-package` introduces a new governance pattern**: `audit_required: true` with
  `approval_required: false` — the first artifact in the registry to combine independent audit
  with no human gate, reasoned explicitly in `docs/decisions/project-delivery-layer-governance-decision.md`.
- **Constitution unchanged.** Zero diff to `PROJECT_CONSTITUTION.md` across the entirety of this
  release's work; Section 8's five gates and Section 9's Change Management process are exactly
  as they were.

## Major Features

- Architecture Freeze v1.0 formally declared and independently audited.
- Full governance wiring: `audit-agent`/`approval-agent` live in `orchestrator`'s execution logic
  and every workflow's gate sequence.
- `design-prompt-generator`: bridges approved UI specifications to AI design-generation tools
  (Figma AI, Claude, Figma Make, MCP-based workflows), with mode-selected instructions and full
  source traceability.
- `project-delivery-generator`: produces one final, stakeholder-ready deliverable per project (or
  MVP stage), with a structured Version Manifest and mandatory completeness metadata for
  partial-scope workflows.
- Constitution governance cleanup: superseded amendment proposals archived (not deleted) to
  `docs/constitution-archive/`, leaving `PROJECT_CONSTITUTION.md` as the single, unambiguous
  authority.
- A complete, preserved audit trail: every phase of this release's work (impact analysis →
  governance decision → implementation → integration → synchronization → independent audit) has
  its own report pair under `docs/`.

## Known Limitations

- **`existing-prd` and `ux-only` do not produce a `project-delivery-package`.** This is a
  disclosed scoping decision, not an oversight — `ux-only` never reaches `ui-specification`;
  `existing-prd` was outside the explicitly-approved workflow set for this phase and can be added
  in a future, explicitly-scoped release.
- **`skills/index.json`'s `default_team` still carries one stale note** about
  `design-prompt-generator`'s wiring status from its own earlier admission phase — corrected
  additively, not edited in place, per this repository's "never lose information" discipline.
- **No runtime/execution code exists.** This remains a Markdown/JSON contract framework — all
  claims of correctness in this release are contract completeness, schema validity, and
  governance fidelity, not a live execution trace.
- **`knowledge/` and `playbooks/` remain structural placeholders**, unchanged since v1.0.0 — still
  planned for a future release, not this one.

## Future Roadmap (v1.3)

- Populate `knowledge/` and `playbooks/` with real reference content, replacing the structural
  placeholders carried since v1.0.0.
- Extend the Delivery Layer to `existing-prd` and, where meaningful, a partial-package mode for
  `ux-only`.
- Validate the full v1.2.0 framework end to end against each supported model (Claude, ChatGPT,
  Gemini, Qwen, Cursor, representative local models).
- Grow the `extensions/` community-contribution surface under `CONTRIBUTING.md` and
  `PROJECT_CONSTITUTION.md` principle 8.

## Upgrading from v1.1.0

Nothing to migrate. Every change in this release is additive: no skill's `SKILL.md`,
`RESPONSIBILITIES.md`, `INPUT_CONTRACT.md`, `OUTPUT_CONTRACT.md`, or any other of its 18 canonical
contract files changed for any of the original 10 skills; no artifact's `owner_skill` or approval
authority changed; no workflow's gate count changed. If you already have the framework loaded,
reload only if you want `audit-agent`/`approval-agent` actually invoked (previously contract-only)
or the two new skills available.

## Versioning

This is a **Minor** release per [`docs/VERSIONING.md`](docs/VERSIONING.md)'s repo-level semver
policy: additive framework capability and governance wiring completion, no breaking change to any
existing skill's contract, no `PROJECT_CONSTITUTION.md` principle amended.
