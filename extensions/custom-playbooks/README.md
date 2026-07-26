# Custom Playbooks

## Purpose

A sanctioned place for contributors to add industry-specific workflow guidance beyond the 8
verticals already scaffolded in `playbooks/` (startup, saas, ecommerce, fintech, healthcare,
education, gaming, pos), without modifying the core playbook folders.

## How Contributors Add Extensions

1. Create a folder here named after the new industry vertical (see Naming Convention below).
2. A playbook documents how to apply the existing `workflows/` and `skills/` to that industry —
   it does not define new skills or new artifact schemas itself. It typically covers:
   industry-specific inputs `business-analyst`/`product-manager` should expect, industry-specific
   entries relevant to `knowledge/industries` and `knowledge/accessibility`, and which `workflows/`
   are most commonly selected for that vertical.
3. If the playbook requires new domain knowledge content, add it under
   `extensions/custom-knowledge/`, not directly inside the playbook folder — playbooks reference
   knowledge, they don't duplicate it.
4. Open a proposal per `PROJECT_CONSTITUTION.md` principle 8 before the playbook is linked from
   core documentation.

## Rules

- A custom playbook must not redefine skill responsibilities or artifact contracts — it is
  guidance on top of the existing system, not a modification of it.
- A custom playbook must reference workflows and skills by their exact canonical names (see
  `artifacts/registry/` and `workflows/`).
- Core playbook folders (`playbooks/`) are never modified to accommodate a custom playbook.

## Naming Convention

`kebab-case`, matching the industry/vertical name. Example:
`extensions/custom-playbooks/logistics/`.
