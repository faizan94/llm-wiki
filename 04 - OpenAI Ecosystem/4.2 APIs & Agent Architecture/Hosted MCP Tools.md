---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "APIs & Agent Architecture"
importance: "Good to Have"
tags:
  - ai-architecture
  - mcp
  - openai
---

# Hosted MCP Tools

> [!abstract]
> Hosted MCP Tools let the `[[Responses API]]` connect directly to remote `[[Model Context Protocol]]`
> servers as a `[[Built-in Tools|built-in]]`: you supply a server URL and label, and OpenAI's runtime
> discovers the server's tools, exposes them to the model, and executes the calls server-side. It makes
> the open MCP standard a first-class citizen of the OpenAI agent loop without you proxying every call.

## Architectural Core
MCP is the vendor-neutral protocol standardizing how models discover and invoke external tools and
resources. Hosted MCP Tools implement the *client* side inside OpenAI's runtime: at request time the
server's tool manifest is fetched, its schemas are merged into the model's available
`[[OpenAI Function Calling]]` surface, and invocations are dispatched to the remote server and their
results reinserted — all without a client round-trip. Architecturally this externalizes capability:
your data warehouse, `[[Vector Databases|vector index]]`, or internal APIs become agent tools by
standing up one MCP server, decoupled from the specific model or `[[Agents SDK]]` runner in front. It
is the interoperability layer that keeps tool integrations portable across the OpenAI, Claude, and IDE
ecosystems.

## Implementation & Orchestration
Register the server on the tool with an approval policy. Because a remote server can expose destructive
tools, gate invocation behind `[[Approval Policies]]` and scope credentials via `[[Secrets Isolation]]`.

```json
{
  "type": "mcp",
  "server_label": "warehouse",
  "server_url": "https://mcp.internal/warehouse",
  "require_approval": "always",
  "allowed_tools": ["read_rows", "describe_schema"]
}
```

> [!important]
> Hosted MCP is the leverage point for a *portable* tool layer: build the integration once as an MCP
> server and it serves OpenAI, `[[Claude MCP Servers|Claude]]`, and `[[MCP Tools Inside IDEs|IDE]]`
> agents alike — the antidote to re-implementing tools per vendor SDK.

## Design Trade-offs
- Portability and reuse vs. a new trust boundary: a remote server is untrusted code paths reaching your
  systems — enforce `[[Tool Permission Boundaries]]` and `[[Prompt Injection Defense]]`.
- `allowed_tools` allow-listing narrows the attack surface but must be maintained as servers evolve.
- Remote calls add latency and a network failure mode; plan `[[Model Fallback]]`/degradation paths.
- Approval prompts protect against destructive calls but interrupt autonomous `[[ReAct Loop]]` runs.

## References
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)
- [OpenAI Agents Guide](https://developers.openai.com/api/docs/guides/agents)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
