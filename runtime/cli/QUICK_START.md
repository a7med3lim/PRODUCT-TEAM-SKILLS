# CLI Quick Start (Phase 0.5 — Specification)

**Specification only — no `ai-team` binary exists.** This walks through the conceptual first
session, once a real implementation exists, cross-referencing every command and file to its full
specification elsewhere in `runtime/cli/`.

## 1. Bootstrap a project

```
ai-team init
```

Answers the Initialization Wizard's two phases (`INIT_WIZARD.md`) — Project Classification, then
Environment & Output Configuration — reviews the collected answers, and generates the workspace.

## 2. Check what got created

```
ai-team status
```

Prints the selected workflow, current `execution_state`, and classification summary — reading
`runtime-state.json`, `workflow-plan.yaml`, `project-context.yaml` (`GENERATED_FILES.md`).

## 3. See the full plan

```
ai-team workflows --project-type <your-project-type>
ai-team artifacts
```

`workflows` shows why that workflow was selected; `artifacts` shows what each step will produce
and its current status.

## 4. Advance the workflow

```
ai-team continue
```

Runs the next step whose dependencies are satisfied, or reports `blocked_on_gate` if a human
approval is pending — never bypassed (`CLI_REFERENCE.md`'s Global Conventions).

## 5. Come back later

```
ai-team open <project-name>
ai-team status
ai-team continue
```

`open` re-attaches the session to a project you started earlier; `status`/`continue` behave
identically to a same-session run.

## Example, end to end (from `runtime/cli/examples/idea-new-product/`)

The files in that folder are exactly what step 1 above would produce for the raw request "I want
to build a tool that looks at incoming support emails and automatically sorts them by urgency for
a small team." — see `runtime/cli/examples/README.md` for all three worked scenarios.

## Where to go next

- Full command list: `CLI_REFERENCE.md`
- What each generated file means: `GENERATED_FILES.md`
- Configuration: `CONFIG.md`
- Something went wrong: `FAQ_TROUBLESHOOTING.md`
