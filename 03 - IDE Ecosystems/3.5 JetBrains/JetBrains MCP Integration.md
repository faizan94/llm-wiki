---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "JetBrains"
importance: "Less Important"
tags:
  - ai-architecture
  - mcp
  - jetbrains
---

# JetBrains MCP Integration

> [!abstract]
> JetBrains MCP Integration wires the `[[Model Context Protocol]]` into JetBrains AI Assistant and its Junie agent, letting the IDE act as an MCP *client* that connects to external tool servers — and, via the JetBrains MCP server, letting external agents drive the IDE. It extends the assistant's action surface beyond the editor into CI, databases, ticketing, and knowledge stores through a single standardized protocol.

## Architectural Core
MCP is a client-server protocol that decouples an agent from its tools: the model discovers `tools`, `resources`, and `prompts` a server advertises, then invokes them via `[[Tool Calling & Function Calling]]`. JetBrains participates on both sides. As a *client*, the assistant connects to configured MCP servers and folds their tools into its `[[Agent Mode]]` loop, so a request can span a database query, a Jira lookup, and a file edit in one plan. As a *server*, JetBrains exposes IDE capabilities — run configurations, refactorings, diagnostics — so an external `[[Headless CLI Agents|headless agent]]` can operate the IDE programmatically.

This turns the editor's `[[Tool Permission Boundaries|tool boundary]]` into an extensible, governed perimeter rather than a fixed built-in set — the same architecture behind `[[MCP Tools Inside IDEs]]`.

## Implementation & Orchestration
Register servers in the assistant's MCP configuration; each entry is a transport plus command:

```json
{
  "mcpServers": {
    "postgres": { "command": "mcp-server-postgres", "args": ["--readonly"] },
    "graph":    { "command": "mcp-server-graphrag" }
  }
}
```

Scope credentials tightly (note the `--readonly` above) and pair MCP tools with `[[JetBrains Project Rules]]` so the agent knows *when* to reach for them — a `[[File-Pattern Rules|file-pattern rule]]` can steer the model toward the right server for a given subsystem. Expose a `[[Codebase Knowledge Graphs|knowledge graph]]` or `[[GraphRAG]]` retrieval service as an MCP tool to give the assistant grounded, whole-repo recall, and log every call to `[[Tool-Call Audit Logs]]`.

> [!important]
> Every MCP server the assistant connects to widens the blast radius: a compromised or over-permissioned server is a direct path from the model to your infrastructure. Treat MCP registration as a security decision — enforce `[[Tool Permission Boundaries]]`, `[[Secrets Isolation]]`, `[[Approval Policies]]`, and `[[Prompt Injection Defense]]`, since tool descriptions themselves are an injection surface.

## Design Trade-offs
| Axis | MCP tools | Built-in IDE tools |
| --- | --- | --- |
| Extensibility | High (any server) | Fixed set |
| Attack surface | Larger (external servers) | Contained |
| Setup burden | Config + credentials | None |

- Latency: each MCP round-trip adds network hops; batch where possible.
- Version skew across servers and the protocol breaks tool discovery — pin versions.
- Governance overhead: more tools mean more `[[Approval Policies]]` and audit surface to maintain.

## References
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
