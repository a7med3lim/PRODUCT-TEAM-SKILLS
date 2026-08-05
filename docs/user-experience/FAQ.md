# FAQ & Canonical Question Flows

## Part 1 — Canonical Questions Asked, Per Scenario

These are the questions a human would actually be asked, whether via `ai-team start`'s follow-up
step (`entry-layer/WORKFLOW.md` Step 3) or the Initialization Wizard's Project Classification
phase (`runtime/cli/INIT_WIZARD.md`). Each list maps directly onto `entry_request`'s
`project`/`preferences`/`references` fields (`entry-layer/OUTPUT_CONTRACT.md`) — no question here
asks for anything outside that already-defined shape.

### New Product

- What are you building?
- Who are the target users?
- What platform (web, mobile, cross-platform)?
- Preferred language?
- Existing brand, or new?
- Any specific design requirements?

*(Populates `entry_request.project.{project_name, platform, domain}`,
`preferences.{language, brand}`.)*

### Existing Product Improvement

- What's the repository?
- What's the current technology stack?
- What problems are you trying to solve?
- What's the desired outcome?

*(Populates `references.existing_repository`, `preferences.technology_preferences`, and informs
`project-intake`'s fuller classification once Bootstrap runs.)*

### Migration

- What's the repository?
- What's the current technology?
- What's the target technology?
- Are there constraints on the migration (timeline, must-keep features, data migration needs)?

*(An extension of the Existing Product question set — migration always starts from "you have an
existing product," per `entry-layer/DECISION_RULES.md` Scenario 3's signal:
has_shipped_product = true.)*

### Design System Only

- Do you have an existing Figma file?
- What's your brand?
- Which platforms (web, iOS, Android, all)?
- Do you already have design tokens?
- Preferred implementation framework?

*(Populates `references.existing_design_files`, `preferences.{brand, technology_preferences}`.)*

### Design Audit

- What's the scope of the audit (whole system, specific components, specific product)?
- Do you have existing Figma/design files to review?
- Any known pain points you want flagged?

*(A narrower version of the Design System Only question set — an audit reads existing state, it
does not ask what to build.)*

### Prompt Engineering

- Which AI model(s) are you using?
- What's your current prompt (if any)?
- What behavior do you expect from the AI?
- What criteria would you use to evaluate a good response?

*(Populates `entry_request.project.domain` and informs `prompt-engineer`'s own
`INPUT_CONTRACT.md` once the workflow runs.)*

### AI Workflow Improvement

- What's your current AI automation workflow?
- What's the AI model or agent involved?
- What isn't working, or what would "improved" look like?
- Any existing documentation of the current workflow?

*(A merge of the Existing Product and Prompt Engineering question sets — this scenario always
starts from an existing AI-driven system, per `entry-layer/DECISION_RULES.md` Scenario 7's
`system_category: ai-workflow` signal.)*

## Part 2 — General FAQ

**Q: Do I have to answer every question up front?**
A: No. `ai-team start` asks only the minimum needed to fill `entry_request`'s gaps
(`entry-layer/WORKFLOW.md` Step 3); the fuller Initialization Wizard still runs afterward and can
fill in the rest. Skipping `ai-team start` entirely and going straight to `ai-team init` also
works — see `USER_JOURNEYS.md`'s cross-cutting notes.

**Q: What if the Entry Layer guesses my scenario wrong?**
A: Its recommendation is never final. `project-intake` re-classifies regardless, and a human can
review/correct the recommendation via `ai-team intake` before anything is created
(`entry-layer/RESPONSIBILITIES.md`'s non-overlap statement).

**Q: Why do some scenarios (Migration, Design Audit, Prompt Engineering) have no approval gate?**
A: Only artifacts on the New Product/Existing Product Improvement path reach a
Constitution-mandated gate (`PROJECT_CONSTITUTION.md` Section 8). The other scenarios are
intentionally narrower or advisory-only (e.g. a technology recommendation, per Constitution
Principle 8, Technology Advisory Only) — see `SCENARIO_MATRIX.md`'s "Human Checkpoints" column and
its reading note on what "None" actually means.

**Q: Can I run `ai-team start` on a project I've already initialized?**
A: The Entry Layer is a first-contact layer only. An already-initialized project (one with an
existing `.ai-team/` directory) is resumed with `ai-team continue`/`ai-team status`/`ai-team open`
instead — these bypass the Entry Layer entirely (`entry-layer/WORKFLOW.md`'s "Not part of this
workflow" section).

**Q: Where do I see what artifacts my project will produce before I commit to running the full
workflow?**
A: `SCENARIO_MATRIX.md`'s "Expected Artifacts" column, or `ai-team workflows`/`ai-team artifacts`
(Inspection category, `runtime/cli/CLI_REFERENCE.md`) once the CLI exists.

**Q: Is any of this actually runnable today?**
A: No. Every document under `entry-layer/`, `runtime/cli/`, and `docs/user-experience/` is a
specification for a future implementer — see `runtime/cli/README.md`'s boundary statement, which
applies system-wide. Nothing in this repository executes.
