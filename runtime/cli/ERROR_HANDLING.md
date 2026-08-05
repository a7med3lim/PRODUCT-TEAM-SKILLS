# CLI Error Handling (Phase 0.5, extended Phase 0.7)

**Specification only — no `ai-team` binary exists.** This document does not define a new error
taxonomy — it maps every `ai-team` command's failure modes onto `runtime/error-handling.md`'s
already-specified Eight Conditions, plus three CLI-only additions: Condition 9 (Phase 0.5, for the
three Phase 0.5 generated files, which didn't exist when `runtime/error-handling.md` was written),
and Conditions 10–11 (Phase 0.7, for `start`/`intake`, which didn't exist until Phase 0.6 and were
never mapped onto this document until this phase's Command Experience audit found the gap — see
`docs/user-experience/COMMAND_EXPERIENCE.md` Section 4).

## Reused Conditions (unchanged, see `runtime/error-handling.md`)

| # | Condition | Commands that can surface it |
|---|---|---|
| 1 | Missing Skill | `install`, `continue`, `run`, `doctor` |
| 2 | Invalid Manifest | `validate`, `doctor`, `skills` |
| 3 | Broken Workflow | `validate`, `workflows`, `continue`, `run` |
| 4 | Missing Artifact | `continue`, `run`, `status`, `artifacts` |
| 5 | Approval Failure | `continue`, `run` (never bypassed — see `CLI_REFERENCE.md`'s Global Conventions) |
| 6 | Workspace Corruption | `open`, `doctor`, `status` |
| 7 | Unknown Project Type | `init`, `create` (an out-of-range `--type` value) |
| 8 | Unsupported AI Tool | `install`, `config set tool.default` |

Each surfaces with exactly the user message and escalation path `runtime/error-handling.md`
already specifies for that condition — the CLI is one more caller of the same recovery logic,
never a second implementation of it.

## Condition 9 — Invalid Generated File (Phase 0.5 addition)

**Detection:** `open`, `status`, `continue`, `doctor`, or `validate --project` reads one of the
three Phase 0.5 generated files (`project-context.yaml`, `workflow-plan.yaml`,
`runtime-state.json`) and finds it missing, unparseable, failing its schema
(`runtime/cli/schemas/*.schema.json`), or violating `GENERATED_FILES.md`'s Cross-File Consistency
Rules (e.g. `workflow-plan.yaml`'s `project_type` doesn't match `project-context.yaml`'s).

**Recovery:** Report which file, which rule failed, and whether `ai-team doctor --project
<name>` can auto-diagnose further. No command auto-regenerates a generated file from a stale or
corrupted state without an explicit confirmation — the same "never silently overwrite" discipline
`runtime/future-cli.md`'s `apt update` (now `ai-team update`) already applies to skill contract
updates.

**User Message:** Names the exact file, the exact field/rule, and the exact governed artifact
(`project-context.md`/`.json` or `workflow-plan.md`/`.json`) that remains authoritative and could
be used to manually regenerate the mirror, per `GENERATED_FILES.md`'s parity rules.

**Escalation:** Always requires human confirmation before any regeneration — consistent with
Condition 6 (Workspace Corruption)'s existing escalation posture.

## Condition 10 — Unparseable Entry Request (Phase 0.7 addition)

**Detection:** `ai-team start` receives a raw request that is empty, or that matches none of the
7 scenario signal sets `entry-layer/DECISION_RULES.md` defines (the "no signal matches" branch of
`entry-layer/WORKFLOW.md` Step 2). This did not fit any of the reused Conditions 1–9 above — none
of them concern the raw, pre-classification input `start` accepts — so it is documented here as
its own minimal condition rather than force-fit into an unrelated one.

**Recovery:** Ask the human to rephrase or provide more detail; never fabricate a
`detected_intent`. No file is written until a request produces at least a low-confidence match.

**User Message:** States that the request couldn't be matched to a known scenario and shows the 7
supported scenario examples (`entry-layer/DECISION_RULES.md`'s scenario list) as a prompt.

**Escalation:** None needed — this is an expected, recoverable input state, not a system failure;
the human simply retries `ai-team start` with a clearer request.

## Condition 11 — Missing Entry Request (Phase 0.7 addition)

**Detection:** `ai-team intake` is run but `.ai-team/entry-request.json` does not exist (i.e.
`ai-team start` was never run for this project).

**Recovery:** Recommend running `ai-team start` first. This reuses the same shape as Condition 4
(Missing Artifact) but is listed separately since `entry-request.json` is not a governed artifact
— it's a Phase 0.6 CLI-generated file, same tier as the three Phase 0.5 generated files Condition
9 already covers.

**User Message:** Names the missing file and the exact recommended next command.

**Escalation:** None needed — same posture as Condition 10.

## CLI-Specific Escalation Rule

No `ai-team` command ever presents an error as a prompt to "auto-fix and continue" for a
condition that touches a governed artifact, an approval gate, or a skill/workflow definition.
Read-only Inspection commands (`validate`, `doctor`, `workflows`, `artifacts`, `skills`) only ever
report; only `open`/`init`/`create` (all pre-execution) and `config` (non-governance keys only,
per `CONFIG.md`) ever write, and each states what it wrote before exiting.
