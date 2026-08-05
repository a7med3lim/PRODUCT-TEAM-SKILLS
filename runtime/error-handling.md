# Runtime Error Handling

**This is a specification document. No runtime code exists yet; nothing here is executable.**
Everything below describes *intended* detection and recovery behavior a future runtime
implementation should follow — none of these mechanisms exist today. No component named here
(Runtime Adapter, Package Loader, Skill Loader, Workflow Loader, Artifact Manager, Workspace
Generator, Approval Manager, Execution Context, Output Writer, History Manager — see
[`runtime-components.md`](./runtime-components.md)) has been built. Where this document says a
component "would detect" or "should recover," that is a specification for a future
implementation, not a description of current behavior.

## Scope and Relationship to Existing Troubleshooting Docs

This document covers **runtime detection and recovery mechanics** — how a future host
application's runtime layer would notice a failure condition and what it would do about it
programmatically, before a human ever sees a message. It does not restate or replace
[`docs/troubleshooting/README.md`](../docs/troubleshooting/README.md), which is **user-facing
guidance**: what a person experiences, why it likely happened, and how they resolve it by hand
today, with no runtime layer assumed. Where a failure condition below has a governed resolution
path already documented there (for example "Missing Artifact," which is the runtime-detection
side of that document's "Broken Artifact Chain" entry), this document cites it rather than
duplicating it.

## The Eight Conditions

### 1. Missing Skill

**Detection:** The Skill Loader (per `runtime-components.md`) resolves a workflow step's `skill`
field (from a `workflows/<id>/workflow.json` `execution_order` entry, or from
`skills/index.json`'s `default_team` list) against the set of skill folders actually present and
loadable in the installed package. A skill is "missing" when its name appears in the workflow or
index but no corresponding `skills/<name>/SKILL.md` (and the other 19 canonical contract files
per `PROJECT_CONSTITUTION.md` Principle 1's infrastructure) can be loaded — for example, a
single-skill installation (`docs/installation/install-single-skill.md`) that omitted a skill the
selected workflow requires.

**Recovery:** The Skill Loader should halt assignment of the step naming the missing skill before
handing anything to the Orchestrator (per the pipeline in `runtime/architecture.md`, Skill
Discovery precedes Workflow Selection and Orchestrator sequencing, so a missing skill should be
caught before a `task-assignment` referencing it is ever issued). It should not silently skip the
step or substitute another skill — per `PROJECT_CONSTITUTION.md` Principle 2, every responsibility
belongs to exactly one skill, so there is no safe fallback owner. No automatic recovery is
specified; this condition always surfaces to the installer/operator.

**User Message:** Plain-language statement naming the missing skill, the workflow step that
requires it, and a pointer to `docs/installation/install-full-team.md` (for a full reinstall) or
`docs/installation/install-single-skill.md` (if a narrower install was intentional and the
workflow choice was the mistake).

**Escalation:** Always requires human intervention — either installing the missing skill or
selecting a workflow that doesn't require it. This is a package-completeness problem, not
something the runtime can work around automatically.

### 2. Invalid Manifest

**Detection:** The Package Loader reads `package-manifest.json`; the Skill Loader reads
`skills/index.json` and each `skill-manifest.json`. A manifest is "invalid" when it fails to
parse as JSON, is missing a field the loader depends on (e.g. `compatible_agents`, `inputs`,
`outputs`, `manifest`/`definition` paths in `skills/index.json`'s per-skill entries), or a
referenced path (e.g. a `manifest` or `definition` field pointing at a `skill-manifest.json` or
`SKILL.md`) does not resolve to a real file.

**Recovery:** The Package Loader or Skill Loader should fail closed on the specific
manifest/skill it cannot parse or resolve, rather than guessing at defaults for missing fields —
inventing values (e.g. assuming `compatible_agents` includes every tool when the field is absent)
would silently violate the manifest's own declared contract. If the invalid manifest belongs to
one skill among many in a full-team install, the loader should still surface every other
successfully-loaded skill/manifest rather than aborting the entire load, since the failure is
scoped to one file.

**User Message:** Plain-language statement of which manifest file failed to load, whether the
cause was unparseable JSON or a missing/unresolvable field, and that the package likely needs to
be re-fetched or the repository re-checked out (an invalid manifest almost always indicates a
corrupted or partial download rather than a real content problem, since `package-manifest.json`
and `skills/index.json` are both frozen, versioned files in this repository).

**Escalation:** Always requires human intervention. A malformed manifest is not something a
runtime can repair — it can only stop trying to use it and say which file is broken.

### 3. Broken Workflow

**Detection:** The Workflow Loader reads the selected `workflows/<id>/workflow.json`. A workflow
is "broken" when its `execution_order` references a skill not in `skills_involved` (or not
loadable at all, overlapping with condition 1), when `execution_order` step numbering is
non-sequential or contains a cycle, when a step's `produces` entry names an artifact that isn't
in `generated_artifacts`, or when the file otherwise fails the structural shape every
`workflow.json` in this repository shares (per `architecture/workflow-map.md`).

**Recovery:** The Workflow Loader should halt before handing an execution order to the
Orchestrator — the Orchestrator's `WORKFLOW.md` step 3 ("Plan") assumes a well-formed
`execution_order` it can instantiate directly into a `workflow-plan`, and it is not specified to
independently re-validate or repair workflow structure. No automatic recovery is specified,
since a broken workflow definition is a package-integrity problem, structurally identical in kind
to condition 2 but scoped to a workflow file rather than a manifest.

**User Message:** Plain-language statement naming the broken workflow file and the specific
structural problem found (e.g. "step 4 assigns skill `ux-writer`, which is not listed in this
workflow's `skills_involved`"), with a pointer to re-verifying the package installation matches
this repository's shipped `workflows/` directory unmodified.

**Escalation:** Always requires human intervention. Since `workflows/` is a frozen, governed
directory this phase is barred from editing (per this phase's non-negotiables), a broken workflow
in practice indicates a corrupted install rather than a legitimate in-repo defect, and the fix is
always outside the runtime's own authority to make.

### 4. Missing Artifact

**Detection:** The Artifact Manager, when a skill's `task-assignment` names an upstream artifact
it depends on, checks that artifact exists in the workspace and carries the required envelope
fields before allowing the assigned skill to proceed — this is the runtime-side mechanization of
`skills/orchestrator/WORKFLOW.md` step 5.1's envelope validation.

**Recovery and Escalation:** This condition's resolution path is already fully specified in
[`docs/troubleshooting/README.md`](../docs/troubleshooting/README.md)'s "Broken Artifact Chain"
entry, which this document defers to rather than duplicating: the consuming skill must not
silently patch or work around the missing/invalid artifact (this would violate
`PROJECT_CONSTITUTION.md` Principles 1 and 6); it raises the conflict to the Orchestrator, which
follows `WORKFLOW.md` step 7 (accept / reject / escalate to human), with `project-lifecycle-manager`
always recording a `decision-record-<n>` regardless of outcome. The runtime-specific addition
here is only that the **Artifact Manager** is the component specified to perform the initial
detection (the schema/envelope check) before the conflict is ever handed to the Orchestrator —
everything after detection is the process `docs/troubleshooting/README.md` already documents.

**User Message:** Plain-language statement naming the missing/invalid artifact, the skill that
needed it, and that the conflict has been raised to the orchestrator for resolution per
`WORKFLOW.md` step 7 — with the understanding that automatic resolution (re-assignment) may
follow without further input, but repeated failure or a scope/cost-changing conflict will surface
to the human per `DECISION_RULES.md`.

### 5. Approval Failure

**Detection:** The Approval Manager, at a human approval gate (per `WORKFLOW.md` step 6, gating
at minimum after `prd`, after `ux-decision-record`, and after `ui-specification` —
`PROJECT_CONSTITUTION.md` Principle 3), does not receive a resolvable response from the human:
no response at all within whatever session/timeout window the host application defines, an
ambiguous response the Approval Manager cannot map to approve/reject/request-changes, or a
detected inconsistency where an artifact's `status` field claims `approved` but no matching entry
exists in `approval-log` (the exact failure mode `docs/troubleshooting/README.md`'s "Approval
Gate Skipped" entry describes from the user-facing side).

**Recovery:** The Approval Manager must hold all downstream assignment for steps depending on the
gated artifact, exactly as `WORKFLOW.md` step 6.2 requires — this is not optional or
time-boxed away. On rejection or requested changes it triggers `WORKFLOW.md` step 6.4
(re-assign the producing skill with feedback). On a detected `status`/`approval-log` mismatch, it
must treat the artifact as **not actually approved** regardless of its `status` field (per
`docs/troubleshooting/README.md`) and route it back through step 6 for a real approval. There is
no automatic-approval fallback under any condition — this is the one failure mode in this
document where "proceed anyway" is never a permitted recovery, per `PROJECT_CONSTITUTION.md`
Principle 3's non-negotiable framing ("it may not commit a project to a direction without a
human confirming it").

**User Message:** Plain-language statement of which artifact is awaiting approval, how long it
has been pending, and — for a detected mismatch — that an artifact appeared approved without a
recorded approval event and is being treated as unapproved pending real review.

**Escalation:** Always requires human intervention by definition — there is no path through an
approval gate that does not terminate in a human decision. `DECISION_RULES.md`'s additional rule
(a human rejecting the same artifact at a gate more than once for the same reason escalates to a
broader conversation rather than a third automated re-assignment loop) applies here too.

### 6. Workspace Corruption

**Detection:** The Workspace Generator or Output Writer, before writing an artifact into
`projects/<product-name>/` (per [`workspace-generator.md`](./workspace-generator.md)'s folder
layout), checks that the target folder structure matches what it expects to have created —
detecting corruption when an expected folder (e.g. `product/`, `reviews/`) is missing, contains a
file where a folder should be, an artifact pair is only half-present (`.md` without matching
`.json` or vice versa, violating `PROJECT_CONSTITUTION.md` Principle 1), or a folder was
externally modified in a way that breaks the numbering/pairing rules a producing skill's
`ARTIFACT_RULES.md` specifies (for example `decisions/` containing a `decision-record-2` with no
`decision-record-1`, breaking `project-lifecycle-manager`'s sequential-numbering rule).

**Recovery:** The Workspace Generator should not attempt to silently repair or delete
inconsistent workspace content — doing so risks destroying a human's own edits or genuine
artifact history. It should instead halt the write that triggered detection and report the
specific inconsistency found. Where the corruption is narrow (e.g. one folder missing, the rest
intact), it is specified to be safe to regenerate only the missing structural piece
(re-creating an empty expected folder) without touching any existing artifact content; where the
corruption affects artifact content itself (a broken pairing, a numbering gap), no automatic
repair is specified — this is treated the same as condition 4 (Missing Artifact) once it affects
a specific artifact, and should raise the same Orchestrator conflict path.

**User Message:** Plain-language statement of what was expected in the workspace versus what was
found, and whether the runtime was able to safely regenerate the missing structure or needs the
human to reconcile the workspace by hand before continuing.

**Escalation:** Structural-only corruption (an empty expected folder missing) can be
auto-recovered without escalation. Any corruption touching actual artifact content requires
human intervention, following the same conflict/decision-record path as Missing Artifact.

### 7. Unknown Project Type

**Detection:** `project-intake`'s `OUTPUT_SCHEMA.json` (`skills/project-intake/OUTPUT_SCHEMA.json`)
defines `project_type` as an enum of nine values: the eight canonical types (`idea`, `prd`,
`existing_product`, `existing_design_system`, `feature_request`, `redesign`,
`design_system_only`, `prompt_engineering_request`) plus a ninth, `unknown` — confirmed directly
in that schema file. The Workflow Loader detects this condition when it receives a
`project-context` artifact whose `project_type` is `unknown`, since no `workflows/<id>/
workflow.json` declares `"unknown"` in its `trigger_project_types` (each of the eleven workflows
maps to one or more of the eight canonical types only) — there is structurally no workflow to
select.

**Recovery:** The Workflow Loader must not guess a workflow or default to the most common one —
doing so would mean the Orchestrator sequencing skills against a classification `project-intake`
itself flagged as unresolved, which the pipeline has no basis for correcting downstream. Instead
it should halt Workflow Selection and route back to `project-intake`'s own escalation path: the
`project-intake` skill's `OUTPUT_SCHEMA.json` also requires an `open_questions` field precisely
for cases like this, so the specified recovery is presenting those open questions to the human and
re-running classification once they answer, rather than the runtime inventing a resolution
`project-intake` did not reach.

**User Message:** Plain-language statement that the project could not be classified into one of
the eight supported project types, together with whatever `open_questions` `project-intake`
recorded, so the human can supply the missing information needed to classify it.

**Escalation:** Always requires human intervention. `unknown` exists in the schema precisely to
represent "the system could not determine this without more information," so by definition no
automatic recovery is possible.

### 8. Unsupported AI Tool

**Detection:** The Runtime Adapter, at session start, checks the identity of the host AI tool
against `package-manifest.json`'s `compatible_agents` list (`claude`, `chatgpt`, `gemini`,
`qwen`, `local-models`, `cursor`) and, for a specific skill being loaded, against that skill's own
`skill-manifest.json` `compatible_agents` array (per the pattern shown in
`skills/orchestrator/skill-manifest.json`). A host tool absent from the package-level list, or a
skill whose own `compatible_agents` array excludes the current host even though the package
overall supports it, triggers this condition.

**Recovery:** No automatic recovery is specified — this is a compatibility boundary the runtime
cannot code around, since it reflects real differences in how a host tool loads files, accepts
prompts, and stores output (per `runtime/architecture.md`'s framing of what a Runtime Adapter
does). If only a specific skill is incompatible while the host tool is otherwise package-level
supported, the Runtime Adapter should still load every other compatible skill and report the one
exception, rather than refusing the entire session.

**User Message:** Plain-language statement naming the host tool, whether the incompatibility is
package-wide or scoped to one skill, and a pointer to the matching guide in
`docs/installation/` for a tool that is supported (`claude-code.md`, `chatgpt.md`, `gemini.md`,
`qwen.md`, `local-models.md`, `cursor.md`), or to `docs/installation/README.md` for the full list.

**Escalation:** Always requires human intervention — either switching to a supported host tool or
proceeding manually outside the runtime layer for the unsupported skill, since compatibility is a
declared, static property of the package and cannot be negotiated at runtime.

## Cross-Cutting Note on Escalation

Every one of the eight conditions above ultimately requires human intervention in the general
case; several (Missing Artifact, Workspace Corruption when content is affected) route through the
Orchestrator's existing conflict-resolution machinery (`WORKFLOW.md` step 7,
`DECISION_RULES.md`) rather than defining a parallel escalation path, so that every conflict —
whether detected by a runtime component or by a skill during normal operation — is recorded the
same way, as a `decision-record-<n>`, per `PROJECT_CONSTITUTION.md` Principle 6 ("No AI-Generated
Decisions Without Context"). None of the eight conditions is specified to have a "proceed
silently and hope it resolves itself" path; every recovery strategy above either halts, asks, or
performs a narrowly-scoped structural repair that does not touch governed artifact content.
