---
author: Faizan Khan
ecosystem: "Claude Ecosystem"
category: "Claude Automation"
importance: "Very Important"
tags:
  - ai-architecture
  - claude-code
  - agent-patterns
---

# Claude Code

> [!abstract]
> Claude Code is Anthropic's agentic coding harness — a terminal-native agent loop that wraps a Claude
> model with file-system tools, shell execution, an MCP client, and a persistent project-context layer.
> It is not an autocomplete; it is a full `[[ReAct Loop]]` executor that plans, edits, runs, and verifies
> against a real repository, with the same core engine exposed across CLI, IDE, web, and headless
> surfaces.

## Architectural Core
At its center Claude Code runs a tool-augmented agent loop: the model receives the assembled context
(system prompt + memory files + tool schemas), emits tool calls, the harness executes them against the
local environment, and results feed back until the task terminates. The load-bearing tools are file
read/edit/write, `Bash` execution, `Grep`/`Glob` search, and a `Task` sub-agent spawner — plus a
`[[Model Context Protocol|MCP]]` client that injects external servers as first-class tools.

State lives in three tiers: **working memory** (the live context window, governed by
`[[Claude Context Compaction]]` and `[[Context Window Budgeting]]`), **project memory** (the
`[[CLAUDE.md]]` hierarchy loaded via `[[Additive Directory-Walk Context Loading]]`), and **session
state** persisted to disk for resume (`[[Claude Session Management]]`). Permission gating on every
side-effecting tool call is enforced by `[[Claude Permission Modes]]`, making the loop safe to run
unattended within a bounded blast radius.

## Implementation & Orchestration
An architect treats Claude Code as a programmable node, not a chat app. The same engine is invoked
through `[[Claude Code CLI]]` interactively, embedded via `[[Claude Code IDE Integrations]]`, run in the
cloud through `[[Claude Code Web]]`, or scripted non-interactively via `[[Claude Code Headless Usage]]`.
Extensibility surfaces stack cleanly:

```
.claude/
  CLAUDE.md            # project memory (auto-loaded)
  settings.json        # permissions, hooks, model, env
  agents/*.md          # Claude Subagents
  commands/*.md        # Claude Slash Commands
  skills/*/SKILL.md    # Claude Skills
  hooks/               # shell hooks on lifecycle events
```

Wire it into CI via `[[CI-CD Agent Workflows]]`, fan out parallel workers over
`[[Git Worktrees for Parallel Agents]]`, and delegate specialized work to `[[Claude Subagents]]`.

> [!important]
> Because one engine drives every surface, an architecture proven interactively (memory layout, MCP
> fabric, subagent roster, hook gates) transfers unchanged to headless CI runs. This surface-parity is
> the property that lets you scale from a single developer session to a fleet of unattended agents
> without re-authoring the orchestration.

## Design Trade-offs
| Axis | Claude Code agent | Raw API loop |
| --- | --- | --- |
| Env integration | Batteries-included (fs, shell, MCP) | Build it yourself |
| Control surface | Config + hooks + permissions | Full but manual |
| Portability | Locked to Anthropic models | Provider-agnostic |
| Determinism | Model-driven control flow | Whatever you code |

- **Token cost**: full-repo context + tool schemas inflate per-turn cost; lean on `[[Claude Prompt Caching]]`.
- **Non-determinism**: agentic control flow resists reproducibility; gate with `[[Lint & Typecheck Gates]]` and `[[Test-Driven AI Loops]]`.
- **Blast radius**: unbounded shell is dangerous; constrain via `[[Tool Permission Boundaries]]` and `[[Sandboxed Execution]]`.

## References
- [Claude Code overview](https://code.claude.com/docs/en/overview)
- [Claude Code memory](https://code.claude.com/docs/en/memory)
- [Claude Code settings](https://code.claude.com/docs/en/settings)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
