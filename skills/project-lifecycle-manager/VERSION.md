# Version — project-lifecycle-manager

**Version:** 0.1.0

## Changelog

### 0.1.0 (Phase 2 — Core Skills Intelligence)

- Initial full authoring of all 18 core skill files.
- Defined the four artifacts this skill owns: `mvp-plan`, `change-request-<n>`,
  `decision-record-<n>`, `approval-log`.
- Established this skill's role as the system's persistent memory/ledger for MVP staging,
  versions, change requests, decisions, and approvals, referenced by every other skill's
  `MEMORY_RULES.md` in place of independent long-term history.
- Added `templates/` and `examples/` built around the "Changing a Checkout Screen" worked scenario:
  Create Change Request → Analyze Impact → Flag UX/UI for Rework → Create New Version.

## Semver policy

- **Major** — any breaking change to `OUTPUT_SCHEMA.json`/`INPUT_SCHEMA.json` (removed/renamed
  required field, changed enum semantics) or a change to the artifact roster this skill produces.
- **Minor** — additive, backward-compatible schema fields; new non-breaking workflow branches.
- **Patch** — prose clarifications, typo fixes, non-normative documentation changes.
