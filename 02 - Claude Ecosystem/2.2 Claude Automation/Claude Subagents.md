---
author: Faizan Khan
ecosystem: "Claude Ecosystem"
category: "Claude Automation"
importance: "Good to Have"
tags:
  - ai-architecture
  - multi-agent
  - claude-code
---

# Claude Subagents

> [!abstract]
> Claude Subagents are named, scoped agent definitions that `[[Claude Code]]` spawns as isolated child
> loops, each with its own system prompt, tool allow-list, and — crucially — its own context window.
> They are the Anthropic implementation of `[[Specialist Subagents]]`: delegate a bounded task to a
> fresh context so the parent's window stays clean and the work runs against a purpose-built persona.

## Architectural Core
A subagent is a Markdown file (`.claude/agents/<name>.md`) with YAML frontmatter declaring `name`,
`description`, allowed `tools`, and an optional `model`, followed by the system prompt as the body. When
the orchestrator delegates (auto-selected by `description`, or explicitly invoked), the harness opens a
**separate context window**, runs the child `[[ReAct Loop]]` to completion, and returns only the final
summary to the parent. This context isolation is the whole point: a noisy search-and-read task consumes
the *child's* tokens, and the parent receives a distilled result — a `[[Context Compaction]]` strategy
by architecture rather than summarization.

This makes subagents the unit of `[[Hierarchical Task Decomposition]]` inside Claude Code, enabling
`[[Multi-Agent Coordinator]]` and `[[Reviewer & Implementer Split]]` topologies where a lead agent fans
work out and integrates results.

## Implementation & Orchestration
Define role-scoped agents and let the coordinator route to them:

```markdown
---
name: security-auditor
description: Reviews diffs for injection, secrets, authz flaws. Use PROACTIVELY on PRs.
tools: Read, Grep, Glob
model: opus
---
You are a security reviewer. Enumerate concrete vulnerabilities with file:line evidence...
```

Restricting `tools` per subagent implements `[[Tool Permission Boundaries]]` — the reviewer above cannot
write or run shell. Subagents compose with `[[Claude Skills]]`, `[[Claude Slash Commands]]`, and
`[[Claude MCP Servers]]`, and pair naturally with `[[Git Worktrees for Parallel Agents]]` so parallel
implementers never collide.

> [!important]
> The real lever is *context economy at scale*: N subagents give you N independent windows, so total
> effective working memory grows with your agent roster instead of being capped by one window. This is
> what makes deep `[[Reflection & Reflexion]]` and broad fan-out searches affordable without exhausting
> `[[Context Window Budgeting]]`.

## Design Trade-offs
- **Isolation vs. shared state**: children can't see each other's context — coordination cost moves to the parent's integration step.
- **Latency**: spawning child loops is serial unless explicitly parallelized; deep hierarchies compound wall-clock time.
- **Token accounting**: each subagent re-pays for its own system prompt and tool schemas.
- **Routing ambiguity**: overlapping `description`s cause mis-delegation; keep roles crisp and non-overlapping.

## References
- [Claude Code subagents](https://code.claude.com/docs/en/sub-agents)
- [Anthropic: building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Claude Code overview](https://code.claude.com/docs/en/overview)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
