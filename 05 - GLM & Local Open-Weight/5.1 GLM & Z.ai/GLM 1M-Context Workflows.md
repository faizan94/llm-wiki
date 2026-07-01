---
author: Faizan Khan
ecosystem: "GLM & Local Open-Weight"
category: "GLM & Z.ai"
importance: "Good to Have"
tags:
  - ai-architecture
  - glm
  - long-context
---

# GLM 1M-Context Workflows

> [!abstract]
> GLM's extended context regime (up to ~1M tokens) lets an agent hold an entire repository, a large
> spec, and a run's test logs resident at once, enabling whole-codebase reasoning without a retrieval
> round-trip on every step. The architectural gain is fewer moving parts; the discipline is spending
> that budget deliberately rather than dumping everything in.

## Architectural Core
A million-token window is a concrete instance of `[[Long-Context Scaling]]`: attention cost and
KV-cache memory grow with sequence length, so the window is a *finite, expensive resource* to be
budgeted, not a free dumping ground. In a GLM workflow it functions as large `[[Working Memory]]` —
the agent's live view of files, diffs, and observations across a `[[GLM Long-Horizon Coding]]` run.
It complements rather than replaces retrieval: `[[Standard RAG]]` or `[[GraphRAG]]` still select
*what* enters the window; the 1M budget governs *how much* can stay. Getting this balance right is the
difference between coherent whole-repo reasoning and a context so noisy the model loses the signal
("lost in the middle").

## Implementation & Orchestration
Treat the window as a managed cache with an eviction policy:

- **Prioritize** the active files, the spec, and recent test output; keep them near the prompt edges
  where recall is strongest.
- **Compact** completed sub-tasks into summaries (`[[Context Compaction]]`,
  `[[Context Window Budgeting]]`) before the budget fills.
- **Cache** the stable prefix (repo map, instructions) with `[[Prompt Caching]]` to cut cost on every
  turn.

```yaml
context_policy:
  budget_tokens: 1000000
  pinned: [spec.md, AGENTS.md, active_files]
  compact_completed_tasks: true
  cache_prefix: true
```

> [!important]
> A big window is not a substitute for retrieval or memory design — it is `[[Working Memory]]`, and it
> is billed per token on every turn. Filling it indiscriminately raises cost *and* degrades recall.
> Curate what enters via `[[Metadata Filtering]]` and evict aggressively.

## Design Trade-offs
| Axis | Large window | Retrieval-only |
| --- | --- | --- |
| Whole-repo reasoning | Strong | Chunked |
| Per-turn cost | High (all tokens re-attended) | Low |
| Recall of mid-context detail | Degrades ("lost in middle") | N/A |

- Cost and latency scale with occupied tokens every turn; `[[Prompt Caching]]` recovers much of the
  stable-prefix cost.
- Self-hosted 1M contexts demand large KV-cache VRAM — see `[[GLM Open-Weight Deployment]]` and
  `[[Quantization]]`.

## References
- [Z.ai GLM docs](https://docs.z.ai/guides/llm/glm-5.2)
- [vLLM docs](https://docs.vllm.ai/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
