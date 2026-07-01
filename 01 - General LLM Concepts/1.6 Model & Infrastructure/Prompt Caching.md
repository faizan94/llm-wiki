---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Model & Infrastructure"
importance: "Good to Have"
tags:
  - ai-architecture
  - infrastructure
  - prompt-caching
---

# Prompt Caching

> [!abstract]
> Prompt caching stores the model's computed attention state (the KV cache) for a stable prompt prefix so repeated calls skip re-processing it, cutting both cost and time-to-first-token dramatically. It is the single highest-leverage optimization for agentic and RAG systems, where a large, mostly-static context (system prompt, tools, retrieved docs) is sent on every one of many turns.

## Architectural Core
During prefill, a model computes key/value tensors for every input token. Prompt caching persists those tensors keyed by an exact prefix hash: on a cache hit, the server reuses the stored KV state and only computes the *new suffix*. This is inherently **prefix-based** — caching matches from the start of the prompt and stops at the first divergent token. The architectural mandate is therefore ordering: place the most stable content first (system instructions, tool schemas, few-shot examples, retrieved corpus) and the volatile content (the user's latest turn) last. Cache entries have a TTL and are evicted; a hit costs a fraction of a normal input token, a write may cost slightly more than a normal token. It operates at the same layer as [[Long-Context Scaling]] — both are about managing the KV cache — and directly governs [[Cost, Latency & Quality Tradeoffs]].

## Implementation & Orchestration
Structure prompts as `[stable prefix] + [volatile suffix]` and, on APIs with explicit cache controls, mark the breakpoint. Keep tool definitions and system context byte-identical across turns — a single changed token below the breakpoint invalidates everything after it.

```text
┌─────────────────────────── cached prefix ───────────────────────────┐
│ system prompt · tool schemas · few-shot · retrieved docs (RAG)      │
└──────────────────────────────────────────────────────────────────────┘
                       ↓  cache breakpoint  ↓
│ conversation history · current user turn        (recomputed each call) │
```

> [!important]
> For scaling agentic systems, caching is what makes a [[ReAct Loop]] economically viable: the tool list and system prompt are re-sent every step, and without caching you re-bill and re-prefill them dozens of times per task. A well-placed breakpoint routinely delivers 5–10× cheaper and 2–4× faster subsequent turns.

## Design Trade-offs
- **Ordering rigidity**: to keep hits, prefixes must be stable — dynamic timestamps or per-turn reordering silently destroy the cache.
- **TTL vs. reuse**: short TTLs evict before the next turn in bursty traffic; the write cost is then wasted.
- **Reasoning interaction**: [[Reasoning vs Non-Reasoning Models|reasoning]] thinking tokens sit *after* the cached prefix and are recomputed, so caching helps them less.
- **Compaction conflict**: [[Context Compaction]] rewrites history and invalidates the cache below the edit point — compact rarely, not every turn.
- Locally, [[vLLM]] provides automatic prefix caching across concurrent requests sharing a prefix; [[Ollama]] reuses context within a session.

## References
- [vLLM automatic prefix caching](https://docs.vllm.ai/)
- [Ollama API](https://docs.ollama.com/api/introduction)
- [GLM docs](https://docs.z.ai/guides/llm/glm-5.2)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
