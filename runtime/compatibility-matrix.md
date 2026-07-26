# Runtime Compatibility Matrix

**This is a specification document. No runtime code exists yet; nothing here is executable.**
It records, tool by tool, how well the AI Product Team Skills System's plain-text skill/workflow
files (`skills/`, `workflows/`, `artifacts/registry/`, `architecture/`, `PROJECT_CONSTITUTION.md`)
can currently be loaded into and driven by a given AI tool or agent framework — based on that
tool's real, documented capabilities as of this writing (2026-07-26). Nothing here describes new
code; it describes how well *existing* tools cooperate with *existing* repository content.

## How to Read This Table

- **Status** reflects what is true today, not what could theoretically be built.
  - **Supported** — a real, working installation guide exists in `docs/installation/`, and the
    tool's own file/context mechanism has been verified to load the skill contracts and run a
    workflow to completion (manually, by a human operator following the guide — there is no
    automation).
  - **Partially Supported** — the tool can load and use some of the system (e.g. a single skill,
    or read-only reference), but cannot complete the full pipeline described in
    `runtime/architecture.md` end to end.
  - **Planned** — technically plausible given the tool's architecture, and of clear interest, but
    no guide, adapter notes, or worked example exist in this repository yet.
  - **Experimental** — a path exists in principle and someone could attempt it today, but it is
    unproven, undocumented, and likely to require nontrivial custom glue outside this repo's
    scope.
  - **Not Supported** — the tool's mechanism for accepting external context is incompatible with
    how this system's files are structured and consumed (e.g. no persistent multi-file context,
    no way to reference `skills/index.json` alongside individual skill contracts).
- **Reasoning** is grounded in the tool's real file/context-loading mechanism, whether it can
  execute a multi-step agentic workflow (as opposed to one-shot text generation), and whether it
  has filesystem or tool-execution access — not in aspiration.
- **Install Guide** links to a real file under `docs/installation/` when one exists; otherwise
  "None yet."

This matrix is a companion to `runtime/architecture.md` (the pipeline every "Supported" tool must
be able to traverse, at least manually) and to `package-manifest.json`'s `compatible_agents` list,
which already names six of the tools below (`claude`, `chatgpt`, `gemini`, `qwen`, `local-models`,
`cursor`). Nothing here contradicts that list; it extends it with tools `package-manifest.json`
does not yet enumerate.

## Matrix

| Tool | Status | Reasoning | Install Guide |
|---|---|---|---|
| Claude Code | Supported | Runs as a CLI/IDE agent with real filesystem access and multi-step tool execution inside the repo itself. It can open `skills/orchestrator/SKILL.md`, follow cross-references into other skill contracts, and execute a workflow's steps interactively over multiple turns — the closest existing match to the pipeline in `runtime/architecture.md`. A working, human-followable guide already exists and has been the primary tool this system was authored against. | [docs/installation/claude-code.md](../docs/installation/claude-code.md) |
| Cursor | Supported | An IDE-embedded agent with workspace file access and its own persistent-instructions mechanism (`.cursor/rules`), similar in shape to Claude Code's project-context model. It can read skill files directly from disk and reference them across a session. A documented, working guide exists. | [docs/installation/cursor.md](../docs/installation/cursor.md) |
| ChatGPT (Projects / Custom GPTs) | Supported | Projects and Custom GPTs accept uploaded files as persistent context and can be given custom instructions pointing at the orchestrator skill, but ChatGPT has no filesystem access to this repo and no ability to execute multi-step tool calls against local files — a human must upload the relevant skill files and manually carry artifacts between turns. This is real, working, and documented, but it is manual copy/paste-and-upload, not an agent walking the repo. | [docs/installation/chatgpt.md](../docs/installation/chatgpt.md) |
| Gemini (CLI / file upload / Gems) | Supported | Gemini accepts attached files and a Gem's custom instructions can point at skill content, letting a user manually feed skill contracts and carry artifacts between turns, the same manual pattern as ChatGPT. A working, documented guide exists. | [docs/installation/gemini.md](../docs/installation/gemini.md) |
| Qwen (chat / API) | Supported | Skill files are plain Markdown/JSON, so they upload or paste into a Qwen chat, or get fed via API/local tooling, the same manual-context pattern as ChatGPT and Gemini. A working, documented guide exists, though — like the other chat-only tools — there is no automated multi-step execution. | [docs/installation/qwen.md](../docs/installation/qwen.md) |
| Local models (Ollama, LM Studio, vLLM, etc.) | Supported | Any locally hosted model with a chat UI or API accepts the skill files as context, sized to that model's context window; smaller local models may need the single-skill installation method rather than the full 10-skill set to fit. Documented and working, with the caveat that fidelity depends heavily on the specific model's capability and context length. | [docs/installation/local-models.md](../docs/installation/local-models.md) |
| Claude Desktop | Partially Supported | Claude Desktop is fundamentally the same conversational surface as Claude.ai, with project-level file attachments similar in kind to ChatGPT Projects — a user can attach skill files to a Project and reference them across a conversation. It does not have this repo's filesystem access or the multi-step local tool execution that Claude Code has, so it sits below Claude Code in capability. No dedicated guide exists in `docs/installation/` (the closest analog, `chatgpt.md`, documents the same manual-upload pattern that would apply here), so it is marked Partially Supported rather than Supported until a guide is written and verified. | None yet |
| OpenAI Agents SDK | Planned | A code-first agent-building framework with genuine multi-step tool execution and file/tool access once a developer wires it up. The skill files are plain, framework-agnostic Markdown/JSON and could in principle be loaded as tool context, system instructions, or few-shot material by a custom agent built on this SDK. However, this repository contains no adapter code, tool definitions, or worked example targeting the Agents SDK, so there is no concrete, reproducible path today — only a plausible one. | None yet |
| LangGraph | Planned | A graph-based orchestration framework well suited in principle to modeling this system's workflow-as-a-graph structure (`workflows/<id>/workflow.json` maps naturally to LangGraph nodes/edges), with real multi-step execution and tool access. No LangGraph adapter, node definitions, or example graph exist in this repository, so this is an architecturally promising but entirely unbuilt integration. | None yet |
| OpenHands | Experimental | A general-purpose coding/agentic framework with filesystem and shell access, which could theoretically clone this repo and drive skill files the way Claude Code does. It has not been tried against this system, has no repo-specific glue, and its design center (autonomous software engineering tasks) is a looser fit for this system's human-approval-gated, artifact-producing workflow than a purpose-built adapter would be — so any attempt today would be exploratory. | None yet |
| Codex CLI | Experimental | A terminal-based coding agent with local filesystem and shell access, structurally similar to Claude Code in that it could read skill contracts directly from disk and execute multi-turn instructions. No guide, adapter, or worked example exists for it in this repository, and its behavior against a non-code, artifact/approval-driven workflow (rather than a software-engineering task) is unverified, so it is marked Experimental rather than Planned. | None yet |
| Generic tool: any AI product with file upload + long context, no code execution | Partially Supported | A catch-all for AI chat products not individually named above (for example, other vendors' chat assistants) that accept uploaded or pasted files and hold a long context window but cannot execute multi-step tool calls or touch a filesystem. The same manual pattern documented for ChatGPT, Gemini, and Qwen generalizes to this class of tool, per `docs/installation/README.md`'s own note that "if your tool isn't listed and it accepts pasted or uploaded text as context, the ChatGPT or Gemini guide's manual copy/paste approach will generalize to it." It is Partially Supported rather than Supported because no dedicated guide has been written or verified for any specific product in this class. | None yet (generalize from [docs/installation/chatgpt.md](../docs/installation/chatgpt.md) or [docs/installation/gemini.md](../docs/installation/gemini.md), per [docs/installation/README.md](../docs/installation/README.md)) |

## Notes

- This table is a point-in-time assessment of tool capability as it relates to this repository's
  content, not an evaluation of the tools' general quality or ambition.
- "Supported" never means automated. Even for Claude Code and Cursor, the pipeline in
  `runtime/architecture.md` is executed by the AI tool interpreting plain-text instructions inside
  a human-supervised session — there is no runtime engine, scheduler, or package manager behind
  any of this (see `runtime/future-cli.md` for what a real automation layer would need to look
  like, if one were ever built).
- Moving a "Planned" or "Experimental" row to "Supported" would require, at minimum: a working
  adapter or configuration example checked into this repository, and a guide under
  `docs/installation/` documenting it end to end — consistent with how the six currently
  "Supported" tools qualified.
- This matrix should be revisited whenever `package-manifest.json`'s `compatible_agents` list
  changes, or whenever a new guide is added under `docs/installation/`.
