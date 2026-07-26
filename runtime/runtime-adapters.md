# Runtime Adapters

**This is a specification document. No runtime code exists yet; nothing here is executable.**
Nothing in this file, or in the `runtime/claude/`, `runtime/chatgpt/`, `runtime/cursor/`,
`runtime/gemini/`, or `runtime/shared/` folders it indexes, is a built adapter — each is a
description of how a specific AI tool's *existing, already-documented* manual installation
process (see `docs/installation/`) maps onto the conceptual "Runtime Adapter" component defined
below. No `.py`/`.js`/`.sh` file, plugin, or CLI backs any of it today.

## What a Runtime Adapter Is

Runtime Component #1 in `runtime/runtime-components.md` is the **Runtime Adapter**: the
tool-specific glue layer that sits between an AI tool (Claude Code, ChatGPT, Gemini, Cursor,
Qwen, a local model) and the rest of the runtime pipeline described in `runtime/architecture.md`.
Everything downstream of the adapter — Package Discovery, Skill Discovery, Workflow Selection,
the Orchestrator, the specialist skills, artifact production — is defined identically for every
AI tool, because it is all driven by the same tool-agnostic Markdown/JSON contracts (`skills/`,
`workflows/`, `artifacts/registry/`). What differs from tool to tool is only the mechanism by
which:

1. the AI tool gets the contract files (`skills/orchestrator/SKILL.md`, `skills/index.json`,
   `package-manifest.json`, and so on) in front of the model at all,
2. the AI tool accepts a user's request as a prompt and routes it into that loaded context, and
3. the AI tool stores whatever artifacts the skills produce.

A Runtime Adapter is the specification of those three mechanisms for one tool. It does not change
what the system does — the skills, workflows, and artifact contracts are identical everywhere —
only *how the surrounding tool gets out of the way and lets the contracts run*.

## Why Every AI Tool Needs a Different One

The system is designed to be model-agnostic (see `README.md`'s "Why This Project Exists":
"Frameworks shouldn't lock you into one vendor. This is plain Markdown and JSON — no proprietary
runtime. Any model that can read text and follow instructions can run it."). Being model-agnostic
at the level of *content* does not make the *loading mechanism* uniform — each tool exposes a
different surface for bringing outside context into a session, and `docs/installation/` already
documents that these surfaces are genuinely different:

- **Claude Code and Cursor** can read files directly from a working directory on request, and
  support a persistent pointer file (`CLAUDE.md`, `.cursor/rules`) that survives across sessions
  in that project. See `docs/installation/claude-code.md` and `docs/installation/cursor.md`.
- **ChatGPT and Gemini** have no filesystem or repository access at all. Getting skill files in
  front of the model requires a human to manually upload or paste them, per conversation or per
  Project/Custom-GPT/Gem configuration. See `docs/installation/chatgpt.md` and
  `docs/installation/gemini.md`.
- **Qwen and local models** (Ollama, LM Studio, vLLM, etc.) follow the same manual upload/paste
  pattern as ChatGPT and Gemini, further constrained by each model's context window size. See
  `docs/installation/qwen.md` and `docs/installation/local-models.md`.

Because "how do I get text in front of this model" differs this much, "how does this AI tool
discover skills," "how do prompts enter the system," and "where do outputs get stored" all need a
tool-specific answer — that answer is what each adapter document below specifies. What stays
constant across all of them — the discovery contract, the entry point, the artifact contract, and
the human-approval requirement — is factored out into `runtime/shared/README.md` rather than
repeated in each one.

## Adapter Summary

| Adapter | AI Tool(s) | One-line description | Detail doc |
|---|---|---|---|
| Claude | Claude Code, Claude.ai, Claude API | Filesystem-native adapter: the tool reads `skills/` and JSON manifests directly from a working directory; Claude Code additionally can write real files to a `projects/` workspace. | [`runtime/claude/README.md`](claude/README.md) |
| ChatGPT | ChatGPT (web, Projects, Custom GPTs) | Manual-upload adapter: skill files are copy/pasted or uploaded per conversation or per Project/Custom GPT; no filesystem or persistent workspace. | [`runtime/chatgpt/README.md`](chatgpt/README.md) |
| Cursor | Cursor | Filesystem-native adapter closely analogous to Claude Code: reads the open workspace directly and supports a `.cursor/rules` persistent pointer. | [`runtime/cursor/README.md`](cursor/README.md) |
| Gemini | Gemini (web, Gems) | Manual-upload adapter: skill files are attached to a conversation or configured as a Gem's knowledge files; no filesystem or persistent workspace. | [`runtime/gemini/README.md`](gemini/README.md) |
| Qwen | Qwen (chat, API) | Not a dedicated subfolder in this phase. Follows the same manual upload/paste pattern as ChatGPT and Gemini — see `docs/installation/qwen.md`; the ChatGPT and Gemini adapter docs generalize to it. | `docs/installation/qwen.md` |
| Local models | Ollama, LM Studio, vLLM, etc. | Not a dedicated subfolder in this phase. Manual context-loading pattern, further bounded by the local model's context window — see `docs/installation/local-models.md`; the ChatGPT and Gemini adapter docs generalize to it. | `docs/installation/local-models.md` |

Behavior shared by every adapter regardless of tool — the discovery contract, the shared entry
point, the artifact contract, and the human-approval requirement — is documented once in
[`runtime/shared/README.md`](shared/README.md) and referenced, not repeated, by each tool-specific
document above.

## Relationship to the Runtime Pipeline

In `runtime/architecture.md`'s pipeline, the Runtime Adapter is the stage immediately after the
AI Tool and immediately before Package Discovery:

```
User → AI Tool → Runtime Adapter → Package Discovery → Skill Discovery → Workflow Selection
     → Orchestrator → Skills → Artifacts → Project Workspace → Figma Hand-Off
```

Every document under `runtime/claude/`, `runtime/chatgpt/`, `runtime/cursor/`, `runtime/gemini/`,
and `runtime/shared/` specifies only that one stage, for one tool (or, for `shared/`, the parts of
that stage every tool has in common). None of them re-specify Package Discovery, Skill Discovery,
Workflow Selection, or anything downstream — those are covered once, tool-agnostically, in
`runtime/runtime-components.md` and `runtime/architecture.md`.
