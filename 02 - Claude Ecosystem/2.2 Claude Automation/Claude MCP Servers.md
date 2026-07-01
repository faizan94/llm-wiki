---
author: Faizan Khan
ecosystem: "Claude Ecosystem"
category: "Claude Automation"
importance: "Good to Have"
tags:
  - ai-architecture
  - mcp
  - claude-code
---

# Claude MCP Servers

> [!abstract]
> Claude MCP Servers are the external capability providers that `[[Claude Code]]` connects to as an MCP
> client, exposing their tools, resources, and prompts as first-class agent tools. This is Anthropic's
> consumption of the `[[Model Context Protocol]]`: register a server once and its tools appear in the
> agent's toolbelt without touching harness code.

## Architectural Core
Claude Code acts as the MCP **host/client**: at session start it performs the `initialize` handshake
with each configured server, calls `tools/list` to discover capabilities, and thereafter routes model
tool-calls through `tools/call`. Three transports are supported — **stdio** (local subprocess, lowest
latency, no network surface), **SSE**, and **Streamable HTTP** (remote/hosted, needs auth). Discovered
tools are namespaced (`mcp__<server>__<tool>`) so they slot cleanly into `[[Tool Permission Boundaries]]`
and `[[Claude Hooks]]` matchers.

Because discovery is dynamic, a server can add tools without redeploying Claude Code — the exact property
that makes MCP the composable tool fabric under `[[Claude Subagents]]` and `[[Claude Code Headless
Usage]]`. Servers commonly front a `[[GraphRAG]]` index, a warehouse, or `[[Long-Term Memory Stores]]`.

## Implementation & Orchestration
Register servers at project, user, or enterprise scope. `.mcp.json` (committed) shares a fabric with the
whole team:

```json
{
  "mcpServers": {
    "postgres": { "command": "uvx", "args": ["mcp-server-postgres", "--readonly"],
                  "env": { "DATABASE_URL": "${DB_URL}" } },
    "sentry":   { "type": "http", "url": "https://mcp.sentry.dev/mcp" }
  }
}
```

Add servers imperatively via `claude mcp add`, scope tool exposure with `--allowedTools`, and — when a
server exposes hundreds of tools — lean on `[[Tool Search]]` to avoid flooding context with schemas.
Route secrets through env interpolation and `[[Secrets Isolation]]`, never into the model.

> [!warning]
> MCP tool descriptions are **untrusted input** the model reads and obeys — a compromised server can
> perform *tool poisoning*, smuggling instructions through schemas. Pin/allow-list servers, enforce
> `[[Prompt Injection Defense]]` and `[[Approval Policies]]`, and treat every remote server as a trust
> boundary requiring OAuth/mTLS.

## Design Trade-offs
| Axis | MCP server | Built-in tool |
| --- | --- | --- |
| Reuse across hosts | High | None |
| Context cost | Every schema costs tokens | Only what ships |
| Attack surface | New (trust, transport) | Contained |
| Discovery | Dynamic at runtime | Static |

- **Token overhead**: large `tools/list` payloads inflate the prompt; mitigate with `[[Tool Search]]`.
- **Statefulness**: HTTP session affinity complicates horizontal scaling.
- **Version drift**: server/host schema mismatch breaks calls silently — pin protocol versions.

## References
- [Claude Code MCP](https://code.claude.com/docs/en/mcp)
- [Model Context Protocol — Introduction](https://modelcontextprotocol.io/docs/getting-started/intro)
- [MCP Specification](https://modelcontextprotocol.io/specification)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
