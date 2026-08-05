# Workflow — Entry Layer

Step-by-step process from a raw human request to a completed `entry_request`.

## Step 1 — Receive raw request

The human types a single free-text request (`INPUT_CONTRACT.md`). The Entry Layer stores this
verbatim as the eventual `intent.raw_request` — never edited, never summarized away.

## Step 2 — Match against the 7 scenario signal sets

Apply `DECISION_RULES.md`'s signal matching (reusing `project-intake`'s existing signal
vocabulary) to produce a candidate `detected_intent` + `project_type` + `requested_scope` triplet
and a `confidence` score.

- **Single clean match, confidence high:** proceed to Step 3 with the fields already populated.
- **Multiple signals match, confidence low:** proceed to Step 3 with a clarifying question that
  names the ambiguity (e.g. *"This sounds like it could be a migration or a design audit — which
  is closer to what you need?"*), rather than silently forcing a guess.
- **No signal matches:** proceed to Step 3 asking the human to describe their goal in different
  terms; do not fabricate a `detected_intent`.

## Step 3 — Collect missing project information

Check `OUTPUT_CONTRACT.md`'s required fields against what Step 1/2 already produced. For any gap
(commonly `project_name`, `references.existing_repository`, `preferences.language`), ask the
minimum number of follow-up questions needed to fill it — a lighter-weight, earlier pass than
`runtime/cli/INIT_WIZARD.md`'s Phase 1, which still runs in full once `ai-team start` hands off
to Bootstrap. The Entry Layer does not attempt to replicate the Init Wizard's full question set;
it only fills what `entry_request` itself requires.

## Step 4 — Assemble `entry_request`

Populate all four sections (`identity`, `intent`, `project`, `preferences`, `references`) per
`OUTPUT_CONTRACT.md`. Generate `user_request_id` and `created_at` at this point.

## Step 5 — Hand off, never execute

`entry_request` is handed to the AI Team CLI's `ai-team start` command. The Entry Layer's job ends here — it does not
write `.ai-team/project.manifest.json` itself, does not invoke `project-intake`, does not invoke
`orchestrator`, does not select a workflow. `ai-team start` (`runtime/cli/CLI_REFERENCE.md`)
takes over: it persists `entry_request` (e.g. `.ai-team/entry-request.json`), then proceeds
through Bootstrap, `project-intake` classification, and `orchestrator` workflow selection exactly
as those layers already define, unmodified by this phase.

## Step 5a — Optional human review (`ai-team intake`)

Before `ai-team start` proceeds to Bootstrap, the human may run `ai-team intake` to view and edit
the assembled `entry_request` — correcting a misdetected `project_type`, adding a missed
reference, etc. — before execution continues. This is a review/edit step over the Entry Layer's
own output, not a new capability the Entry Layer itself performs.

## Not part of this workflow

- Re-running `project-intake`'s own classification logic — the Entry Layer's Step 2 is a lighter
  reuse of the same signals, not a call into `project-intake` itself (which doesn't run until
  `orchestrator` invokes it later in the real pipeline).
- Anything after handoff — Bootstrap, classification, workflow selection, skill execution, and
  artifact generation are all owned and executed by layers this phase does not touch.
- Already-initialized projects — a human running `ai-team continue` or `ai-team status` on an
  existing `.ai-team/` directory never passes through the Entry Layer at all; this workflow
  applies only to first-contact, pre-initialization requests.
