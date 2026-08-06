# README Product Entry Alignment Audit — Phase 1.7

**Mode:** READ → ANALYZE → REPORT ONLY. No files were modified.
**Subject:** `README.md` as the public entry point after the v1.4.0 release.
**Compared against:** `PROJECT_CONSTITUTION.md`, `runtime/`, `runtime-governance/`, `entry-layer/`,
`runtime/cli/`, `skills/`, `workflows/`, `artifacts/`, `docs/system-map/`,
`docs/KNOWLEDGE_INDEX.md`, `RELEASE_NOTES_v1.4.0.md`.

---

## README Readiness Score: 76 / 100

Content is largely accurate, well-organized, and honest about what's real versus specification-only.
Two defects pull the score down meaningfully: a set of **incorrect governance-principle citations**
(a trust issue in a project whose entire premise is verifiable governance) and an
**Architecture Overview that omits three of v1.4.0's headline additions** (Entry Layer, CLI,
Runtime Engine), leaving the public entry point's primary architecture explanation frozen at an
earlier state of the system.

---

## Strengths

1. **Product positioning is clear and not exaggerated.** Vision and "Why This Project Exists"
   explain the problem (single-persona AI tools blur responsibility, AI-generated design
   invents without grounding, teams already have design systems, AI shouldn't ship decisions
   unsupervised) and the value proposition (a governed multi-role AI product team) in plain
   language, without hype terms. It reads as "Governed AI Product Team Infrastructure," matching
   the project's actual identity — no Spec-Kit-style "spec-driven development" framing was found
   anywhere in the file.
2. **Skill/workflow/artifact/project-type counts are all accurate and internally consistent**:
   17 skills, 11 workflows, 31 artifacts, 8 canonical project types — verified against
   `skills/index.json`, `workflows/`, and `artifacts/registry/artifact-registry.json`. "The 17
   Skills" table lists all 17 correctly, including the three newest (`existing-project-analyzer`,
   `design-system-engineer`, `prompt-engineer`).
3. **Zero broken internal links.** All 100 non-external `](...)` links in `README.md` resolve to
   existing files, independently re-verified during this audit.
3.5. **Supported Project Types table is complete and accurate** — all 8 canonical types listed
   with correct default-workflow routing, including the `requested_scope: migration` reroute
   note, matching `skills/orchestrator/DECISION_RULES.md` and `docs/system-map/WORKFLOW_MAP.md`.
4. **Installation section is honest about current reality.** It correctly describes the only
   way to actually use the system today — manually pointing an AI tool at
   `skills/orchestrator/SKILL.md` — and does not overclaim CLI availability. This matches
   `runtime/README.md`'s own explicit disclaimer ("No runtime code exists yet; nothing here is
   executable") and `runtime/cli/README.md`'s equivalent. The README does not mislead a reader
   into thinking `ai-team init` is a real, runnable command today.
5. **Documentation Index is comprehensive and well-ordered** — "ordered to match a first-time
   user's journey," and it genuinely is: getting-started → concepts → installation → quick-start
   → user-guides → skills/workflows → development → reference → examples. It correctly links to
   every major `docs/` subdirectory that exists, including newer additions
   (`docs/system-map/`, `docs/reference/`, `docs/development/`).
6. **Release History table is accurate for the current row** (v1.4.0, correctly scoped to
   "Phases 0.4–1.4.3" as of the most recent version-consistency fix) and correctly demarcates
   historical rows without rewriting their historical content.

---

## Gaps

### CRITICAL — Governance principle citations are wrong throughout README

`README.md` cites specific `PROJECT_CONSTITUTION.md` principle numbers for specific claims. Direct
comparison against the current 8-principle text finds **every citation checked is incorrect**:

| README claim (line) | README cites | Actual matching principle | Actual content of cited principle |
|---|---|---|---|
| "nothing is invented without grounding" (line 33) | Principle 7 | **Principle 6** — Traceable Decisions | Principle 7 is "Design System Reuse First" — unrelated to grounding |
| "audits and reuses an existing design system" (line 36) | Principle 6 | **Principle 7** — Design System Reuse First | Principle 6 is "Traceable Decisions" — unrelated to design systems |
| "passes through an explicit human approval gate" (line 39) | Principle 2 | **Principle 3** — Human In The Loop | Principle 2 is "Single Responsibility" — unrelated to approval |
| "every artifact ships as `.md` + `.json`" (line 57) | Principle 3 | **Principle 1** — Artifact First (or Section 4) | Principle 3 is "Human In The Loop" — unrelated to artifact format |
| "`technology-advisor` recommends, it never decides" (line 60–62) | Principle 5 | **Principle 8** — Technology Advisory Only | Principle 5 is "No Self Approval" — unrelated to technology advice |

Note that the first two rows are literally **swapped with each other** (6↔7), which suggests this
is not a one-off typo but a systematic drift. Root cause found: `reports/archive/constitution-finalization-report.md`
documents a real historical renumbering event — *"sections renumbered (old 9→7, old 10→8)"* —
during a constitution hardening pass. `README.md`'s citations were written against an earlier
numbering and were never updated when the renumbering happened.

**This is not isolated to README.** `CONTRIBUTING.md` (§"Contribution Boundaries" and elsewhere)
cites "Principle 8" for "Architecture Changes Require Proposal Review" — but the current
`PROJECT_CONSTITUTION.md` has only 8 principles, and its actual Principle 8 is "Technology
Advisory Only." The proposal-review requirement now lives in prose in Section 3 ("Authority
Boundaries"), not as one of the 8 numbered principles at all. Flagged here because it shares the
identical root cause and would need to be fixed alongside README's citations to be consistent.

**Why this is Critical, not Medium:** this project's core value proposition is *governed,
traceable, verifiable* AI behavior. A reader who clicks through a principle citation to verify a
claim — exactly the behavior this system is designed to reward — will find a principle about a
completely different topic. For a "Governed AI Product Team Infrastructure," incorrect governance
citations in the public entry point undermine the specific claim of trustworthiness the project is
making about itself.

### CRITICAL/MEDIUM — Architecture Overview omits Entry Layer, CLI, and Runtime Engine

README's "Architecture Overview" section (lines 72–84) — the file's one section whose explicit job
is to explain the architecture — describes only the skill-execution pipeline: `orchestrator`
classifies via `project-intake`, sequences `business-analyst`/`product-manager`/`ux-researcher`/
`ux-architect`/`ui-designer`, with `design-intelligence-analyzer`/`technology-advisor` feeding in
and `project-lifecycle-manager` tracking state. This is accurate as far as it goes, but it is the
*pre-v1.4.0* picture of the system.

**Three of v1.4.0's headline additions are entirely absent from this section**, and from every
other prose/narrative section of the README (Vision, Why This Exists, Key Features):

- **Entry Layer** — per `entry-layer/README.md`, "the bridge between Human Intent and AI Team
  System Execution... the first thing a raw, unstructured user request meets, before... before
  `project-intake` classifies anything, before `orchestrator` selects a workflow." This is
  upstream of everything README's Architecture Overview describes, and README never says so.
- **CLI (`runtime/cli/`)** — the concrete, worked Phase 0.5 specification for `ai-team init`/
  `create`/`run`/`validate`, including the Initialization Wizard and Bootstrap sequence.
- **Runtime Engine (`runtime/engine/`)** — the state machine, gate model, approval model, event
  model, and persistence model that mediate execution once a workflow is running.

All three appear **only** in the Repository Structure file-tree (bare directory names with a
one-line gloss), a single row in the Documentation Index table, and the Release History table's
v1.4.0 summary text. None receives a sentence explaining what it does, why it exists, or how it
relates to the pipeline the Architecture Overview does describe. A reader who reads only the
narrative sections — which is the intended "understand this in 5 minutes" path — would not know
these three layers exist at all, despite them being the release's largest architectural additions.

This is not a factual error (nothing false is stated) but a **completeness gap**: the file's
architecture explanation materially understates the current system, which is exactly what this
audit was asked to check for ("missing layers," "oversimplified architecture").

### MEDIUM — Roadmap section cites a stale version number in prose

Line 275: *"...complete as of this v1.3.1 release. Future work focuses on..."* This sentence was
never updated when the file's own version blockquote, Release History table, and every other
version-bearing section were updated to v1.4.0. It survived every prior documentation-drift sweep
in this engagement because those searches targeted skill/workflow/artifact *counts*, not this
specific "this vX.Y.Z release" phrase — the same class of miss that Phase 1.4.3's own report
flagged and recommended guarding against with a full manual read-through. `ROADMAP.md` itself
(the file this section summarizes) is a frozen historical log by this repository's own convention
and correctly was not expected to change — but README's *summary* of it is a live document and
should track the current version.

### MEDIUM — Quick Start does not cover 3 of the 8 canonical project types

`docs/quick-start/` contains exactly 5 pages: `01-first-project`, `02-existing-prd`,
`03-existing-product`, `04-feature-request`, `05-redesign` — all linked from README's Quick Start
section. There is no quick-start entry point for **Existing Design System**, **Design System
Only**, or **Prompt Engineering Request** — three of the eight canonical project types README's
own "Supported Project Types" table lists two sections earlier. A new user whose actual situation
is one of these three has no direct "start here" link and must infer that
`03-existing-product.md` is the closest analog (true for Existing Design System, since both route
to the same `existing-product` workflow) or find their own way into `design-system-only`/
`prompt-engineering-only`'s documentation without a guided first-run walkthrough.

### LOW — `runtime/` documentation-index row undersells the CLI's actual specification depth

Line 243 describes `runtime/` as covering "...future CLI (specification only — no runtime code
exists yet)." The phrase "future CLI" was accurate when only `runtime/future-cli.md`'s abstract,
nine-command sketch existed; it is now slightly dated, since `runtime/cli/` (Phase 0.5) contains a
concrete, fully worked specification — Initialization Wizard, Bootstrap sequence, 10 commands with
full reference docs, JSON Schemas, and 3 runnable example scenarios — that is considerably more
developed than "future" implies. Not incorrect (still correctly labeled specification-only, still
correctly says no runtime code exists), just a minor terminology lag relative to how mature the
CLI specification actually is.

### LOW — `docs/releases/release-readiness-report.md` row lacks a "historical" cue

Documentation Index row: *"v1.0.0 release audit: architecture integrity, user journey, workspace
model, AI hand-off flow."* The version number makes it inferable that this is historical, but
unlike several other rows in the same table, it carries no explicit "historical"/"as of that
release" qualifier, so a fast-skimming reader could momentarily read it as describing the current
release's own audit process. Low severity because the "v1.0.0" label itself is a reasonably clear
signal once noticed.

---

## System Concepts Discoverability Assessment

| Concept | Answered in README's own prose? | Notes |
|---|---|---|
| What is a Skill? | Yes | Vision + Key Features + "The 17 Skills" table |
| What is a Workflow? | Yes | "Workflow Overview" section, reasonably thorough |
| What is Runtime? | **No** | Only a docs-index row; no prose explanation of what Runtime Engine mediates or why it's separate from the skill pipeline |
| What are Artifacts? | Partial | ".md + .json" format is stated; the lifecycle (`draft`/`in_review`/`approved`/`superseded`) and the artifact registry's role are not explained in README itself |
| What is Governance? | Partial, undermined | The five human-approval-gate model and audit-before-approval flow are explained well; the specific principle citations backing these claims are wrong (see Critical finding above) |
| How are changes controlled? | Yes, but citation-affected | Contributing section correctly describes the proposal-review requirement in spirit, but its principle-8 citation has the same root-cause error as README's |

---

## Getting Started Experience Assessment

- A new user has a clear first step (`docs/quick-start/01-first-project.md`), a clear installation
  path (clone, choose full-team vs. single-skill, point the AI tool at `SKILL.md`), and
  tool-specific setup guides for 6 AI tools/environments.
- The "5-minute understanding" test **partially passes**: a reader gets an accurate, non-exaggerated
  picture of *what the system was through v1.3.x* (the skill pipeline, governance gates, artifact
  format) but not of *what's new and structurally significant in v1.4.0* (Entry Layer, CLI, Runtime
  Engine) — see the Critical/Medium architecture gap above.
- Documentation is easy to find via the Documentation Index; the hierarchy in that table matches
  the real `docs/` folder structure with no orphaned or mismatched entries found.

---

## Recommended Improvements (Not Applied — Audit Only)

1. **Correct every `PROJECT_CONSTITUTION.md` principle citation in README.md** against the
   current 8-principle text (see table above for the exact corrected numbers), and apply the
   same fix to `CONTRIBUTING.md`'s Principle 8 citation once a decision is made about where the
   "Architecture Changes Require Proposal Review" requirement should be cited from now that it is
   prose in Section 3 rather than a standalone principle.
2. **Add Entry Layer, CLI, and Runtime Engine to the Architecture Overview's prose**, even briefly
   — one sentence each describing what they do and where they sit relative to the existing
   pipeline (Entry Layer before `project-intake`; CLI as the not-yet-implemented interface a user
   would eventually run; Runtime Engine mediating state/gates/events once a workflow executes).
3. **Update the Roadmap section's summary sentence** from "as of this v1.3.1 release" to the
   current version.
4. **Add quick-start coverage (or explicit routing notes) for the 3 uncovered project types** —
   Existing Design System, Design System Only, and Prompt Engineering Request — even if it's just
   a one-line pointer to the nearest analog workflow's documentation rather than a full new page.
5. Optionally, refresh the `runtime/` docs-index row's "future CLI" phrasing to reflect the CLI's
   actual Phase 0.5 specification depth, and add a brief "historical" cue to the
   `docs/releases/release-readiness-report.md` row for consistency with other historical citations
   elsewhere in the same table.

---

## Scope Confirmation

No files were modified during this audit. No architecture, Runtime, Skills, Workflows, Artifacts,
Orchestrator, or Governance rule was changed or evaluated for correctness beyond what README
*claims about them* — this audit assessed README's fidelity to those systems, not the systems
themselves. Spec Kit was used only as a general structural-quality reference point (clear
sections, concept explanations, onboarding flow), per instruction; no Spec Kit content, wording,
or positioning was reviewed against this repository's actual files, and none is proposed for
adoption. This project's own identity — "Governed AI Product Team Infrastructure" — is intact
throughout README as currently written; no "spec-driven development" framing was found.
