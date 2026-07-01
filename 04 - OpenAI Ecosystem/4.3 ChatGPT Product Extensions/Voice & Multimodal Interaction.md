---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "ChatGPT Product Extensions"
importance: "Less Important"
tags:
  - ai-architecture
  - multimodal
  - openai
---

# Voice & Multimodal Interaction

> [!abstract]
> Voice & Multimodal Interaction is ChatGPT's capability to accept and produce across modalities — spoken
> audio, images, screen/camera vision, and text — within one conversation. It is the product experience
> built on the [[Realtime API]] (for low-latency speech) and multimodal models, letting an agent perceive
> and respond to non-text inputs while still driving [[Tool Calling & Function Calling]] and retrieval.

## Architectural Core
Multimodality changes the *input and output surface* of the pipeline, not its control flow. Non-text inputs
(audio frames, images) are encoded into the model's token space; outputs may be decoded back to audio or
generated images. In the low-latency voice path this is the [[Realtime API]]'s speech-to-speech session; in
the async path, images and files are attached to a [[Responses API]] or [[Chat Completions API]] call and
processed as vision tokens. The model's reasoning, [[Working Memory]], and tool loop are modality-agnostic —
what shifts is how perception enters context and how responses leave it. Vision inputs are heavy on
[[Context Window Budgeting|context budget]]; audio adds a real-time latency constraint. It sits at the
perception edge of an agent: grounding, side effects, and durable state still live behind
[[Tool Calling & Function Calling]] and [[Standard RAG]].

## Implementation & Orchestration
Choose the transport by latency need: [[Realtime API]] sockets for conversational voice, standard sync
calls for image understanding or document analysis. Attach non-text inputs alongside the prompt and let the
same tool + retrieval stack handle grounding.

```python
# vision input via a sync multimodal call
client.responses.create(
    model="gpt-...",
    input=[{"role": "user", "content": [
        {"type": "input_text", "text": "Diagnose this pipeline DAG screenshot."},
        {"type": "input_image", "image_url": diagram_url}]}],
    tools=[{"type": "code_interpreter"}],   # pair vision with Code Interpreter
)
```

Pair vision with [[Advanced Data Analysis]] / [[Code Interpreter]] to act on what the model sees (parse a
chart, re-plot data), and enforce [[Tool Permission Boundaries]] since perceptual inputs are an
[[Prompt Injection Defense|injection]] surface — a malicious image or spoken instruction can carry an
attack. Budget image tokens deliberately; downscale where fidelity is not needed.

> [!tip]
> Multimodal input is a rich *injection surface*: text embedded in an image or a spoken command can smuggle
> instructions past text-only filters. Apply [[Prompt Injection Defense]] to perceptual inputs too, and keep
> consequential [[Tool Calling & Function Calling|tool calls]] behind [[Approval Policies]] regardless of the
> modality that requested them.

## Design Trade-offs
- **Token weight:** images consume large, variable context — a direct hit to [[Context Window Budgeting]] and cost.
- **Latency:** voice demands the real-time budget of the [[Realtime API]]; vision adds encode overhead per image.
- **Grounding gaps:** perceptual understanding is probabilistic — verify extracted values via [[Code Interpreter]], don't trust OCR blindly.
- **Expanded attack surface:** every new modality is a new [[Prompt Injection Defense|injection]] vector to defend.

## References
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [OpenAI function calling](https://platform.openai.com/docs/guides/function-calling)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
