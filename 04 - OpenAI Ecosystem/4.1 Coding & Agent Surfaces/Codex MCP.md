---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "Coding & Agent Surfaces"
importance: "Less Important"
tags:
  - ai-architecture
  - mcp
  - openai
---

# Codex MCP

> [!abstract]
> Codex MCP is `[[Codex]]`'s integration with the `[[Model Context Protocol]]` — the open standard that lets the agent mount external tools, data sources, and services through a uniform JSON-RPC interface. It works in both directions: Codex acts as an MCP *client* consuming third-party servers, and can expose itself as an MCP *server* so other agents drive it. This is how you extend Codex's toolset beyond shell-and-filesystem without patching the harness.

## Architectural Core
`[[Model Context Protocol]]` decouples *what an agent can do* from *what the harness ships with*. Codex MCP treats every external capability — a database, a ticketing system, a `[[Vector Databases|vector store]]`, a browser — as an MCP server exposing typed tools, resources, and prompts over stdio or HTTP. At session start the harness performs tool discovery: it queries each configured server for its tool manifest and injects those schemas into the model's tool namespace alongside the built-in shell and patch tools. The control-flow contract is identical to native tools — the model emits a call, the harness routes it to the owning server, and the observation returns — so MCP tools participate in the same reason-act loop and the same `[[Tool-Call Audit Logs]]`.

As a server, Codex exposes its own agentic loop as a callable tool, letting a `[[Multi-Agent Coordinator]]` delegate a coding subtask to Codex the way it would any other `[[Specialist Subagents|specialist subagent]]`.

## Implementation & Orchestration
An architect registers MCP servers per-project so every Codex surface — `[[Codex CLI]]`, `[[Codex IDE Extension]]`, `[[Codex Cloud Tasks]]` — sees the same extended toolset:

```jsonc
// codex MCP server registration
{
  "mcpServers": {
    "postgres": { "command": "mcp-server-postgres", "args": ["$DB_URL"] },
    "graphrag": { "url": "https://tools.internal/graphrag/mcp" }
  }
}
```

Scope each server's permissions with `[[Tool Permission Boundaries]]` and keep credentials out of context via `[[Secrets Isolation]]`. Because MCP tool calls hit external systems, gate side-effecting ones behind `[[Codex Hooks]]` and `[[Approval Policies]]`. This is the same protocol `[[Claude MCP Servers]]` and `[[Hosted MCP Tools]]` implement, so a server written once is reusable across the entire agent ecosystem — the portability payoff of `[[MCP Tools Inside IDEs]]`.

> [!important]
> MCP is the seam that keeps Codex's *harness* stable while its *capabilities* grow. Instead of forking the agent to add a tool, you publish an MCP server and every surface picks it up. For a data-engineering org this means one governed catalog of tools — audited, permissioned, versioned — feeding every agent, rather than N bespoke integrations drifting apart.

## Design Trade-offs
- **Extensibility vs. attack surface**: each server is new capability *and* new blast radius — an over-privileged MCP tool is a `[[Prompt Injection Defense|prompt-injection]]` amplifier; sandbox and permission it tightly.
- **Latency**: remote MCP servers add a network hop per tool call; co-locate hot tools or cache with `[[Prompt Caching]]`.
- **Schema drift**: a server changing its tool signature breaks the model's calls silently — version manifests and gate with `[[Typed Function Calling]]`.
- **Discovery cost**: many servers inflate the tool namespace and token budget; prune with `[[Tool Search]]`-style selection.

## References
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [OpenAI AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
