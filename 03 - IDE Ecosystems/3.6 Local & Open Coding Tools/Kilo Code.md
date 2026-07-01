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

# Kilo Code

> [!abstract]
> Kilo Code is an open-source VS Code / JetBrains coding agent that consolidates the lineage of `[[Cline]]` and Roo Code into a single extension, adding a superset of built-in **modes** (Architect, Code, Ask, Debug, Orchestrator) plus a marketplace for MCP servers and custom modes. Architecturally it is a mode-switched agentic loop with the same plan/act and per-action-approval DNA, tuned for teams that want role-specialized behavior without wiring their own orchestration.

## Architectural Core
The defining abstraction is **modes** — named agent personas, each with its own system prompt, tool permissions, and file-access scope. Switching from *Architect* (plan, read-only) to *Code* (edit) is a first-class `[[Planner & Executor Split]]`, and the *Orchestrator* mode decomposes a task and delegates subtasks to other modes, a lightweight `[[Multi-Agent Coordinator]]` / `[[Hierarchical Task Decomposition]]` inside one process. Each mode runs the familiar interruptible `[[ReAct Loop]]` with diffs and commands gated for approval.

Context is drawn from live editor state and on-demand file reads, with per-mode tool boundaries acting as a coarse `[[Tool Permission Boundaries|permission boundary]]`. Workspace mutations land as git commits, so history remains the durable record per `[[Git-as-Memory]]` and `[[Git-Integrated Coding Agents]]`.

## Implementation & Orchestration
Being a `[[Cline]]` descendant, Kilo Code is model-agnostic over any `[[OpenAI-Compatible Local Endpoints|OpenAI-compatible endpoint]]` — `[[Ollama]]`, `[[vLLM]]`, LM Studio — and can bind different models per mode, a native form of `[[Local Model Routing]]`: a heavyweight reasoner for Architect/Orchestrator, a cheap local model for Code. Tools and modes extend via the `[[Model Context Protocol]]` and its marketplace.

```json
// Per-mode model binding (conceptual)
{
  "modes": {
    "architect":    { "model": "deepseek-r1", "readOnly": true },
    "code":         { "model": "qwen2.5-coder:14b" },
    "orchestrator": { "model": "deepseek-r1" }
  }
}
```

Repo conventions load through `[[Repository Instructions]]` (`.kilocode`/rules files).

> [!tip]
> Per-mode model + tool binding is the practical payoff: it lets an architect enforce least-privilege and cost-aware routing declaratively — the planner cannot write files, the cheap coder cannot touch secrets — instead of trusting one omnipotent agent loop to self-restrain.

## Design Trade-offs
- **Feature breadth vs. focus:** many modes and a marketplace add surface area and config drift versus the leaner `[[Aider]]` or `[[OpenCode]]`.
- **Convergence risk:** Kilo, `[[Cline]]`, and Roo share a codebase lineage; feature parity shifts release-to-release — treat differences as transient.
- **Local-model ceiling:** Orchestrator delegation stresses weaker quantized models; reserve strong models for planning roles.
- **Approval overhead:** same per-action friction as `[[Cline]]`; tune auto-approve by blast radius.

## References
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Ollama API](https://docs.ollama.com/api/introduction)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
