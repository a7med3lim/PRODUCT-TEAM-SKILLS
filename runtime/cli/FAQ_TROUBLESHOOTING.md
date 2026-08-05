# FAQ & Troubleshooting (Phase 0.5 — Specification)

**Specification only — no `ai-team` binary exists.** These are anticipated questions/issues for a
future implementation, written now so the design already accounts for them. Combined into one
document (rather than two) since every troubleshooting entry below is really an FAQ answer with a
recovery step attached — see the Phase 0.5 completion report for this consolidation decision.

## FAQ

**Q: Why is the CLI called `ai-team` and not `apt`?**
`apt` was `runtime/future-cli.md`'s original placeholder name, explicitly flagged as unchecked for
conflicts (Debian's package manager already uses it). Phase 0.5 decided `ai-team` instead — see
`runtime/future-cli.md`'s Naming note.

**Q: Can `ai-team continue` skip a human approval gate if I'm in a hurry?**
No, under any flag, ever — see `CLI_REFERENCE.md`'s Global Conventions and `CONFIG.md`'s
Governance Boundary. This is not a missing feature; it is a deliberate constraint the Constitution
requires.

**Q: Why are `project-context.yaml`/`workflow-plan.yaml` YAML but `runtime-state.json` JSON?**
The two YAML files are meant to be read (and, rarely, hand-corrected) by a human between CLI
invocations; `runtime-state.json` is machine-only state a human is never expected to edit. See
`GENERATED_FILES.md`'s per-file rationale.

**Q: Can I edit `workflow-plan.yaml` by hand to reorder steps?**
Not meaningfully — the real `workflow-plan` artifact `orchestrator` produces (per
`skills/orchestrator/OUTPUT_SCHEMA.json`) remains authoritative the moment it exists;
`workflow-plan.yaml` is a mirror, not a control surface (`GENERATED_FILES.md`'s parity rules).

**Q: What happens to `project-context.yaml` once the real `project-context.md`/`.json` exists?**
It remains on disk as a convenience mirror, but is superseded in authority — see
`GENERATED_FILES.md`'s Cross-File Consistency Rules.

**Q: How do I add a new AI provider option?**
`project.ai_providers` (`CONFIG.md`) enumerates `package-manifest.json`'s `compatible_agents`
list — adding a provider means updating that list, not this CLI's config schema independently
(no duplicated source of truth).

## Troubleshooting

| Symptom | Likely cause | Recovery |
|---|---|---|
| `ai-team open` fails with "generated files missing/invalid" | Workspace was partially created, or hand-edited into an invalid state | Run `ai-team doctor --project <name>`; see Error Handling Condition 9 (`ERROR_HANDLING.md`) |
| `ai-team continue` reports `blocked_on_gate` and does nothing | A human approval gate is pending — this is expected, not a bug | Resolve the gate through the normal approval process (`approval-agent`); `ai-team` never resolves it for you |
| `ai-team init --non-interactive` exits with an "insufficient answer" error | A required question's flag was omitted and the fallback (`"unknown"`) wasn't enough for `project-intake` to classify confidently | Re-run with the missing flag supplied, or drop `--non-interactive` and answer interactively |
| `ai-team config set <key>` fails | The key falls outside the four allowed namespaces (`output.*`/`tool.*`/`project.*`/`session.*`), or would alter a governance concern | See `CONFIG.md`'s Governance Boundary — this is a deliberate refusal, not an error to work around |
| Two generated files disagree (e.g. `workflow-plan.yaml`'s `project_type` doesn't match `project-context.yaml`'s) | Manual edit, or a partial/interrupted regeneration | `ai-team validate --project <name>` names exactly which Cross-File Consistency Rule failed |
| A workflow I expect isn't reachable from my `project_type` | Check `architecture/workflow-map.md`'s Selection Logic table and, for `existing_product`/`existing_design_system`, the Existing Project Decision Point's `requested_scope` branches | `ai-team workflows --project-type <type>` reports exactly what's reachable and why |
