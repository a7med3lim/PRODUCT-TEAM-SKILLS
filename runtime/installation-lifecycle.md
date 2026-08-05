# Installation Lifecycle

**This is a specification document. No runtime code exists yet; nothing here is executable.**
It describes, at a lifecycle level, the sequence of stages a user already moves through when
installing the AI Product Team Skills System per `docs/installation/`, from first finding the
repository through to a ready, orchestrator-loaded session. It does not introduce new
installation mechanics — every stage below cites the real document that already governs it. The
only thing this file adds is the connective narrative between those documents: naming and
ordering the stages that `docs/installation/README.md`, `install-full-team.md`,
`install-single-skill.md`, and the six tool guides describe individually but never lay out as one
end-to-end journey.

## Why This Document Exists

`docs/installation/README.md` states the two-step pattern ("get the repository onto your
machine," "load the relevant files into your AI tool") and links out to six tool guides and two
method guides. `examples/new-user-installation-journey/` walks one concrete path through that
material. Neither document names the stages before "get the repository" (how a user finds the
project at all) or after "load the files" (how a user confirms the load actually worked). This
document supplies that framing without altering any existing installation content.

## Stage Sequence

### 1. Discovery

The user encounters the repository before doing anything with it — via the hosted GitHub
repository (`https://github.com/a7med3lim/PRODUCT-TEAM-SKILLS`, per `package-manifest.json`'s
`repository` field), a shared link, or a recommendation from someone already using the system.
At this stage the user has not yet retrieved any files; they are evaluating whether the system
fits their need. `README.md` (repo root) is the artifact this stage resolves to — the first
document a discoverer reads, which itself points into `docs/installation/README.md` for the
installation path.

### 2. Acquisition

The user gets the repository content onto their own machine. Every tool guide's "Repository
Setup" section (e.g. `docs/installation/claude-code.md` §Repository Setup) documents the same two
options, described as identical across all six tools:

- **Clone:** `git clone <repository-url>` — the path assumed by tools with native file-system
  access (Claude Code, Cursor, local models pointed at a folder).
- **ZIP download:** downloading and extracting a ZIP of the repository — the path for users
  without `git`, or those who will upload/paste individual files into a browser-based tool
  (ChatGPT, Gemini, Qwen).

Both are real, already-documented options; this stage does not favor one — the choice is
resolved by which tool the user picks in Stage 4, not by this stage itself.

### 3. Installation Method Selection

Before loading anything into an AI tool, the user (or the guide they're following) decides
between two installation methods, independent of which tool they'll use:

- **Full Team** (`docs/installation/install-full-team.md`) — the default. Loads all 17 skills
  per `skills/index.json`'s `default_team` list, entry point `skills/orchestrator/SKILL.md`.
  Required for `orchestrator` to sequence any of the 11 workflows in `workflows/`.
- **Single Skill** (`docs/installation/install-single-skill.md`) — the advanced path. Loads
  exactly one skill's `SKILL.md` plus its `INPUT_CONTRACT.md`/`INPUT_SCHEMA.json`/
  `OUTPUT_CONTRACT.md`/`OUTPUT_SCHEMA.json`, with the user supplying that skill's inputs and
  approvals manually — no `orchestrator`, no automatic approval-gate handling per
  `PROJECT_CONSTITUTION.md` Principle 3.

`docs/installation/README.md`'s "Installation Methods" table is the canonical decision point;
`docs/skills-system/how-users-install-skills.md` documents the same choice as the "hybrid
distribution model." Both installation methods proceed to Stage 4 identically — the method
choice determines *which file* gets pointed at in Stage 5 (`skills/orchestrator/SKILL.md` for
Full Team, or a specific `skills/<name>/SKILL.md` for Single Skill), not how the tool is loaded.

### 4. Tool Selection

The user picks which of the six supported AI tools they will run the system in, per
`docs/installation/README.md`'s "Tool Guides" table and `package-manifest.json`'s
`compatible_agents` list:

| Tool | Guide |
|---|---|
| Claude Code | `docs/installation/claude-code.md` |
| Cursor | `docs/installation/cursor.md` |
| ChatGPT | `docs/installation/chatgpt.md` |
| Gemini | `docs/installation/gemini.md` |
| Qwen | `docs/installation/qwen.md` |
| Local models (Ollama, LM Studio, vLLM, etc.) | `docs/installation/local-models.md` |

The underlying repository content is identical regardless of tool choice; only the mechanism for
getting `skills/orchestrator/SKILL.md` (or a single skill's `SKILL.md`) in front of the model
differs, per `docs/installation/README.md`'s "Which tool guide should I use?" section.

### 5. Loading

Tool-specific mechanics, fully governed by the chosen tool's guide — this stage is where the two
decisions from Stages 3 and 4 combine into one concrete action:

- **Claude Code** (`docs/installation/claude-code.md`): open the repository folder as the working
  directory, then either tell Claude Code directly to read `skills/orchestrator/SKILL.md` and
  `skills/orchestrator/WORKFLOW.md` and act as orchestrator (the "lightweight approach"), or add
  a `CLAUDE.md` pointer at the repo root so every session in the project picks up the role
  automatically (the "CLAUDE.md pointer approach").
- **Cursor**: analogous workspace-open plus `.cursor/rules` pointer mechanism, per
  `docs/installation/cursor.md`.
- **ChatGPT, Gemini, Qwen**: upload or paste skill files into a Project, Custom GPT, Gem, or
  conversation, per each tool's respective guide — these tools' guides also cover which of the
  other 9 skills' `SKILL.md` files to keep ready to paste in as a Full Team install reaches each
  pipeline stage, per `install-full-team.md` step 3.
- **Local models**: load skill files into the model's context window through a local chat UI or
  API, sized to that model's context limit, per `docs/installation/local-models.md`.

For Single Skill installs, the pointer target is that skill's own `SKILL.md` (e.g.
`skills/ui-designer/SKILL.md`) instead of `skills/orchestrator/SKILL.md`, plus that skill's
`INPUT_CONTRACT.md`/`OUTPUT_CONTRACT.md`, per `install-single-skill.md` steps 3–4.

### 6. Verification

The user confirms the load actually worked before trusting the tool with a real project. None of
the existing installation guides name this as a distinct stage, but each implies the same check:
ask the loaded tool to demonstrate it read the entry-point file. For a Full Team install, this
means asking the orchestrator to confirm it has read `skills/orchestrator/SKILL.md` — e.g.
prompting "What is your role, and which file did you read to take it on?" and expecting an answer
that names the AI Product Director role and cites `skills/orchestrator/SKILL.md` (and, if asked,
`skills/orchestrator/WORKFLOW.md`). `install-full-team.md` step 4 points to this same moment
obliquely by directing the user straight to `docs/quick-start/01-first-project.md` — starting the
first project *is* the verification, since `project-intake` classifying the request and
`orchestrator` producing a `workflow-plan` cannot happen unless the preceding load succeeded. For
a Single Skill install, verification is the loaded skill correctly stating its own name and
declared `inputs` (per that skill's `skill-manifest.json`) when asked what it needs to proceed.

### 7. Ready State

The AI tool now holds a loaded orchestrator (or a single loaded skill) and the user can run their
first real workflow. `docs/quick-start/01-first-project.md` documents exactly what this looks
like for the Full Team + `new-product` workflow path: the user states a raw product idea,
`orchestrator` invokes `project-intake`, and the pipeline is underway. This is the terminal state
of the installation lifecycle and the entry point of the execution lifecycle described in
`runtime/execution-lifecycle.md`.

## Lifecycle Diagram

```mermaid
flowchart TD
    A["1. Discovery<br/>README.md / GitHub repo"] --> B["2. Acquisition<br/>git clone or ZIP download"]
    B --> C{"3. Installation Method<br/>Selection"}
    C -->|Full Team, default| D1["install-full-team.md<br/>entry: skills/orchestrator/SKILL.md"]
    C -->|Single Skill, advanced| D2["install-single-skill.md<br/>entry: skills/&lt;name&gt;/SKILL.md"]
    D1 --> E{"4. Tool Selection"}
    D2 --> E
    E -->|Claude Code| F1["claude-code.md"]
    E -->|Cursor| F2["cursor.md"]
    E -->|ChatGPT| F3["chatgpt.md"]
    E -->|Gemini| F4["gemini.md"]
    E -->|Qwen| F5["qwen.md"]
    E -->|Local models| F6["local-models.md"]
    F1 --> G["5. Loading<br/>tool-specific mechanism"]
    F2 --> G
    F3 --> G
    F4 --> G
    F5 --> G
    F6 --> G
    G --> H["6. Verification<br/>tool confirms it read the entry-point SKILL.md"]
    H --> I["7. Ready State<br/>docs/quick-start/01-first-project.md"]
    I --> J["Execution Lifecycle<br/>runtime/execution-lifecycle.md"]
```

## Cross-References

- `docs/installation/README.md` — the two-step pattern and tool/method index.
- `docs/installation/install-full-team.md` / `install-single-skill.md` — the two installation
  methods (Stage 3).
- `docs/installation/claude-code.md`, `cursor.md`, `chatgpt.md`, `gemini.md`, `qwen.md`,
  `local-models.md` — the six tool guides (Stages 4–5).
- `docs/skills-system/how-users-install-skills.md` — the hybrid distribution model underlying
  Stage 3.
- `docs/skills-system/how-ai-agents-discover-skills.md` — how a loaded tool subsequently
  discovers the rest of the skill roster (relevant once Stage 7 is reached).
- `examples/new-user-installation-journey/` — a concrete worked example of Stages 1–7.
- `docs/quick-start/01-first-project.md` — Stage 7's Ready State and the handoff into
  `runtime/execution-lifecycle.md`.
- `package-manifest.json` — `repository` (Stage 1), `installation_methods` (Stage 3),
  `compatible_agents` (Stage 4).
- `skills/index.json` — `default_team` list resolved during a Full Team install.
