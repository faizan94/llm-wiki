---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "APIs & Agent Architecture"
importance: "Less Important"
tags:
  - ai-architecture
  - openai
  - agent-patterns
---

# Built-in Tools

> [!abstract]
> Built-in Tools are the OpenAI-hosted capabilities the `[[Responses API]]` can invoke *server-side*
> without a client round-trip — the `[[Web Search Tool]]`, `[[File Search Tool]]`, `[[Code Interpreter]]`,
> `[[Computer Use]]`, `[[Hosted MCP Tools]]`, and `[[Tool Search]]`. Declaring a tool type moves its
> execution off your infrastructure and into OpenAI's loop, trading control for a dramatic reduction in
> orchestration code.

## Architectural Core
Unlike a custom `[[OpenAI Function Calling]]` tool — where the model *requests* and your process
*executes* — a built-in tool is dispatched, run, and its result reinserted entirely on the server. The
model, tool runtime, and state all live behind one endpoint, so the client sees only settled output
items. This makes built-ins the primitives of a *managed* agent runtime: an architect composes
capability by enumerating tool types rather than provisioning search indexes, sandboxes, or browsers.
The trade is inversion of control — the tool loop that `[[Chat Completions API]]` exposes for
inspection is now opaque unless you consume the streamed events for `[[Agent Tracing]]`.

## Implementation & Orchestration
Enable tools by listing their types on a Responses request; they compose freely and are available to
the `[[Agents SDK]]` runner. Mix hosted built-ins with your own function tools in the same call.

```json
{
  "model": "gpt-5.1",
  "tools": [
    { "type": "web_search" },
    { "type": "file_search", "vector_store_ids": ["vs_123"] },
    { "type": "code_interpreter" },
    { "type": "mcp", "server_label": "warehouse", "server_url": "https://..." }
  ]
}
```

> [!tip]
> Built-ins are the fastest path to a capable agent, but each one you enable widens the
> `[[Tool Permission Boundaries|blast radius]]`: the `[[Web Search Tool]]` fetches untrusted text,
> `[[Code Interpreter]]` executes code, `[[Hosted MCP Tools]]` reach third-party servers. Enable the
> minimal set and gate the rest behind `[[Approval Policies]]`.

## Design Trade-offs
- Velocity vs. control: zero orchestration code, but no hook to customize retry, caching, or routing.
- Cost opacity: server-side tool runs bill separately and are harder to attribute per request.
- Portability: built-ins are OpenAI-specific and do not exist on `[[OpenAI-Compatible APIs]]`.
- Security surface: every enabled built-in is a new ingress for `[[Prompt Injection Defense]]` concerns.

## References
- [OpenAI Agents Guide](https://developers.openai.com/api/docs/guides/agents)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
