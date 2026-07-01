---
author: Faizan Khan
ecosystem: "GLM & Local Open-Weight"
category: "Local Model Execution"
importance: "Good to Have"
tags:
  - ai-architecture
  - rag
  - local-inference
---

# Local RAG

> [!abstract]
> Local RAG runs the entire retrieval-augmented generation loop — embedding, vector store, retrieval, and
> generation — on self-hosted infrastructure so no document or query leaves the trust boundary. It is
> `[[Standard RAG]]` composed from local parts: `[[Local Embeddings]]`, a self-hosted `[[Vector Databases|vector store]]`,
> and an open-weight generator served via `[[llama.cpp]]`, `[[Ollama]]`, or `[[vLLM]]` behind an
> `[[OpenAI-Compatible Local Endpoints|OpenAI-compatible endpoint]]`.

## Architectural Core
The loop is the standard one, with every stage repatriated on-prem: (1) chunk + embed the corpus with a
local encoder, (2) upsert into a local vector index, (3) at query time embed the question, retrieve top-k
(optionally `[[Hybrid Search]]` + rerank), (4) inject the chunks into the generator's prompt under a
`[[Context-Length Planning|context budget]]`. State lives in two local stores — the vector index and the
model weights — so the whole pipeline is auditable and air-gappable. The generator and embedder are
independent serves, letting `[[GPU & VRAM Planning]]` size each separately.

## Implementation & Orchestration
Keep every hop on `localhost` and route through the OpenAI SDK so the code is identical to a cloud RAG
stack. Rerank before injection to spend the local model's context on the *best* chunks, not merely the
nearest.

```python
q = enc.embeddings.create(model="bge-m3", input=[query]).data[0].embedding
hits = store.search(q, k=20)                       # local vector DB
top  = rerank(query, hits)[:5]                      # local cross-encoder
gen.chat.completions.create(                        # local generator
    model="glm-4.6",
    messages=[{"role":"user","content": build_prompt(query, top)}])
```

Enforce `[[Source Provenance]]` by carrying chunk IDs into the prompt and citations, apply
`[[Metadata Filtering]]` for tenant/permission scoping, and expose the retriever as a tool via
`[[Model Context Protocol]]` for agentic use.

> [!important]
> Local RAG's value is data residency and zero marginal cost, but the generator is usually a *smaller*
> model than a frontier cloud one — so retrieval precision and reranking matter more, not less. Weak local
> models are far more sensitive to distractor chunks; invest in `[[Hybrid Search]]`, reranking, and tight
> `[[Context Window Budgeting]]` to compensate.

## Design Trade-offs
| Axis | Local RAG | Cloud RAG |
| --- | --- | --- |
| Data residency | Fully on-prem | Data leaves boundary |
| Marginal cost | Compute only | Per-token + per-vector billing |
| Generation quality | OSS ceiling | Frontier ceiling |
| Ops burden | Store + 2 serves to run | Managed |

- Generator quality is the usual bottleneck; escalate hard queries to cloud via `[[Model Fallback]]` if policy allows.
- Index freshness needs an ingestion pipeline; see `[[Memory Refresh & Drift Detection]]`.
- Embedder version is a hard contract — re-embedding is a migration (see `[[Local Embeddings]]`).

## References
- [Microsoft GraphRAG](https://microsoft.github.io/graphrag/)
- [Ollama docs](https://docs.ollama.com/api/introduction)
- [vLLM docs](https://docs.vllm.ai/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
