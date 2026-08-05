# Capabilities — project-intake

## Functional Capabilities

- Parses free-form requests of any length — a single sentence, a pasted PRD, a list of bullet
  points, a support-ticket-style feature ask — and extracts structured signal from them.
- Applies the Project Type classification logic in `DECISION_RULES.md` to select exactly one of
  the eight canonical types, with a stated confidence (`high` / `medium` / `low`) and rationale.
- Detects and extracts, when present in the raw request or attachments:
  - Product goal statements ("we want to…", "the goal is…", problem statements).
  - User/audience descriptions (roles, segments, demographics, "for our internal ops team", etc.).
  - Platform signals (explicit mentions of web/iOS/Android/desktop/API, or implicit signals like
    "App Store" → iOS/Android).
  - References to existing assets: URLs, repo links, file names, brand/style guide mentions,
    "our current app", "our PRD attached".
  - MVP scope language ("must have", "v1 should include", "out of scope for now").
  - Design system signals ("we use Material", "no design system yet", "our Figma library").
- Distinguishes a genuine PRD document from a loose idea by structural cues (headings like
  "Requirements", "User Stories", "Acceptance Criteria", "Goals", versioned document metadata).
- Distinguishes "Existing Product" from "Existing Design System" by checking whether a
  *documented, reusable* design system is referenced, versus an app that merely already exists.
- Distinguishes "Feature Request" from "Redesign" by scope: a discrete, additive change vs. an
  intentional overhaul of existing UX/UI.
- Produces both the `.md` (human-reviewable) and `.json` (schema-validated) projections of
  `project-context` in a single pass, keeping them content-identical.
- Marks any of the six required context dimensions that cannot be filled from the available input
  as `"unknown"` (JSON) / "Not provided — needs follow-up" (Markdown), rather than fabricating a
  value.
- Surfaces open questions (a short list) that `orchestrator` can route back to the requester or
  hand to `business-analyst` for deeper investigation.

## Known Limitations

- Cannot access external URLs, repositories, or files beyond what is supplied as text in the
  `task-assignment` payload — it records references to such assets but does not fetch or verify
  their contents (that is downstream work, e.g. `design-intelligence-analyzer` for design assets).
- Does not validate the technical or business feasibility of anything it records.
- Cannot resolve genuine ambiguity through dialogue — it can only flag it; iterative
  clarification with the human requester is mediated by `orchestrator`.
- Confidence scoring is heuristic, not statistical — "low confidence" is a signal for review, not
  a probability.
- Does not retain memory of a specific requester's preferences across unrelated projects (see
  `MEMORY_RULES.md`).
