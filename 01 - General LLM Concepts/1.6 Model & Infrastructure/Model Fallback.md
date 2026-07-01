---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Model & Infrastructure"
importance: "Good to Have"
tags:
  - ai-architecture
  - infrastructure
  - reliability
---

# Model Fallback

> [!abstract]
> Model fallback is the failure-handling counterpart to [[Model Routing]]: when the primary target errors, times out, rate-limits, or returns an unusable response, the request is retried against an ordered chain of alternates. It converts provider-level and capacity-level failures into transparent degradation instead of a user-facing 5xx, and is the backbone of multi-provider reliability.

## Architectural Core
Fallback is a chain `[primary, secondary, tertiary, ...]` evaluated left-to-right until one target succeeds against a *success predicate*. The predicate is the subtle part: it is not just "did the HTTP call return 200" but "did the response satisfy the contract" — valid [[Strict JSON Schema Outputs|JSON schema]], non-empty content, no content-policy refusal. State lives in the retry loop (attempt index, accumulated latency, per-target error class). Fallback must classify errors: *retryable* (429, 503, timeout) advance the chain; *terminal* (400 malformed request) should not, because they will fail identically downstream. It sits immediately after [[Model Routing]] in the request path — routing picks the head of the chain, fallback walks the tail.

## Implementation & Orchestration
Encode the chain declaratively and bound total attempts and wall-clock so a cascading fallback cannot blow the [[Cost, Latency & Quality Tradeoffs|latency budget]]. Add jittered backoff between retryable attempts.

```python
CHAIN = ["gpt-tier-primary", "claude-tier", "local-vllm-tier"]

def call_with_fallback(req, deadline):
    for model in CHAIN:
        try:
            resp = infer(model, req, timeout=remaining(deadline))
            if valid_schema(resp):   # success predicate
                return resp
        except (RateLimited, ServiceUnavailable, Timeout):
            continue                 # retryable -> next target
        except BadRequest:
            raise                    # terminal -> stop
    raise AllTargetsExhausted()
```

> [!important]
> For scaling agentic systems, a fallback tail that includes a [[Local Inference|self-hosted]] backend ([[vLLM]] or [[Ollama]]) gives you a *provider-independent* floor: even if every hosted API is down, long-running [[ReAct Loop|agent loops]] keep making progress on degraded-but-available capacity.

## Design Trade-offs
- **Latency amplification**: a 3-deep chain can triple worst-case latency; always enforce a global deadline.
- **Semantic drift**: alternates have different formatting quirks and refusal boundaries — validate every hop, don't assume interchangeability.
- **Cost inversion**: if the primary is cheap and the fallback is a premium model, failure storms silently spike spend; cap or alert on fallback rate.
- **Idempotency**: side-effecting tool calls inside an agent turn must not be replayed blindly on retry.
- Distinguish fallback (different model, same request) from [[Checkpoint, Rollback & Resume|rollback]] (same model, restored state).

## References
- [vLLM docs](https://docs.vllm.ai/)
- [Ollama API](https://docs.ollama.com/api/introduction)
- [OpenAI function calling](https://platform.openai.com/docs/guides/function-calling)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
