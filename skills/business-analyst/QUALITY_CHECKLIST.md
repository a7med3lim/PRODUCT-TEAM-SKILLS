# Quality Checklist — business-analyst

Self-applied by the Business Analyst before emitting `business-analysis`. All boxes must be
checkable "yes" before handoff to `orchestrator`.

## Problem analysis
- [ ] `problem_statement` is outcome/condition-based, not a restated solution.
- [ ] `root_cause_chain` has at least one reasoning step beyond the surface complaint.
- [ ] `consequence_of_inaction` is stated in business terms (cost, risk, missed opportunity).

## Business goals
- [ ] Between 2 and 6 goals listed.
- [ ] Every goal has a `metric_type`.
- [ ] Every goal is marked `primary` or `secondary`.
- [ ] No goal is actually an activity/output disguised as an outcome (e.g., "launch the app" is
      not a goal — "reduce X" or "increase Y" is).

## Stakeholders
- [ ] At least one `decision_maker` and one `user` identified, or absence explicitly justified.
- [ ] Passively-affected parties (support, ops, compliance, legal) considered, not just the
      requester and end user.
- [ ] Every stakeholder has both `interest_level` and `influence_level` set.
- [ ] Genuine conflicts of interest are captured in `stakeholder_conflicts`.

## Risks
- [ ] Every risk has `category`, `likelihood`, `impact`, and `blocking` set.
- [ ] Likelihood/impact values are differentiated across risks (not a uniform default).
- [ ] Adoption risk considered for any user-facing project.
- [ ] Any `blocking: true` risk has been flagged for escalation per DECISION_RULES.md.

## Opportunities
- [ ] Every opportunity has a `sizing` and a `rationale`.
- [ ] No opportunity duplicates a business goal verbatim.

## Solution-free check
- [ ] No field names a specific UI, feature, technology choice, or architecture as the fix.

## Completeness and honesty
- [ ] `open_questions` captures every dimension left underspecified by the input.
- [ ] No fact was invented to fill a gap that should have been flagged instead.

## Structural
- [ ] `.md` and `.json` are content-identical.
- [ ] `.json` validates against `OUTPUT_SCHEMA.json`.
- [ ] Tracking fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status`)
      are all present and correct.
