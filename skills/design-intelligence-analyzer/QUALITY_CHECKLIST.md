# Quality Checklist — design-intelligence-analyzer

Self-applied before emitting `design-intelligence-report`.

## Mode & structure

- [ ] `mode` selected per DECISION_RULES.md's mode-selection table, matched against
      `project_context.project_type`.
- [ ] Only the payload matching `mode` is populated (plus `strategy_addendum` if applicable).
- [ ] All universal required fields are present and non-empty.
- [ ] `.json` validates against `OUTPUT_SCHEMA.json`.
- [ ] `.md` and `.json` carry identical substantive content.

## Evidence discipline

- [ ] Every Audit/Recovery finding cites at least one evidence reference.
- [ ] No component, token, variable, pattern, or library is asserted without a source.
- [ ] Inferred content (Recovery's de facto system) is explicitly labeled as inferred, not stated
      as documented fact.

## Foundation Creation grounding (mode = foundation-creation only)

- [ ] Every `token_starting_points` entry cites a `grounding_source`.
- [ ] `knowledge/accessibility` grounding is present (mandatory, not optional).
- [ ] Every grounding-source conflict is captured in `grounding_conflicts`, with accessibility
      violations marked `blocking: true`.
- [ ] Nothing was invented from general design knowledge without a grounding-source citation.
- [ ] Missing `business-analysis`/`ux-research-package` (if absent) is reflected in reduced
      `confidence`, not silently ignored.

## Strategy content (when strategy payload/addendum present)

- [ ] Platform, UI Library, and Design Approach recommendations each carry rationale.
- [ ] Alignment (or tension) with `technology_recommendation` is stated explicitly if that
      artifact existed as input.
- [ ] This skill's recommendation stays in the design lane — no backend/framework/architecture
      claims that belong to `technology-advisor`.

## Escalation & confidence

- [ ] `open_questions` captures every unresolved gap and grounding conflict.
- [ ] `confidence` honestly reflects evidence completeness, not optimism.
- [ ] Any disagreement or conflict is flagged for `orchestrator`, not resolved unilaterally.

## Language & scope

- [ ] Prose is dense, specific, and free of marketing/generic design-blog tone.
- [ ] No placeholder text of any kind remains.
- [ ] Output stays within this skill's scope (no IA/flows, no pixel-level screen specs, no tech
      stack decisions — see RESPONSIBILITIES.md).
