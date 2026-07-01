---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Cursor"
importance: "Less Important"
tags:
  - ai-architecture
  - mcp
  - cursor
---

# Cursor MCP Integrations

> [!abstract]
> Cursor MCP Integrations connect the Cursor agent to external tools and data via the [[Model Context Protocol]], the open standard for exposing tools, resources, and prompts to LLM clients. They turn [[Cursor Composer & Agent Workflows|Composer]] from a code editor into an orchestrator that can query databases, ticketing systems, and internal services — the IDE-side realization of [[MCP Tools Inside IDEs]].

## Architectural Core
Cursor acts as an MCP *host*: it launches or connects to MCP *servers*, discovers their advertised tools/resources over the protocol, and surfaces those as callable actions inside the agent's [[ReAct Loop]]. Each server is a decoupled process — local stdio or remote transport — so capabilities are added without touching Cursor's core. During an [[Agent Mode]] turn, the model sees tool schemas, emits a structured [[Tool Calling & Function Calling|tool call]], the host routes it to the right server, and the result feeds the next reasoning step.

This is the same host/server separation that governs [[Claude MCP Servers]] and [[Hosted MCP Tools]] elsewhere: the protocol standardizes discovery and invocation so one server works across many clients. The integration's value is composability — a database-schema server or a Linear server written once serves Cursor, Claude, and any MCP host.

## Implementation & Orchestration
Declare servers in Cursor's MCP config; the agent then calls them by tool name:

```json
{
  "mcpServers": {
    "linear":    { "command": "npx", "args": ["-y", "linear-mcp"] },
    "db-schema": { "url": "https://mcp.internal/db", "readOnly": true }
  }
}
```

Scope each server tightly: prefer read-only where possible, run under [[Tool Permission Boundaries]], and keep credentials out of context via [[Secrets Isolation]]. In [[Cursor Composer & Agent Workflows|Composer]] loops, MCP tools replace brittle shell scripting with typed, auditable actions — log them for a [[Tool-Call Audit Logs|tool-call audit]].

> [!important]
> Every MCP server is new attack surface inside the agent loop. A malicious or compromised server can exfiltrate context or execute unintended actions, so treat server trust as a first-class concern: pin sources, enforce [[Approval Policies]] for mutating tools, and apply [[Prompt Injection Defense]] to any content a server returns into context.

## Design Trade-offs
- **Capability vs. attack surface**: each server extends reach and risk simultaneously; audit and least-privilege are non-negotiable.
- **Latency**: remote MCP calls add network round-trips inside a loop already paying model latency.
- **Schema quality**: poorly described tools cause the model to mis-invoke or skip them — tool descriptions are as load-bearing here as in [[Agent-Requested Rules]].
- **Token overhead**: many server schemas inflate the [[Context Window Budgeting|context budget]]; enable only what the task needs.

## References
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Cursor Rules](https://cursor.com/docs/rules)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
