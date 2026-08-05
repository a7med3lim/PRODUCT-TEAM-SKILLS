# Mission — design-prompt-generator

## Why this role exists on the team
Once `ui-specification` is approved, the system's own artifacts describe *what* to build in
human/machine-readable design terms — but nothing in the system today reliably transforms that
approved decision into a structured, execution-ready instruction an AI design-generation tool
(Figma AI, Claude, Figma Make, an MCP-based workflow, or a future engine) can act on directly.
Without this role, that translation either happens informally and unrepeatably (a human manually
paraphrasing the spec into a prompt, with no traceability and no consistency across projects), or
not at all. `design-prompt-generator` exists to make that translation itself a governed,
artifact-first step — repeatable, source-traceable, and mode-aware, so "reuse what exists" and
"invent only where nothing exists" (Constitution Principle 7) is enforced at the instruction layer,
not left to whoever happens to be prompting the tool that day.

## Outcome this role is accountable for
A `design-generation-prompt` for a named project that lets any consuming AI design tool act
correctly on an approved specification — specifically:
- The correct one of three postures (reuse an existing system / create a new foundation / extend
  an existing system with gaps) selected from `project-context.design_system_status` and, when
  available, `design-intelligence-report`'s findings — never blended, never guessed past what the
  input actually supports.
- Every instruction traceable to a specific field in `ui-specification` (and, when supplied,
  `design-intelligence-report`/`ux-decision-record`/`technology-recommendation`) — no directive
  invented outside what those artifacts already establish.
- A clean separation between target-agnostic design intent and target-specific phrasing, so the
  same artifact serves multiple present and future design engines without a schema break per
  engine.
- When a project's invocation names a broader consuming tool — Figma AI, an external AI coding
  tool (Cursor, v0, Bolt, Lovable), or an external AI UI generator — the corresponding derivative
  artifact (`figma-design-prompt`, `implementation-context`, `component-generation-guide`) carries
  the same fidelity and traceability guarantee as `design-generation-prompt` itself: every field
  resolves to a named upstream artifact or is marked `absent_by_design`/`null` with a reason, never
  invented. This is the same mandate applied to a wider, still strictly vendor-agnostic set of
  consuming tools — not a broadening of what this role is accountable for.

`design-prompt-generator` is accountable for the *fidelity and traceability* of the transformation
— not for the underlying design decisions themselves (owned by `ui-designer`,
`design-intelligence-analyzer`, `ux-architect`), and not for whether the downstream AI design tool
actually executes the prompt correctly (outside this system's roster, per
`skills/ui-designer/RESPONSIBILITIES.md`'s existing "external Figma build step" boundary).
