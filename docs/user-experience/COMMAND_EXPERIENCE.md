# CLI Experience Audit

An audit of the `ai-team` CLI's **user-facing experience** — naming consistency, user-friendly
descriptions, examples, error states, help messages, and first-time-user flow — across the six
commands most relevant to getting a project started: `init`, `create`, `open`, `status`, `start`,
`intake`. This is a presentation-layer audit, not a redefinition: every finding traces back to
`runtime/cli/CLI_REFERENCE.md` (the canonical command reference), and any fix is applied there,
never invented here.

## 1. Naming Consistency

| Check | Result |
|---|---|
| All commands use the `ai-team <verb>` pattern, no inconsistent casing/separators | ✅ Pass — `init`, `create`, `open`, `status`, `start`, `intake` are all single lowercase verbs |
| Verb choice matches the action (`create` mutates, `status` reads, `start` begins a flow) | ✅ Pass |
| No two commands use different verbs for the same underlying action | ✅ Pass — `create` (non-interactive scaffold) is distinct in purpose from `init` (interactive wizard), documented as siblings, not synonyms |
| Category grouping is visible in the reference (`CLI_REFERENCE.md`'s Command Index table) | ✅ Pass — Entry / Bootstrap / Session / Inspection / Management, each command tagged |

## 2. User-Friendly Descriptions

| Command | Current one-line purpose (`CLI_REFERENCE.md`) | Friendly to a first-time reader? |
|---|---|---|
| `start` | "Convert a raw, unstructured request into a structured entry_request, then hand off to init" | ✅ Clear, but assumes the reader knows what `entry_request` is — acceptable, since the full command entry defines it immediately below |
| `intake` | "Review/edit the structured entry_request before execution continues" | ✅ Clear |
| `init` | "Run the Initialization Wizard; bootstrap a new project" | ✅ Clear |
| `create` | "Non-interactive workspace scaffold" | ✅ Clear, correctly signals it's the non-interactive sibling of `init` |
| `open` | "Attach the current CLI session to an existing project" | ✅ Clear |
| `status` | "Report the open project's current state" | ✅ Clear |

**Finding:** all six one-line descriptions are consistent in tense (imperative), length, and
vocabulary. No change required.

## 3. Examples

| Command | Example present in `CLI_REFERENCE.md`? | Assessment |
|---|---|---|
| `start` | ✅ Two forms shown (`ai-team start "<raw request text>"` and no-argument interactive form) | Good — covers both the quick and guided path |
| `intake` | ✅ `ai-team intake [--edit]` | Good, but no worked example of the printed output — see Gap 1 below |
| `init` | ✅ Full flag list | Comprehensive but flag-heavy for a first-time reader — see Gap 2 |
| `create` | ✅ | Good, minimal |
| `open` | ✅ | Good, minimal |
| `status` | ✅ | Good, minimal |

**Gap 1 — no worked `ai-team intake` output example.** Every other Entry/Bootstrap command shows
its exit expectations in prose; `intake` would benefit from one full worked example (a printed
`entry_request` before/after `--edit`), mirroring the pattern `entry-layer/examples/` already
established for `entry_request` itself. **Not fixed in this phase** — flagged as a documentation
gap (`Section 5. Missing Gaps` below) rather than authored here, since it's additive content, not
a correction to an existing description.

**Gap 2 — `init`'s full flag list has no "minimal path" callout.** A first-time user typing
`ai-team init my-project` with zero flags should see, up front, that every flag is optional and
the wizard will ask interactively — this is true per `CLI_REFERENCE.md`'s own Behavior section,
but the flag list itself doesn't visually separate "commonly used" from "advanced." **Not fixed in
this phase** — a formatting/emphasis concern for a future CLI help-text implementation, not a
factual correction.

## 4. Error States

`ERROR_HANDLING.md` maps 8 reused conditions plus 1 CLI-specific condition (Condition 9, Invalid
Generated File) onto which commands can surface them. Checked against the 6 audited commands:

| Command | Error conditions it can surface (per `ERROR_HANDLING.md`) | Covered? |
|---|---|---|
| `init` | Condition 7 (Unknown Project Type), Condition 9 (Invalid Generated File) | ✅ |
| `create` | Condition 7 (Unknown Project Type) | ✅ |
| `open` | Condition 6 (Workspace Corruption), Condition 9 | ✅ |
| `status` | Condition 4 (Missing Artifact), Condition 6, Condition 9 | ✅ |
| `start` | *(none listed)* | ❌ **Gap found — see below** |
| `intake` | *(none listed)* | ❌ **Gap found — see below** |

**Finding (real gap, fixed in this phase):** `ERROR_HANDLING.md` was written in Phase 0.5, before
`start`/`intake` existed (Phase 0.6). Neither command's failure modes were ever mapped onto the
Eight/Nine Conditions. This is a genuine documentation gap, not a design flaw — corrected in
`runtime/cli/ERROR_HANDLING.md` (Section 6, Phase 0.7 CLI documentation review): `start` can
surface an empty/unparseable raw request (a new, narrow addition — not one of the 9 existing
conditions, since none fit; documented as a distinct, minimal failure mode consistent with
`entry-layer/WORKFLOW.md` Step 2's "no signal matches" branch) and `intake` can surface Condition
4-equivalent "no `entry-request.json` exists yet" (reuses the existing Missing Artifact pattern).

## 5. Help Messages

`ai-team help [<command>]` prints the Command Index (no argument) or a named command's full entry
(with argument), grouped by category (`CLI_REFERENCE.md`). Checked:

| Check | Result |
|---|---|
| `help` (no arg) lists all 6 audited commands, correctly categorized | ✅ Pass — Entry category now present since Phase 0.6 |
| `help start` / `help intake` resolve to real entries | ✅ Pass — both fully documented in `CLI_REFERENCE.md`'s Entry Commands section |
| Every command's help text would include its exit expectations | ✅ Pass — `CLI_REFERENCE.md` documents "Exit expectations" for every command uniformly |

## 6. First-Time User Experience

Walking the two possible first-time paths:

**Path A — `ai-team start "<raw request>"` first:**
1. Human types one sentence.
2. `entry-layer/` rules run; a confidence-scored recommendation prints.
3. Human is told the next command (`ai-team intake` to review, or `ai-team init` to proceed).
4. If they proceed to `init`, the wizard is pre-filled — fewer questions than Path B.

**Path B — `ai-team init` directly, no prior `start`:**
1. Human runs `init` with no arguments.
2. The full Initialization Wizard runs from scratch (`INIT_WIZARD.md`'s two phases).
3. Same end state as Path A, just more questions asked directly instead of pre-filled.

**Finding:** both paths converge on the same Bootstrap Sequence and produce identical
`project.manifest.json`/`project-context.yaml` output — consistent, no divergent behavior a
first-time user could be confused by. `entry-layer/WORKFLOW.md`'s "Not part of this workflow"
section already documents that `ai-team continue`/`status` on an *existing* project bypass the
Entry Layer entirely, which is the correct, intentional boundary (re-running Entry Layer against
an already-initialized project is out of scope, never silently attempted).

## Summary of Findings

| # | Finding | Severity | Action |
|---|---|---|---|
| 1 | `intake` has no worked output example | Minor | Documented as a gap (`Section 5` of the final report), not fixed here |
| 2 | `init`'s flag list has no minimal-path visual callout | Minor | Documented as a gap, not fixed here (formatting concern for a future implementation) |
| 3 | `ERROR_HANDLING.md` never mapped `start`/`intake` failure modes | **Real gap** | **Fixed** — `runtime/cli/ERROR_HANDLING.md` updated (Phase 0.7 CLI documentation review) |

No naming, description, or help-message inconsistency was found across the 6 audited commands.
