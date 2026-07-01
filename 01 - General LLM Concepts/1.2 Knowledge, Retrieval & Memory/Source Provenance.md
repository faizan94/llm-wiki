---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Knowledge, Retrieval & Memory"
importance: "Less Important"
tags:
  - ai-architecture
  - rag
---

# Source Provenance

> [!abstract]
> Source provenance is the metadata trail that ties every retrieved chunk, extracted fact, or stored memory back to its origin — document, URL, line range, author, timestamp, and version. It is what makes [[Standard RAG]] answers citable, [[Knowledge Graphs|knowledge-graph]] claims auditable, and [[Long-Term Memory Stores|memory]] writes trustworthy. Without it, a retrieval system cannot explain *why* it said what it said.

## Architectural Core
Provenance is a first-class field carried through the entire pipeline: ingestion → [[Embeddings|embedding]] → [[Vector Databases|index]] → retrieval → generation → answer. Each hop must *preserve and propagate* it, not just store it once. The minimal record includes:

- **Origin** — source document/URL, and a precise locator (page, line range, chunk offset).
- **Version / timestamp** — what revision this came from and when, so an [[Memory Refresh & Drift Detection|drift check]] can tell stale from current.
- **Chain** — for derived facts (e.g. [[GraphRAG]] extractions), the source chunk(s) the claim was distilled from.

Provenance is the substrate for citation, for [[Tool-Call Audit Logs|audit]], and for the trust-and-verify loop that keeps a retrieval system accountable.

## Implementation & Orchestration
Attach provenance at ingestion and thread it through as filterable [[Metadata Filtering|metadata]], then require the model to cite it:

```json
{ "text": "SLA is 99.9%",
  "provenance": { "source": "runbook.md", "lines": "40-42",
                  "version": "v7", "retrieved_at": "2026-06-30" } }
```

Prompt the generator to emit citations keyed to provenance IDs, and validate that every claim maps to a retrieved source (a lightweight [[Evals|eval]] / groundedness check). For [[Knowledge Graphs|graph]] and [[Semantic Memory]] writes, store provenance on the node/fact so a later reviewer can trace it. Surface it in [[Agent Tracing|traces]] so a failed answer is debuggable back to its inputs.

> [!tip]
> Provenance is the cheapest hallucination defense you have. Requiring the model to cite a retrieved source ID for each claim — and validating those IDs exist — converts silent fabrication into a detectable, blockable error. It also makes [[Memory Refresh & Drift Detection|drift]] tractable: you can only re-verify a fact whose origin you recorded.

## Design Trade-offs
- **Overhead vs. auditability:** carrying provenance inflates payloads and prompt tokens, but it is the price of citable, debuggable answers.
- **Granularity:** document-level provenance is cheap but imprecise; line-level is precise but heavier to capture and store.
- **Propagation discipline:** every transform must forward provenance or the chain breaks silently — one careless map step orphans the trail.
- **Failure mode:** derived facts (LLM extractions) that lose their source chain become unverifiable and indistinguishable from hallucinations.

## References
- [W3C PROV provenance model](https://www.w3.org/TR/prov-overview/)
- [OpenAI File Search citations](https://platform.openai.com/docs/guides/retrieval)
- [Attributed QA / groundedness (paper)](https://arxiv.org/abs/2212.08037)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
