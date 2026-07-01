---
author: Faizan Khan
ecosystem: "Claude Ecosystem"
category: "Claude Automation"
importance: "Good to Have"
tags:
  - ai-architecture
  - infrastructure
  - claude-code
---

# Claude Prompt Caching

> [!abstract]
> Claude Prompt Caching lets you mark stable context-window prefixes with a `cache_control` breakpoint so
> Anthropic reuses the precomputed attention state on subsequent calls, cutting cost by up to ~90% and
> time-to-first-token by up to ~85% on the cached span. It is Anthropic's implementation of
> `[[Prompt Caching]]` and a core lever of `[[Cost, Latency & Quality Tradeoffs]]` for any agent loop.

## Architectural Core
The API caches the model's internal state for a token *prefix* up to a marked breakpoint; a later request
whose prefix is byte-identical up to that point hits the cache instead of recomputing. Because the match
is prefix-based, ordering is load-bearing: put the **most stable** content first — system prompt, tool
schemas, large read-only documents — and volatile content (the live user turn) last, so the stable head
stays cacheable across turns. Default cache TTL is ~5 minutes (refreshed on hit), with a longer 1-hour
option; cache writes cost a premium (~25% over base input) while reads are heavily discounted (~10% of
base).

In an agent loop this maps perfectly: the `[[CLAUDE.md]]` context, `[[Claude MCP Servers|MCP]]` tool
schemas, and instructions form a large invariant prefix that would otherwise be re-billed every single
turn of the `[[ReAct Loop]]`.

## Implementation & Orchestration
Insert `cache_control` at the boundary between stable and volatile content:

```json
{
  "system": [
    { "type": "text", "text": "<large stable instructions + tool docs>",
      "cache_control": { "type": "ephemeral" } }
  ],
  "messages": [ { "role": "user", "content": "<volatile turn>" } ]
}
```

`[[Claude Code]]` applies this automatically, which is why long sessions stay affordable. When rolling
your own agent, structure prompts prefix-stable and cache the tool-schema block — critical when
`[[Model Context Protocol|MCP]]` fabrics push thousands of schema tokens into every call. Pair with
`[[Claude Context Compaction]]` so compaction doesn't needlessly invalidate the cached head.

> [!important]
> Prompt caching changes the *shape* of agent-cost math: with a warm cache, per-turn cost is dominated by
> the small volatile tail, not the huge stable head. This is what makes deep multi-turn
> `[[Claude Subagents]]` and long `[[Long-Context Scaling|long-context]]` sessions economically viable —
> but only if you engineer prompts prefix-stable and never mutate the cached prefix mid-session.

## Design Trade-offs
| Axis | Cache hit | No cache |
| --- | --- | --- |
| Input cost (cached span) | ~10% of base | 100% |
| TTFT on prefix | Up to ~85% faster | Baseline |
| Write overhead | ~25% premium on first write | None |

- **Invalidation fragility**: any change to the prefix (even reordering tools) busts the cache — keep the head immutable.
- **TTL churn**: sparse traffic lets the 5-min cache expire, forcing re-writes; batch calls or use the 1-hour tier.
- **Write penalty**: caching short/rarely-reused prefixes can cost more than it saves — cache only large, stable spans.

## References
- [Anthropic prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [Anthropic pricing](https://www.anthropic.com/pricing)
- [Claude Code costs](https://code.claude.com/docs/en/costs)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
