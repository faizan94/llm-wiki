---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Shared IDE Concepts"
importance: "Good to Have"
tags:
  - ai-architecture
  - ide-agents
  - agent-patterns
---

# Agent Mode

> [!abstract]
> Agent Mode is the IDE execution surface where an LLM stops behaving as an autocomplete oracle and becomes an autonomous actor: it plans a multi-step task, edits files across the workspace, runs terminal commands, reads diagnostics, and iterates until a goal is met. It is the in-editor implementation of the `[[ReAct Loop]]` — reason, act, observe — wired directly to the filesystem, the language server, and the shell.

## Architectural Core
At its core, Agent Mode is a controller loop bound to a tool set exposed by the editor host. The model receives an instruction plus injected context (open files, `[[Editor-State Synchronization|editor state]]`, `[[Repository Instructions]]`, `[[Workspace Indexing|index]]` retrieval hits) and emits tool calls via `[[Tool Calling & Function Calling]]`. The host executes each call — `edit_file`, `run_in_terminal`, `read_file`, `get_diagnostics` — and feeds the observation back, so control flow is a stateful cycle rather than a single completion. State lives in three tiers: the conversation transcript (working memory), the mutable workspace (durable memory), and any `[[Custom Agents|custom agent]]` definition that scopes which tools and instructions apply. Termination is goal-driven: the loop halts when diagnostics are clean, tests pass, or a `[[Human-in-the-Loop Escalation|human gate]]` intervenes.

## Implementation & Orchestration
An architect integrates Agent Mode by governing its *context surface* and its *tool boundary*. Context is shaped through `[[Repository Instructions]]`, `[[File-Pattern Instructions]]`, and `[[Prompt Files]]`; the tool boundary is extended via `[[MCP Tools Inside IDEs|MCP tools]]` so the agent can reach beyond the editor into CI, ticketing, or a `[[Codebase Knowledge Graphs|knowledge graph]]`.

```jsonc
// Conceptual agent turn
{
  "tool": "edit_file",
  "path": "src/pipeline/loader.ts",
  "rationale": "apply repo instruction: use async batch inserts",
  "then": ["run_in_terminal: npm test", "get_diagnostics"]
}
```

Wire it into a `[[Test-Driven AI Loops|test-driven loop]]`: let the agent run the suite, read failures via `[[AI Diagnostics]]`, and re-edit — a bounded self-correction cycle akin to `[[Reflection & Reflexion]]`.

> [!important]
> For scaling, Agent Mode is where per-task token cost concentrates. Every observe step re-injects file contents and diagnostics; without `[[Context Compaction]]` and index-scoped retrieval, a `[[Multi-File Refactoring]]` task can blow the `[[Context Window Budgeting|context budget]]` before it converges. Treat the tool boundary as a security perimeter — see `[[Tool Permission Boundaries]]`.

## Design Trade-offs
| Axis | Agent Mode | `[[Inline Chat]]` |
| --- | --- | --- |
| Autonomy | High (multi-step, self-correcting) | Low (single localized edit) |
| Token cost | High (loop re-injection) | Low |
| Blast radius | Whole workspace + shell | One selection |
| Review burden | Large diffs, needs gating | Trivial |

- Failure mode: unbounded loops when tests are flaky or diagnostics are noisy — cap iterations and add `[[Checkpoint, Rollback & Resume]]`.
- Operational burden: terminal access demands `[[Sandboxed Execution]]` and `[[Approval Policies]]`.

## References
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [ReAct paper](https://arxiv.org/abs/2210.03629)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
