# Workflow — project-intake

Numbered process from receiving `task-assignment` to emitting `project-context`.

1. **Receive task assignment.** `orchestrator` invokes `project-intake` with a `task-assignment`
   payload containing the raw request text and any attached materials (per
   `INPUT_CONTRACT.md`). Confirm the payload satisfies `INPUT_SCHEMA.json`; if required fields
   are absent, proceed with best-effort extraction and mark gaps (this skill does not hard-fail
   on missing optional fields).

2. **Read the full raw request.** Ingest all supplied text/attachments before extracting anything
   — do not classify from a partial read of a long PRD.

3. **Extract the six context dimensions.** Pull Product Goal, Users, Platform, Existing Assets,
   MVP Scope, and Design System Status using the signals in `CAPABILITIES.md`. For each, record
   either the extracted value or `"unknown"` plus a note on why it's unknown.

4. **Classify the Project Type.** Apply the ordered decision rules in `DECISION_RULES.md` against
   the extracted signals (presence of a PRD, presence of a shipped product, presence of a
   documented design system, scope of the ask, a design-system-only or prompt-engineering-only
   ask) to select exactly one of the eight canonical Project Types. Record a confidence level and
   one-paragraph rationale.

4a. **Derive `requested_scope`** (only if step 4 resolved `existing_product` or
    `existing_design_system`). Apply `DECISION_RULES.md`'s `requested_scope` Derivation rules
    against the same extracted signals. Record it with its own confidence/rationale; if no
    narrower-scope signal is present, record `"full_evolution"` explicitly — never omit the field
    once `project_type` is one of the two existing-system types.

5. **Internal consistency check.** Verify the chosen `project_type` does not contradict the
   extracted dimensions (e.g., "Existing Design System" requires Design System Status =
   documented; "Idea" requires no Existing Assets pointing to a shipped product). If a
   contradiction is found, re-run steps 3–4 with the contradiction explicitly reconciled, downgrade
   confidence to `low`, and add an open question.

6. **Compile open questions.** List any information gaps material enough to affect downstream
   work (e.g., platform entirely unstated, MVP scope not mentioned at all).

7. **Draft `project-context`.** Populate both the `.md` and `.json` projections with identical
   content per `OUTPUT_CONTRACT.md` / `OUTPUT_SCHEMA.json`, including the raw-request excerpt/notes
   field and required artifact metadata (`artifact_type`, `skill`, `version`, `project_id`,
   `created_at`, `status`).

8. **Self-review against `QUALITY_CHECKLIST.md`.** Confirm no placeholder language, no invented
   facts, valid JSON, and that classification confidence and rationale are present. If the
   checklist fails, return to step 3–6 and correct before proceeding — this is the internal
   review loop; it does not involve another skill.

9. **Set artifact status.** `status: "draft"` if confidence is `low` or open questions remain
   material; `status: "in_review"` otherwise, ready for `orchestrator`/human review per
   `REVIEW_CRITERIA.md`.

10. **Emit `project-context`.** Return `project-context.md` + `project-context.json` to
    `orchestrator`. Do not invoke any other skill directly (see `COLLABORATION_RULES.md`).

11. **Handle re-invocation.** If later invoked again because `orchestrator` flagged a
    `change-request` as invalidating the current context, repeat steps 1–10 against the merged
    original request + change-request content, increment the artifact's `version`, and set
    `status: "superseded"` on the prior `project-context` record (tracked by
    `project-lifecycle-manager`).
