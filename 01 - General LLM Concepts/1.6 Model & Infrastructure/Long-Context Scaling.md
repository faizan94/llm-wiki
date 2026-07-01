---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Model & Infrastructure"
importance: "Good to Have"
tags:
  - ai-architecture
  - infrastructure
  - long-context
---

# Long-Context Scaling

> [!abstract]
> Long-context scaling covers the model-side and serving-side techniques that push usable context windows from a few thousand to 128k–1M+ tokens: positional-encoding extensions (RoPE scaling, YaRN), attention approximations, and KV-cache management. For an architect it reframes retrieval, memory, and cost: more context is available, but attention cost and quality both degrade non-linearly, so it complements — not replaces — [[Standard RAG]].

## Architectural Core
Naive self-attention is O(n²) in sequence length, so raw context extension is bottlenecked by compute and by the **KV cache**, whose memory grows linearly with tokens and dominates VRAM at long lengths. Two axes matter. **Model axis**: positional interpolation and RoPE-scaling methods (e.g. YaRN) let a model generalize beyond its trained length; this determines the *maximum* window. **Serving axis**: paged KV-cache allocation (as in [[vLLM]]'s PagedAttention) determines how many long-context requests you can pack into a GPU concurrently. Even when a window is large, effective attention is uneven — the well-documented "lost in the middle" effect means facts buried mid-context are recalled worse than those at the head or tail. So window size is a ceiling, not a guarantee of recall.

## Implementation & Orchestration
Plan capacity around the KV cache, not just parameter count, and combine long context with retrieval rather than choosing one. Feed a [[Standard RAG|retriever]] the top-k, then let a long window hold the *supporting* neighborhood.

```text
Effective plan:
  1. RAG selects ~20 high-precision chunks         (precision)
  2. Long-context window holds those + adjacent     (recall / synthesis)
  3. Prompt Caching pins the stable prefix          (cost control)
```

> [!important]
> For scaling agentic systems, an ever-growing [[ReAct Loop|agent transcript]] will silently consume a long window and trigger quadratic cost. Pair long context with [[Context Compaction]] and [[Prompt Caching]] so history is summarized and the stable prefix is cached instead of re-billed every turn.

## Design Trade-offs
- **Cost**: input tokens are billed per call; a 1M-token prompt is enormous even at low per-token rates.
- **Latency**: prefill time and KV-cache pressure scale with length — time-to-first-token grows.
- **Recall quality**: mid-context degradation means "just stuff it all in" underperforms targeted [[Standard RAG]].
- **VRAM**: locally, KV cache can exceed model weights; see [[Quantization]] and KV-cache quantization to fit.
- Route very long prompts to a dedicated long-context tier via [[Model Routing]]; short prompts should not pay long-context overhead.

## References
- [vLLM docs](https://docs.vllm.ai/)
- [GLM 1M-context workflows](https://docs.z.ai/guides/llm/glm-5.2)
- [Ollama docs](https://docs.ollama.com/api/introduction)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
