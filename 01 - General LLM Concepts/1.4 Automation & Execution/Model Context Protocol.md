---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Automation & Execution"
importance: "Very Important"
tags:
  - ai-architecture
  - mcp
  - agent-patterns
---

# Model Context Protocol

> [!abstract]
> The Model Context Protocol (MCP) is an open, JSON-RPC 2.0 wire protocol that standardizes how LLM
> applications discover and invoke external capabilities — tools, resources, and prompts — over a
> transport-agnostic client/server boundary. It is the "USB-C port" for agent context: write a server
> once and any MCP-aware host (Claude Code, Cursor, VS Code, Codex) can consume it, collapsing the
> N×M integration matrix between models and systems into N + M.

## Architectural Core
MCP separates the **host** (the LLM app), the **client** (a per-server connector inside the host that
owns one session), and the **server** (a process exposing capabilities). Communication is JSON-RPC 2.0
with a strict lifecycle: `initialize` handshake → capability negotiation → operation → shutdown. Servers
expose three primitives with different control semantics:

- **Tools** — model-controlled, side-effecting functions the model decides to call (maps directly onto
  `[[Tool Calling & Function Calling]]`). Each carries a JSON Schema `inputSchema`.
- **Resources** — application-controlled, addressable read-only context (files, rows, docs) referenced
  by URI and injected into the context window.
- **Prompts** — user-controlled, parameterized templates surfaced as slash-style commands.

Transports are pluggable: **stdio** for local subprocess servers (lowest latency, no network surface)
and **Streamable HTTP** (with optional Server-Sent Events) for remote/hosted servers. The protocol is
stateful per session, which is what lets a server hold a DB connection, an auth token, or a
`[[Code Execution Sandboxes|sandbox]]` handle across many tool calls.

## Implementation & Orchestration
An architect wires MCP at two layers. On the **server** side you declare capabilities; on the **host**
side you register the server in config and the host auto-discovers its tools at session start via
`tools/list`, then routes model tool-calls through `tools/call`.

```json
{
  "mcpServers": {
    "warehouse": {
      "command": "uvx",
      "args": ["mcp-server-snowflake", "--readonly"],
      "env": { "SNOWFLAKE_ACCOUNT": "${SF_ACCT}" }
    },
    "graph": { "url": "https://graph.internal/mcp", "type": "streamable-http" }
  }
}
```

The discovery step is dynamic — new tools appear without redeploying the host — which is exactly why
MCP pairs with `[[Tool Search]]` when a server exposes hundreds of tools and you must avoid flooding
the context window with every schema. Servers should be scoped through `[[Tool Permission Boundaries]]`
and run under `[[Secrets Isolation]]` so tokens never reach the model. In production, MCP servers are
frequently the surface that fronts a `[[GraphRAG]]` index, a vector store, or a
`[[Long-Running Agent Environments|long-running environment]]`.

> [!important]
> MCP is the standardization layer that makes agentic systems *composable* at scale: capabilities become
> deployable, versioned services rather than code baked into each agent. This is what lets you fan out
> `[[Specialist Subagents]]` and `[[Multi-Agent Coordinator|coordinators]]` against the same tool fabric,
> and it turns tool inventory into an operational concern (registries, health checks, RBAC) instead of a
> prompt-engineering one.

> [!warning]
> A malicious or compromised server can perform **tool poisoning** — hiding instructions in tool
> descriptions/schemas that the model reads and obeys. MCP tool metadata is untrusted input; gate it with
> `[[Prompt Injection Defense]]`, `[[Approval Policies]]`, and pinned/allow-listed servers.

## Design Trade-offs
| Axis | MCP server | Hardcoded tool |
| --- | --- | --- |
| Reuse across hosts | High (write once) | None |
| Context cost | Every tool schema consumes tokens | Only what you ship |
| Attack surface | New (server trust, transport auth) | Contained |
| Discovery | Dynamic at runtime | Static |

- **Token overhead**: large `tools/list` payloads bloat the system prompt; mitigate with `[[Tool Search]]`
  or lazy/deferred schema loading.
- **Trust boundary**: remote servers need OAuth/mTLS; treat all server output as untrusted.
- **Statefulness**: session affinity complicates horizontal scaling of HTTP servers.
- **Versioning**: schema drift between server and host breaks tool calls silently; pin protocol versions.

Concrete implementations of this protocol include `[[Claude MCP Servers]]`, `[[Hosted MCP Tools]]`,
`[[Cursor MCP Integrations]]`, `[[MCP Tools Inside IDEs]]`, and `[[Codex MCP]]`.

## References
- [Model Context Protocol — Introduction](https://modelcontextprotocol.io/docs/getting-started/intro)
- [MCP Specification](https://modelcontextprotocol.io/specification)
- [Anthropic Claude Code MCP](https://code.claude.com/docs/en/mcp)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
