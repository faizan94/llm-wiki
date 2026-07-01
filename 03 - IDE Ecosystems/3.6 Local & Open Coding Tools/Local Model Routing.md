---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Local & Open Coding Tools"
importance: "Good to Have"
tags:
  - ai-architecture
  - local-inference
  - local-coding
---

# Local Model Routing

> [!abstract]
> Local Model Routing is the pattern of dispatching each request in a coding-agent workflow to the cheapest local (or hybrid local/hosted) model that can satisfy it — a small quantized model for mechanical edits, a large reasoner for planning — behind a single OpenAI-compatible facade. It applies the generic `[[Model Routing]]` idea to the constraints of a self-hosted fleet: fixed VRAM, cold-start cost, and heterogeneous quantized checkpoints.

## Architectural Core
The router is a control-plane component sitting between agents and one or more inference backends. It classifies each call by *task type* (plan vs. edit vs. summarize), *context length*, and *difficulty*, then selects a model and backend. Because tools like `[[Aider]]`, `[[Cline]]`, `[[OpenCode]]`, and `[[OpenHands]]` all speak the OpenAI schema, the router presents a single `[[OpenAI-Compatible Local Endpoints|OpenAI-compatible endpoint]]` and multiplexes to `[[Ollama]]` (convenient, GGUF, model-swapping) or `[[vLLM]]` (high-throughput, paged-attention serving) underneath.

Routing state is largely stateless per-call, but capacity is not: local serving is bounded by VRAM, so the router co-designs with a model-loading strategy — keep hot models resident, lazy-load cold ones, and respect concurrency limits. It layers cleanly with `[[Model Fallback]]` (retry a failed or low-confidence local response on a stronger, possibly hosted, model) and honors `[[Reasoning vs Non-Reasoning Models]]` distinctions when picking a target.

## Implementation & Orchestration
The common implementation is a proxy (e.g. LiteLLM, or a small custom gateway) exposing `/v1/chat/completions` and mapping model aliases to backends. Agents point their base URL at the router and stay backend-agnostic.

```yaml
# LiteLLM-style router: alias -> backend, by role
model_list:
  - model_name: planner            # strong reasoner
    litellm_params: { model: openai/deepseek-r1, api_base: http://vllm:8000/v1 }
  - model_name: editor             # cheap local coder
    litellm_params: { model: ollama/qwen2.5-coder:14b, api_base: http://ollama:11434/v1 }
router_settings:
  fallbacks: [{ editor: ["planner"] }]   # escalate hard edits
```

Agents that support per-role model binding (`[[Kilo Code]]`, `[[OpenCode]]`) can encode routing declaratively; otherwise the proxy decides. This is the substrate for local-first `[[Git-Integrated Coding Agents]]`.

> [!important]
> Routing is the primary cost/quality lever in a self-hosted agent stack. A naive "one big model for everything" setup wastes VRAM and latency on trivial edits; a naive "one small model" setup fails on planning. Route by task class and you get near-frontier planning quality at near-local marginal cost — but you now own a control plane whose misrouting silently degrades every downstream agent.

## Design Trade-offs
| Axis | Route to small local | Route to large / hosted |
| --- | --- | --- |
| Cost / latency | Low | High |
| Reasoning depth | Limited | Strong |
| Data locality | Full | Leaves premises (if hosted) |
| Best for | Edits, format, summarize | Planning, debugging |

- **Misrouting failure mode:** a hard task sent to a weak model fails silently or loops — pair with `[[Model Fallback]]` and a `[[Critic & Verifier Loop|verifier]]`.
- **Cold-start latency:** swapping GGUF models on `[[Ollama]]` incurs load time; pin hot models or shard on `[[vLLM]]`.
- **Operational burden:** the router is now a critical, monitored dependency — see `[[Cost, Latency & Quality Tradeoffs]]`.
- **Context-length routing:** long-context calls may only fit certain backends; classify before dispatch.

## References
- [vLLM docs](https://docs.vllm.ai/)
- [Ollama API](https://docs.ollama.com/api/introduction)
- [Aider docs](https://aider.chat/docs/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
