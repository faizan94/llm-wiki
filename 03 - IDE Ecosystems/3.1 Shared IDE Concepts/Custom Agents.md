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

# Custom Agents

> [!abstract]
> Custom Agents are named, reusable agent definitions scoped to a role: a persona plus a fixed system prompt, a restricted tool set, an assigned model, and often a dedicated context bundle. They let an architect turn the generic `[[Agent Mode]]` loop into specialized workers — a "test-writer," a "migration agent," a "security reviewer" — each with narrowed permissions and behavior, mirroring `[[Specialist Subagents]]` at the IDE layer.

## Architectural Core
A Custom Agent is a declarative config that overrides three axes of the base agent: (1) *instructions* — a role-specific system prompt layered on top of `[[Repository Instructions]]`; (2) *tools* — an allowlist that bounds what the agent may call, implementing `[[Tool Permission Boundaries]]`; (3) *model* — a per-role choice enabling `[[Reasoning vs Non-Reasoning Models]]` selection. Each invocation spins a fresh `[[ReAct Loop]]` with its own working memory, so agents are isolated and composable. This is the substrate for `[[Multi-Agent Coordinator]]` patterns inside the editor: a planner agent decomposes and hands off to executor agents via `[[Agent Handoff]]`.

## Implementation & Orchestration
Definitions live in-repo (a `.github/agents` folder, a `.cursor`/`.claude` agents directory) so roles are versioned alongside code. The architect encodes the contract explicitly.

```yaml
name: migration-agent
description: Runs schema + code migrations, never touches prod config.
model: reasoning
tools: [read_file, edit_file, run_in_terminal, mcp.migrate]
instructions: |
  Follow /docs/adr for every schema change.
  Emit a rollback script; run the test suite before finishing.
```

Compose these with `[[Prompt Files]]` for task templates and `[[MCP Tools Inside IDEs]]` to grant domain reach. Chained through a `[[Planner & Executor Split]]` or `[[Reviewer & Implementer Split]]`, they form an in-IDE agent org that a `[[Human-in-the-Loop Escalation|human gate]]` supervises.

> [!important]
> For scaling agentic systems, Custom Agents are the unit of *least-privilege orchestration*: instead of one omnipotent `[[Agent Mode]]` with full shell and MCP access, you decompose into role-bounded agents whose tool allowlists shrink the attack surface and make behavior auditable via `[[Tool-Call Audit Logs]]`. Specialization also improves accuracy — a narrow prompt beats a kitchen-sink one.

## Design Trade-offs
| Axis | Custom Agents | Single generic agent |
| --- | --- | --- |
| Security | Least-privilege per role | Broad, hard to bound |
| Accuracy | Focused prompt | Diluted |
| Maintenance | Many definitions to curate | One config |
| Orchestration | Composable, handoff-ready | Monolithic |

- Failure mode: agent sprawl — overlapping roles with unclear ownership; keep a registry.
- Trade-off: handoff overhead (context transfer between agents) vs. isolation benefit — see `[[Context Compaction]]`.

## References
- [Anthropic Claude Code subagents](https://code.claude.com/docs/en/sub-agents)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [Cursor rules](https://cursor.com/docs/rules)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
