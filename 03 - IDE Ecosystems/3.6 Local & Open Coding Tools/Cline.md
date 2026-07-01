---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Local & Open Coding Tools"
importance: "Good to Have"
tags:
  - ai-architecture
  - local-coding
  - agent-patterns
---

# Cline

> [!abstract]
> Cline is an open-source autonomous coding agent embedded as a VS Code extension. It runs a plan/act agentic loop directly against the editor and terminal, but gates every file write and shell command behind explicit human approval — an in-IDE agent that pairs `[[OpenHands]]`-style tool use with a hard `[[Human-in-the-Loop Escalation|human-in-the-loop]]` boundary. It is fully bring-your-own-model, making it a common front-end for local and open-weight backends.

## Architectural Core
Cline separates **Plan mode** (read-only reasoning: inspect files, draft a step list) from **Act mode** (mutating actions: edit files, run commands), a concrete `[[Planner & Executor Split]]`. Each Act step surfaces a diff or command for approval before it touches disk, so control flow is an interruptible `[[ReAct Loop]]` with a checkpoint at every side-effecting action.

Context is assembled from the live editor state — open tabs, selections, workspace tree, and terminal output — plus files the model requests via tools, rather than a precomputed symbol map like `[[Aider]]`'s repo-map. Cline snapshots the workspace at each step, enabling `[[Checkpoint, Rollback & Resume|checkpoint/rollback]]` so a bad edit run is reverted without leaning solely on git. It also indexes the codebase to answer retrieval-style queries, adjacent to lightweight `[[Codebase Knowledge Graphs]]`.

## Implementation & Orchestration
Cline speaks to any provider, prominently any `[[OpenAI-Compatible Local Endpoints|OpenAI-compatible endpoint]]` — `[[Ollama]]`, `[[vLLM]]`, LM Studio — so `[[Local Model Routing]]` can back Plan mode with a strong model and Act mode with a cheaper local one. Tools extend through the `[[Model Context Protocol]]`; Cline can even author and install new MCP servers on request.

```json
// VS Code settings.json — point Cline at a local OpenAI-compatible server
{
  "cline.apiProvider": "openai",
  "cline.openAiBaseUrl": "http://localhost:11434/v1",
  "cline.openAiModelId": "qwen2.5-coder:32b"
}
```

Project conventions load from `.clinerules` (its `[[Repository Instructions]]` surface), and workflows commit through git, aligning with `[[Git-Integrated Coding Agents]]` and `[[Git-as-Memory]]`.

> [!tip]
> Cline's per-action approval is the governance primitive that makes autonomous agents safe to run on real repos: it converts an opaque multi-step run into a reviewable sequence. For scaling, tune the friction — auto-approve read-only and formatting steps, hard-gate shell commands and package installs — so review effort tracks blast radius, not step count.

## Design Trade-offs
| Axis | Cline | Aider | OpenHands |
| --- | --- | --- | --- |
| Surface | VS Code panel | Terminal | Runtime + browser |
| Approval | Per-action | Per-edit (auto-commit) | Autonomous loop |
| Context | Editor state + on-demand | Ranked repo-map | Event stream |

- Approval friction slows fully-autonomous runs; overhead is real on long refactors — batch-approve carefully.
- Editor-driven context can miss cross-cutting dependencies a symbol map would surface; add files explicitly.
- Local-model quality caps reliability of complex multi-file edits; see `[[Kilo Code]]` (a Cline fork) and `[[OpenCode]]` for variants.

## References
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Ollama API](https://docs.ollama.com/api/introduction)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
