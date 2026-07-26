# Design Intelligence Report

**Project ID:** `proj-4417`
**Version:** `1.0.0`
**Status:** `draft`
**Created:** `2026-06-02T09:30:00Z`
**Mode:** `audit`
**Mode rationale:** `project_context.project_type == "Existing Design System"` — the client's CRM
dashboard has a documented internal system ("Northwind UI") supplied at intake. Per
DECISION_RULES.md, this maps deterministically to Audit.
**Confidence:** `high` — full component/token documentation was supplied as evidence.

---

## Open Questions

- `Two components ("DataTable" and "GridTable") appear to serve the same purpose with divergent APIs; insufficient evidence to determine if this is intentional or drift. Flagged for ui-designer follow-up.` — kind: `evidence-gap`

---

## Mode Payload — Audit

**Components:** Button, Input, DataTable, GridTable, Modal, Toast, Sidebar Nav — evidence:
Northwind UI component registry (supplied at intake).

**Tokens:** `color.*` (24 tokens), `space.*` (8-point scale), `type.*` (6 sizes) — evidence:
Northwind UI token JSON export.

**Variables:** `theme.light`, `theme.dark`, `brand.northwind` — evidence: Northwind UI theme
config.

**Patterns:** Filter-and-table list view, record detail drawer, bulk-action toolbar — evidence:
Northwind UI pattern library docs.

**Libraries:** Northwind UI (internal, React) — evidence: package registry reference in intake
notes.

**Maturity assessment:** Mature core (buttons, inputs, tokens are consistent and well-documented);
weaker at the pattern layer, where `DataTable` and `GridTable` show unresolved duplication.

**Consistency score:** `78`

**Gaps:**
- `DataTable`/`GridTable` duplication not resolved in documentation.
- No documented empty-state or error-state patterns despite being used inconsistently across
  screens per intake notes.
- Dark theme token coverage is partial (some components have no `theme.dark` mapping).
