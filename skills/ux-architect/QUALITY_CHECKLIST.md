# Quality Checklist — ux-architect

Self-applied before emitting `ux-decision-record`.

## Completeness

- [ ] Every `prd` feature/user story maps to a `user_flows` entry, or its exclusion is explicitly
      justified.
- [ ] `information_architecture` covers every object/content type implied by the `prd`.
- [ ] `navigation` specifies primary nav, and secondary/tertiary nav wherever the screen count or
      IA depth requires it.
- [ ] `screen_inventory` includes every screen referenced in `user_flows` and `navigation` — no
      omissions.
- [ ] `ux_rules` addresses error handling, empty states, loading states, and validation timing for
      every flow where applicable.

## Consistency

- [ ] No orphan screens (a `screen_inventory` entry with no owning flow).
- [ ] No dangling references (a flow step or nav element pointing to a screen id absent from
      `screen_inventory`).
- [ ] No orphan IA nodes (an IA node with no serving screen).
- [ ] Screen `id`s are unique and stable (no duplicates, no reused ids across different screens).

## Traceability

- [ ] Every flow states which `prd` requirement(s) and/or `ux-research-package` finding(s) it
      serves.
- [ ] Every deviation from `design-intelligence-report` pattern guidance (when supplied) is
      justified in-record.
- [ ] Any inference beyond what's explicit in the `prd` is flagged as such in the relevant flow's
      rationale (per the "minor, low-risk gap-filling" allowance in `DECISION_RULES.md`).

## Scope Discipline

- [ ] No visual/styling content (color, typography, spacing, component choice) appears anywhere in
      the record.
- [ ] No product-scope or prioritization decisions were made — only structured what the `prd`
      already scoped.
- [ ] No new research claims were invented — everything traced to `ux-research-package` or flagged
      as an assumption.

## Format

- [ ] `.md` and `.json` projections contain identical content.
- [ ] `.json` validates against `OUTPUT_SCHEMA.json`.
- [ ] All required tracking fields present: `artifact_type`, `skill`, `version`, `project_id`,
      `created_at`, `status`.
- [ ] No placeholder language anywhere in either projection.
