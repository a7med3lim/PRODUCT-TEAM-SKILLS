# Input Contract — Entry Layer

## What the Entry Layer accepts

A single **raw, unstructured request** — free text a human typed, before any structured wizard
question has been asked, before `project-intake` has run, before `orchestrator` has selected
anything. This is deliberately the loosest input contract in the repository: no required schema
on the human-authored text itself, because the whole point of this layer is to sit in front of
structure, not require it.

## Accepted forms

- **Minimal text only** — e.g. *"I want to build a SaaS product."* The Entry Layer must be able
  to produce a partial `entry_request` from this alone (see `WORKFLOW.md`'s follow-up-question
  step for how the gaps get filled).
- **Text plus known project facts** — e.g. name, an existing repository URL, existing design file
  links, a target platform — supplied in the same message or in follow-up answers.
- **Text referencing existing artifacts** — e.g. *"I have an existing app and want improvements,
  here's the repo,"* which populates `references.existing_repository`.

## What it does NOT require

- No pre-classified `project_type` or `requested_scope` — that would make the Entry Layer
  redundant with its own job.
- No structured YAML/JSON from the human — that is the CLI Init Wizard's job
  (`runtime/cli/INIT_WIZARD.md`), not this layer's.
- No prior `.ai-team/` directory, no existing `project.manifest.json` — the Entry Layer is what
  runs *before* any of those exist for a brand-new request (for an already-initialized project,
  the human uses `ai-team continue`/`ai-team status` instead, bypassing the Entry Layer entirely —
  see `WORKFLOW.md`).

## Raw request fields (informal — not a schema, since input is unstructured text)

| Field | Required | Notes |
|---|---|---|
| `raw_request` (free text) | Yes | The literal human-authored message. Never modified, always preserved verbatim in `entry_request.intent.raw_request`. |
| Follow-up answers (free text or short structured picks) | No, collected only if `raw_request` alone is insufficient to populate `OUTPUT_CONTRACT.md`'s required fields | See `WORKFLOW.md` Step 3. |

## Boundary

The Entry Layer never validates the raw request against `PROJECT_CONSTITUTION.md`, never rejects
a request for policy reasons, and never requires the human to pre-classify anything themselves —
classification is exactly the job this layer (as a recommendation) and `project-intake` (as the
final authority) perform, never the human's job to do up front.
