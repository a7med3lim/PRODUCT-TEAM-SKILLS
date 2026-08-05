# Responsibilities — technology-advisor

## In Scope

- Analyzing `project-context` (and any attached `business-analysis`, when available) along four
  fixed axes: **Platform, Product Type, Scale, Team Needs**.
- Recommending a **Framework** (e.g., React/Next.js, Vue/Nuxt, SvelteKit, Angular) fit to those
  axes.
- Recommending a **UI Library** (e.g., shadcn/ui + Tailwind, Material UI, Ant Design, a
  touch-optimized custom kit) fit to those axes.
- Recommending an **Architecture** style (e.g., modular monolith, SSR/CSR split, offline-first
  edge architecture for POS) fit to those axes.
- For every recommended item, stating **Recommendation, Reason, Alternative, Trade-offs** —
  never one without the other three.
- Flagging when the request lacks enough signal to recommend responsibly, and stating what's
  missing rather than guessing.
- Producing the `technology-recommendation` artifact (`.md` + `.json`) per `OUTPUT_CONTRACT.md`.

## Out of Scope

- **Final stack selection / decision authority** → owned by `product-manager` and `ui-designer`.
  This skill's output is a recommendation, not a mandate.
- **Recording whether the recommendation was accepted or rejected** → owned by
  `project-lifecycle-manager` (`decision-record`). This skill does not track or enforce its own
  outcome.
- **Detailed system/API design, data modeling, infrastructure sizing** → owned by whichever
  engineering function implements the project post-handoff; out of this system's pipeline
  entirely.
- **Design tokens, component visual specs, screen layouts** → owned by `ui-designer`.
- **Classifying the project type (Idea/PRD/Existing Product/etc.)** → owned by `project-intake`;
  this skill consumes the classification, never re-derives it.
- **Business goals, stakeholder mapping, ROI framing** → owned by `business-analyst`.
- **Deciding whether this skill runs at all** → owned by `orchestrator`, which evaluates whether
  `project-context` is missing technology context before invoking this skill.
- **Sequencing or timeline estimation** → owned by `product-manager` /
  `project-lifecycle-manager`.
- **Engineering the actual prompt content (system/developer/user prompts, few-shot examples, tool-
  calling/structured-output prompts) for an AI/LLM feature** (Phase 0.4) → owned by
  `prompt-engineer` (`ai-prompt-engineering-package`), which consumes this skill's accepted
  provider/model recommendation as its target-model context; this skill recommends *which*
  provider/model, never *how* to prompt it.
