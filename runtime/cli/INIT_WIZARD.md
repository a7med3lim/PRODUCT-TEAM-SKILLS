# Initialization Wizard — `ai-team init` (Phase 0.5)

A guided question flow in two phases: **Phase 1 (Project Classification)** collects exactly the
raw signal `project-intake` already needs (per `skills/project-intake/INPUT_CONTRACT.md`/
`DECISION_RULES.md`) — nothing more, nothing invented; the wizard never classifies `project_type`
or `requested_scope` itself. **Phase 2 (Environment & Output Configuration)** collects CLI-layer
environment preferences that no skill contract governs — these never feed `project-intake` or any
other skill; they only configure how `ai-team` itself behaves for this project (`CONFIG.md`'s
Project tier).

## Phase 1 — Project Classification

```
Q1. "What are you building or working on?" (free text)
    -> becomes raw_request / project-context.raw_request_excerpt

Q2. "Do you already have a shipped product or system?" (yes/no)
    -> has_shipped_product signal (project-intake/DECISION_RULES.md rule 2)

    IF yes:
      Q2a. "Do you have a documented design system (style guide, token set,
            component library) for it?" (yes/no)
          -> has_documented_design_system signal (rule 3/4)

      Q2b. "What best describes what you need right now?"
           [ ] Just an assessment/audit of what exists, nothing more yet
           [ ] A scoped set of improvements
           [ ] Moving it to a new platform/stack (migration)
           [ ] Extracting/formalizing the design system from it
           [ ] Recovering/documenting an undocumented system
           [ ] Improving an existing AI feature/workflow already in it
           [ ] A full, ground-up re-evaluation
          -> requested_scope signal (project-intake/DECISION_RULES.md's
             `requested_scope` Derivation rules 1-7) -- only asked when Q2 = yes;
             the wizard presents these seven options verbatim, it does not
             infer between them from free text (that inference already lives
             in DECISION_RULES.md as a fallback for --non-interactive mode,
             where Q2b is skipped and the raw text from Q1 is used instead).

    IF no:
      Q2c. "Do you already have a formal PRD or spec document?" (yes/no,
            optionally paste/attach it)
          -> has_prd signal (rule 1)

      Q2d. "Is this scoped entirely to prompt engineering (no product to
            build around it)?" (yes/no)
          -> is_prompt_engineering_only_request signal (rule 0)

      Q2e. "Is this scoped entirely to a design system (no product to build
            around it)?" (yes/no)
          -> is_design_system_only_request signal (rule 0)

Q3. "Is this a discrete, additive change, or an intentional overhaul of
     existing UX/UI?" (additive / overhaul / neither)
    -> is_discrete_addition / is_intentional_overhaul signals (rules 3/4/5)
    -> skipped entirely if Q2d or Q2e was answered yes (a design-system-only
       or prompt-engineering-only request has no "existing UX/UI" to
       overhaul)

Q4. "Who is this for?" (free text, may answer "not sure yet")
    -> project-context.target_users

Q5. "What platform(s)?" [web] [ios] [android] [desktop] [api]
    [cross-platform] [not sure yet]
    -> project-context.platforms

Q6. "Anything already built or existing I should know about?" (free text /
     attachments — screenshots, exports, a live URL, code excerpts)
    -> project-context.existing_assets AND, when project_type resolves to
       existing_product/existing_design_system, becomes
       existing-project-analyzer's existing_system_material input

Q7. "Any constraints on initial scope (MVP boundary)?" (free text, optional)
    -> project-context.mvp_scope_notes
```

## What happens after the last question

The wizard does **not** run `project-intake`'s classification itself — it packages Q1–Q7's answers
into exactly the `raw_request` + `attachments` shape `project-intake/INPUT_SCHEMA.json` requires,
then (conceptually) hands that to the Bootstrap step (`BOOTSTRAP.md`), which is what actually
invokes `project-intake` (classification), and then `orchestrator` (workflow selection). The
wizard's only output before that handoff is a draft `project-context.yaml` (see
`GENERATED_FILES.md`) — a human-readable capture of the raw answers, not yet a classified
`project-context` artifact.

## `--non-interactive` mode

Every question above accepts a corresponding flag (`--goal`, `--has-product`,
`--design-system-documented`, `--scope`, `--has-prd`, `--prompt-engineering-only`,
`--design-system-only`, `--change-type`, `--users`, `--platforms`, `--existing-assets`,
`--mvp-notes`) so the same flow can run unattended. Omitted flags fall back to `"unknown"` with an
open question recorded — the same honesty discipline `project-intake/DECISION_RULES.md` already
requires when a signal is genuinely absent, never a guessed default.

## Phase 2 — Environment & Output Configuration

Asked once Phase 1's classification is complete and confirmed. Every answer here writes only to
`CONFIG.md`'s Project tier (`projects/<project-name>/.ai-team/config.yaml`) — none of it is a
`project-intake` input, and none of it is schema-validated by `runtime/cli/schemas/
project-context.schema.json`.

```
Q8. "Primary language for generated documentation?" (default: en)
    -> config: project.language

Q9. "Workspace location?" (default: ./projects/<project-name>)
    -> config: project.workspace_path (also becomes apt/ai-team create's --output)

Q10. "Enable any extensions for this project?"
     [ ] custom-skills   [ ] custom-workflows   [ ] custom-playbooks   [ ] custom-knowledge
    -> config: project.extensions (see ai-team extensions in CLI_REFERENCE.md; reuses the four
       existing extensions/custom-*/ directories, invents no fifth kind)

Q11. "Which AI tool(s) will host this project's skills?"
     [claude] [chatgpt] [gemini] [cursor] [qwen] [local-models]
     (matches package-manifest.json's compatible_agents exactly)
    -> config: project.ai_providers

Q12. "Will this project use Figma for design handoff?" (yes/no)
    -> config: project.figma_enabled (informational only -- does not change whether
       ui-designer's figma-hand-off-package or design-prompt-generator's
       figma-design-prompt are produced; those remain governed by the actual
       workflow/skill contracts, never by this config flag)

Q13. "Initialize a git repository for this project workspace?" (init/skip)
    -> config: project.git_init

Q14. "Confirm output location for the generated workspace:" (default from Q9)
    -> config: project.output_path

Q15. REVIEW -- print every Phase 1 + Phase 2 answer for confirmation.
     [confirm] [edit an answer] [cancel]

Q16. GENERATE -- (only after confirmation, or immediately under --non-interactive)
     runs the Bootstrap Sequence (BOOTSTRAP.md), writing the workspace and all
     three Phase 0.5 generated files.
```

Every field written in Phase 2 lives in `CONFIG.md`'s Project-tier schema
(`runtime/cli/schemas/config.schema.json`), never in `project-context.yaml`/
`workflow-plan.yaml`/`runtime-state.json` — keeping the CLI's own environment preferences
structurally separate from the skill-governed classification data those three files mirror.

## Explicitly out of scope for this wizard

- Classifying `project_type` or deriving `requested_scope` — both remain
  `project-intake/DECISION_RULES.md`'s sole decision authority; the wizard only supplies the
  signals those rules consume.
- Selecting the workflow — remains `orchestrator/DECISION_RULES.md`'s Workflow Selection /
  Existing Project Decision Point, per `BOOTSTRAP.md`.
- Producing any governed artifact directly — the wizard's own output
  (`project-context.yaml`) is a raw-answer capture, not a substitute for the real
  `project-context.md`/`.json` pair `project-intake` produces once actually invoked.
