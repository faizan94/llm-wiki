---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Local & Open Coding Tools"
importance: "Less Important"
tags:
  - ai-architecture
  - local-coding
  - agent-patterns
---

# OpenCode

> [!abstract]
> OpenCode is a terminal-first, open-source coding agent built as a client/server architecture: a headless agent server exposes an API, and clients (a TUI, IDE plugins, or scripts) drive it. This decoupling makes it provider-agnostic and remotely attachable — the same running session can be resumed from a laptop TUI or a mobile client — positioning it as an infrastructure-grade sibling to `[[Aider]]` and `[[Cline]]`.

## Architectural Core
The distinguishing move is the **client/server split**. The server owns the agent loop, tool execution, and session state; clients are thin front-ends over its HTTP/SSE API. Sessions are first-class, persisted server-side, so a run can be detached and reattached — a natural `[[Checkpoint, Rollback & Resume|resume]]` boundary and a fit for `[[Long-Running Agent Environments]]`. Internally each session runs the standard `[[ReAct Loop]]` with file-edit and shell tools, and it supports parallel sub-agents for task decomposition (`[[Hierarchical Task Decomposition]]`).

Context is gathered from on-demand file reads and workspace scanning; edits are applied and committed to git, keeping history as the durable record per `[[Git-as-Memory]]` and `[[Git-Integrated Coding Agents]]`. The server boundary also cleanly isolates execution, complementing a `[[Code Execution Sandboxes|sandbox]]`.

## Implementation & Orchestration
OpenCode is deliberately non-opinionated on models: any `[[OpenAI-Compatible Local Endpoints|OpenAI-compatible endpoint]]` — `[[Ollama]]`, `[[vLLM]]`, LM Studio, or hosted — works, and per-agent model assignment enables `[[Local Model Routing]]`. Tools extend over the `[[Model Context Protocol]]`.

```json
// opencode.json — local provider + per-agent models
{
  "provider": { "ollama": { "options": { "baseURL": "http://localhost:11434/v1" } } },
  "agent": {
    "build": { "model": "ollama/qwen2.5-coder:32b" },
    "plan":  { "model": "ollama/deepseek-r1", "tools": { "write": false } }
  }
}
```

Project conventions load from an `AGENTS.md` file, its `[[Repository Instructions]]` surface. The headless server makes it scriptable for `[[CI-CD Agent Workflows|CI]]` and `[[Headless CLI Agents|headless]]` use.

> [!tip]
> The server-owns-state design is what unlocks durable, movable agent sessions: because the loop and context live behind an API rather than in a terminal process, an architect can run long autonomous jobs on a remote box, attach thin clients for oversight, and treat coding agents as a managed service instead of an ephemeral shell.

## Design Trade-offs
- **Flexibility vs. moving target:** rapid, sometimes breaking iteration; pin versions in automation.
- **Operational surface:** a server to run and secure is more setup than a single-binary `[[Aider]]` invocation.
- **Ecosystem depth:** fewer turnkey IDE affordances than `[[Cline]]` / `[[Kilo Code]]`; strongest in the terminal.
- **Local-model reliability:** complex multi-file edits still bounded by backend model quality.

## References
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)
- [AGENTS.md standard](https://agents.md/)
- [Ollama API](https://docs.ollama.com/api/introduction)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
