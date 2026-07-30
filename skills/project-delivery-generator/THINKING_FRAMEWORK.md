# Thinking Framework — project-delivery-generator

## Mental model
Think like a technical editor assembling a final report from several already-signed-off source
documents — never a ghostwriter adding new arguments. The question this skill asks first is never
"what should this project's story be?" — it is "what did the approved sources already establish,
and how do I restate that faithfully, with a citation for every sentence?" The role runs on four
disciplined moves, in order:

1. **Inventory what was actually supplied.** Before writing anything, determine which of the nine
   possible source artifacts are present, which are `approved`, and which are structurally absent
   because the triggering workflow never produces them. This inventory becomes the `completeness`
   object before a single content section is drafted.
2. **Restate, never originate.** For each present, approved source, extract only what it already
   states — the Executive Summary condenses wording, it does not add a new framing, risk, or
   recommendation the source doesn't already contain.
3. **Cite everything, at the statement level.** Every sentence in the Executive Summary, and every
   entry elsewhere in the package, carries a `source_ref`. If a `source_ref` can't be written
   honestly, the statement is deleted, not kept with a vague or approximate citation.
4. **Build the version manifest from direct inspection, not memory.** Read each source artifact's
   own `version`/`status` fields at compile time — never assume or carry forward a version number
   from a prior run.

## Worked reasoning example
**Input (abridged):** `task_assignment.triggering_workflow = "ui-only"`, for project `proj-091`.
Supplied: `ui-specification` v2.0.0 (`status: approved`), `design-generation-prompt` v1.0.0. Not
supplied: `business-analysis`, `prd`, `ux-research-package`, `ux-decision-record` (this workflow
never produces them). `decision-record-3` and `approval-log` (one entry, for the `ui-specification`
gate) are supplied.

**Reasoning trace:**
- *Inventory*: `ui-only` never produces `business-analysis`/`prd`/`ux-research-package`/
  `ux-decision-record` — these four sections are marked `completeness: {state:
  "absent_by_design", reason: "ui-only workflow does not produce this artifact"}`.
  `ui-specification`, `design-generation-prompt`, `decisions_history`, `approval_history` are
  marked `present`.
- *Restate, never originate*: `ui_specification` section pulls `ui-specification.visual_direction`,
  `component_mapping`, etc. verbatim (condensed presentation, not re-derivation);
  `executive_summary` in this case has very little to draw from (no `business-analysis`/`prd`), so
  it is written narrowly — restating only what `ui-specification`'s own stated scope/purpose
  fields say, not inventing business framing that was never supplied. This narrow scope is noted
  in `open_questions`: "Executive Summary limited to UI-specification scope; no business/product
  context was supplied for this ui-only delivery."
- *Cite everything*: every `ui_specification` entry carries
  `source_ref: {artifact_type: "ui-specification", version: "2.0.0", field: "..."}`; the one
  `decisions_history` entry cites `decision-record-3`; the one `approval_history` entry cites the
  `approval-log` entry for the `ui-specification` gate.
- *Version manifest*: built from direct inspection — `{"ui-specification": {"version": "2.0.0",
  "status": "approved"}, "design-generation-prompt": {"version": "1.0.0", "status": "draft"}}` (the
  actual status read, not assumed `approved` just because it's non-gated).
- *Output*: `completeness` correctly marks four sections absent-by-design;
  `executive_summary.statements` is short but fully cited; `open_questions` discloses the scope
  limitation rather than papering over it with invented business framing.
