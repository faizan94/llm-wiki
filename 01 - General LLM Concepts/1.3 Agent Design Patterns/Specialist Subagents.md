---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Agent Design Patterns"
importance: "Good to Have"
tags:
  - ai-architecture
  - multi-agent
  - context-isolation
---

# Specialist Subagents

> [!abstract]
> A specialist subagent is a narrowly-scoped agent — its own system prompt, tool subset, and fresh context window — invoked by an orchestrator to handle one class of work (search, code review, SQL, security audit). Specialization sharpens routing and keeps deep domain context out of the parent's window, trading a spawn cost for cleaner, more reliable execution.

## Architectural Core
A subagent is a **context boundary with a role contract**. When a [[Multi-Agent Coordinator]] delegates, it hands the subagent a scoped task and a curated toolset; the subagent runs a self-contained loop (typically a [[ReAct Loop]]) and returns a compact result — not its full transcript. The parent absorbs the *conclusion*, not the reasoning debris. This is the core scaling property: a specialist can burn 50k tokens exploring, then hand back a 500-token answer, insulating the orchestrator's window.

Role definition is where quality is set: a tight system prompt plus a minimal tool set makes the subagent's action space small and its behavior predictable. This directly enables [[Reviewer & Implementer Split]] and [[Planner & Executor Split]], which are just two named specialists in dialogue.

## Implementation & Orchestration
In [[Claude Subagents]], specialists are declared as markdown files with frontmatter defining name, description, tools, and model; the orchestrator selects one by matching the task to the description.

```markdown
---
name: sql-analyst
description: Writes and validates read-only warehouse SQL. Use for analytics queries.
tools: query_warehouse, list_schema
model: sonnet
---
You are a SQL specialist. Emit only read-only queries. Validate row counts before returning.
```

Give each specialist least-privilege tools via [[Tool Permission Boundaries]] and route model choice through [[Model Routing]] — a cheap model for search, a reasoning model for planning. Return a *structured* result so the parent can consume it deterministically ([[Strict JSON Schema Outputs]]). Trace each subagent as a child span under the orchestrator ([[Agent Tracing]]).

> [!important]
> The subagent's compact return value is the load-bearing detail. If a specialist dumps its entire reasoning trace back to the parent, you have gained nothing — the parent's window fills anyway. Design the *return contract* as deliberately as the input: summarize, cite, and hand up only what the orchestrator needs to act.

## Design Trade-offs
| Axis | Specialist subagents | One generalist agent |
| --- | --- | --- |
| Context hygiene | Strong (isolated) | Weak (everything in one window) |
| Per-task overhead | High (new prompt + tools) | Low |
| Routing precision | High | Lower |

- Spawn overhead: each subagent re-pays for its system prompt and tool schemas; cheap tasks do not justify it.
- Description quality gates routing — a vague `description` field makes the coordinator pick the wrong specialist.
- Cross-subagent state sharing is awkward; deliberate handoffs (via [[Agent Handoff]]) or a shared [[Long-Term Memory Stores|memory store]] are needed for continuity.

## References
- [Anthropic Claude Code subagents](https://code.claude.com/docs/en/sub-agents)
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
