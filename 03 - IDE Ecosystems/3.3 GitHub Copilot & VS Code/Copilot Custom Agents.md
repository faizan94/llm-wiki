---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "GitHub Copilot & VS Code"
importance: "Good to Have"
tags:
  - ai-architecture
  - copilot
  - agent-patterns
---

# Copilot Custom Agents

> [!abstract]
> Copilot Custom Agents let an architect define named, role-specialized agent personas — each bundling its own instructions, tool allowlist, and model preference — that operate as focused executors inside VS Code's Agent Mode. They are Copilot's implementation of the generic `[[Custom Agents]]` pattern and the natural home for `[[Specialist Subagents]]` in a decomposed workflow.

## Architectural Core
A custom agent is a declarative bundle: a system-prompt fragment, a set of enabled tools (including `[[Model Context Protocol]]` servers), and optional model routing. At invocation, VS Code composes the agent's own instructions on top of the ambient `[[VS Code Custom Instructions]]` stack, then runs an agent loop with only the tools that agent is permitted — a concrete `[[Tool Permission Boundaries|permission boundary]]`. This makes each agent a bounded execution context: a "migrations" agent sees DB rules and DB tools; a "docs" agent sees neither. It is the editor-native substrate for a `[[Multi-Agent Coordinator]]` handing work to `[[Specialist Subagents]]`.

## Implementation & Orchestration
Agents are defined as files the editor discovers, pairing a persona with scoped `applyTo`-style guidance and reusable `[[Copilot Prompt Files]]`:

```markdown
---
name: reviewer
tools: ["search", "githubRepo"]
---
You review diffs for correctness and security only. You do not edit code.
```

Compose a `[[Reviewer & Implementer Split]]` by pairing a read-only reviewer agent with an editing implementer agent, and gate the reviewer with `[[Copilot Code Review Instructions]]`. Layer scoped `[[Copilot .instructions.md Files]]` so each agent inherits subsystem rules, and clamp all of them under `[[Copilot Organization Instructions]]`.

> [!important]
> For scaling agentic systems, per-agent tool allowlists are your primary blast-radius control: a specialist that cannot call shell or write files simply cannot cause a class of incident. Design the allowlist as a `[[Tool Permission Boundaries|boundary]]`, not a convenience, before wiring agents into `[[CI-CD Agent Workflows]]`.

## Design Trade-offs
- Specialization vs. coordination overhead: many narrow agents need an orchestrator and `[[Agent Handoff]]` protocol, adding latency and state-passing complexity.
- Tighter tool allowlists improve safety but can starve an agent mid-task, forcing escalation via `[[Human-in-the-Loop Escalation]]`.
- Prompt duplication across agents drifts unless shared rules live in `[[copilot-instructions.md]]` or `[[AGENTS.md]]`.

## References
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [Anthropic Claude Code subagents](https://code.claude.com/docs/en/sub-agents)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
