# User Journey Audit

**Audit date:** 2026-07-26
**Scenario simulated:** a new user downloads the repository with nothing but "a new SaaS idea" —
no existing product, PRD, or design system — and no prior familiarity with the framework.

This audit traces the actual path through the repository's real files (not a hypothetical one)
and confirms each of the six required checkpoints is reachable and answered.

## 1. Where to Start

**Path:** [`README.md`](../../README.md) → Installation section → per-tool guide under
[`docs/installation/`](../installation/README.md) → Quick Start section →
[`docs/quick-start/01-first-project.md`](../quick-start/01-first-project.md).

**Result: PASS.** The README's Installation section states plainly that there is no build step —
clone the repo, point the AI tool at it, and read `skills/orchestrator/SKILL.md` first. The Quick
Start section immediately follows with a direct link to the first-project walkthrough. A user
with "a new SaaS idea" and zero context can reach a concrete first action within two clicks of
opening the README.

## 2. Which Workflow Runs

**Path:** `docs/quick-start/01-first-project.md` Step 1 → names `project-intake` classifying the
request as project type `idea` → names `orchestrator` mapping `idea` to the `new-product`
workflow, citing `architecture/workflow-map.md`'s selection table.

**Result: PASS.** The mapping is not left implicit — the guide states the exact rule
(`project_type: idea` → `workflows/new-product/`) and links to the authoritative source
(`architecture/workflow-map.md`), so a user who wants to verify or go deeper isn't stuck taking
the quick-start guide's word for it.

## 3. Which Skills Execute

**Path:** `docs/quick-start/01-first-project.md`, steps 1–7, naming each skill in invocation
order: `project-intake` → `business-analyst` → `design-intelligence-analyzer` (parallel with
`technology-advisor`) → `product-manager` → `ux-researcher` → `ux-architect` → `ui-designer`.
Cross-checked against [`workflows/new-product/WORKFLOW.md`](../../workflows/new-product/WORKFLOW.md)
and [`docs/skills/README.md`](../skills/README.md) — the sequence matches exactly.

**Result: PASS.** No skill is invoked in the quick-start guide that isn't in the real
`workflow.json` execution order, and no real step is skipped in the narrative.

## 4. Where Outputs Are Generated

**Path:** each quick-start step names the exact artifact produced (`project-context`,
`business-analysis`, `design-intelligence-report`, `technology-recommendation`, `prd`,
`ux-research-package`, `ux-decision-record`, `ui-specification`, the Figma Hand-Off package).

**Result: PASS, with a gap now closed.** Prior to this audit, the framework documented *what*
artifacts are produced (`artifacts/registry/`) but not a concrete answer to "produced *where*" —
by design, the framework doesn't mandate a filesystem layout since it's host-agnostic (see
`architecture/artifact-flow.md`: "artifacts are produced into the active project's own workspace
at runtime... the host application decides storage"). A new user asking "okay, but where do I
actually find these files" had no documented answer. This audit adds
[`docs/releases/project-workspace-model.md`](project-workspace-model.md), documenting a
recommended (not mandatory) `projects/<product-name>/` layout mapping every subfolder to a real
artifact family, so a user has a concrete answer without the framework losing its
host-agnostic design.

## 5. How to Continue the Project

**Path:** [`docs/quick-start/04-feature-request.md`](../quick-start/04-feature-request.md) and
[`docs/quick-start/05-redesign.md`](../quick-start/05-redesign.md) both explicitly continue the
ShiftSync/DeskDrop projects from earlier guides, showing the `feature-request` and `redesign`
workflows. [`docs/user-guides/handling-change-requests.md`](../user-guides/handling-change-requests.md)
and [`docs/user-guides/using-mvps.md`](../user-guides/using-mvps.md) cover the underlying
mechanism (`project-lifecycle-manager`'s `change-request`/`mvp-plan` artifacts).

**Result: PASS.** A user finishing their first project has a documented, discoverable next step
for both "add a feature" and "redesign" continuations, each grounded in the real change-request
lifecycle rather than implying a project restart.

## 6. How to Send Output to Other AI Tools

**Path:** [`docs/user-guides/creating-figma-handoff-packages.md`](../user-guides/creating-figma-handoff-packages.md)
explains the 9-stage Figma Hand-Off package populated by `ui-designer` from an approved
`ui-specification`. [`docs/architecture/figma-handoff.md`](../architecture/figma-handoff.md) gives
the diagrammed version. This audit adds
[`docs/releases/ai-handoff-flow.md`](ai-handoff-flow.md), which makes the full
Business → Product → UX → UI → Figma Hand-Off → External AI Tools chain explicit in one place,
including how the hand-off package content maps to what an external design tool actually
consumes.

**Result: PASS.** The path from "I have an approved UI specification" to "I can hand this to a
Figma-facing AI tool" is documented, not left as an exercise for the user.

## Overall Journey Result

All 6 checkpoints pass. One genuine gap was found (checkpoint 4 — no concrete workspace layout
was documented) and closed by this audit via a new, clearly-optional documentation file rather
than by changing the framework's storage model. No other gaps found; no skill, workflow, or
governance content needed to change to make the journey work.
