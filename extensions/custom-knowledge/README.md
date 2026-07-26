# Custom Knowledge

## Purpose

A sanctioned place for contributors to add knowledge packs beyond the 8 categories already
scaffolded in `knowledge/` (design-systems, ui-libraries, ux-patterns, accessibility, platforms,
technology, industries, product-management), without modifying the core knowledge folders.

## How Contributors Add Extensions

1. Create a folder here named after the new knowledge category or pack (see Naming Convention
   below).
2. Content should be reference material consumable by any skill that needs grounding —
   particularly `design-intelligence-analyzer` (foundation-creation mode),
   `technology-advisor`, and `ux-researcher` — not instructions to a specific skill.
3. If the pack is a new instance within an existing core category (e.g. a new UI library, a new
   platform), prefer proposing it for `knowledge/ui-libraries/` or `knowledge/platforms/`
   directly rather than as an extension — extensions are for genuinely new categories or
   contributor-maintained packs not yet accepted into core.
4. Open a proposal per `PROJECT_CONSTITUTION.md` principle 8 before a core skill's
   `DECISION_RULES.md`/`THINKING_FRAMEWORK.md` is updated to reference it by default.

## Rules

- A custom knowledge pack must be factual reference material, not a disguised skill or workflow
  (no imperative "you must..." instructions aimed at an AI role — that belongs in
  `extensions/custom-skills/` or `extensions/custom-workflows/`).
- A custom knowledge pack must cite its sources where claims are non-obvious (especially
  accessibility and legal/compliance-adjacent content) so `design-intelligence-analyzer` can
  satisfy its grounding/traceability requirement (`PROJECT_CONSTITUTION.md` principle 7).
- Core knowledge folders (`knowledge/`) are never modified to accommodate custom knowledge until
  a proposal is accepted.

## Naming Convention

`kebab-case`, matching the knowledge category or pack name. Example:
`extensions/custom-knowledge/design-system-carbon/`.
