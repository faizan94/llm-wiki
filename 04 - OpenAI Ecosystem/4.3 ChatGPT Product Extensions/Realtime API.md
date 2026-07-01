---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "ChatGPT Product Extensions"
importance: "Good to Have"
tags:
  - ai-architecture
  - openai
  - multimodal
---

# Realtime API

> [!abstract]
> The Realtime API is OpenAI's low-latency, bidirectional streaming interface for speech-to-speech and
> multimodal agents, running over WebSocket/WebRTC with a persistent stateful session. It collapses the
> classic STT → LLM → TTS pipeline into one model that ingests audio and emits audio (and text) directly,
> while still supporting [[Tool Calling & Function Calling]] mid-stream — the engine behind
> [[Voice & Multimodal Interaction]] in ChatGPT.

## Architectural Core
Unlike the request/response [[Chat Completions API]] or [[Responses API]], the Realtime API is a long-lived,
event-driven *session*. The client and server exchange typed events (append audio, commit, response.create,
tool-call deltas, transcript deltas) over a full-duplex socket. The model maintains conversation state
server-side for the session's life — a streaming [[Working Memory]] rather than a re-sent transcript. It
natively supports interruption/barge-in (the user speaks over the model, which truncates its own audio),
voice activity detection, and function calls emitted *during* generation. Architecturally it sits at the
real-time edge of a pipeline: it is the transport + model, while your durable state, retrieval
([[Standard RAG]]), and side effects live behind [[Tool Calling & Function Calling]] into your backend.

## Implementation & Orchestration
Establish a session (WebRTC for browsers/latency, WebSocket for server-to-server), configure voice,
modalities, and tools, then stream audio frames and consume events. Tools invoked mid-conversation reach
your systems exactly as in the sync APIs; keep tool latency low so the spoken turn does not stall.

```jsonc
// session.update — configure a realtime voice agent with a tool
{ "type": "session.update",
  "session": {
    "modalities": ["audio", "text"],
    "voice": "verse",
    "turn_detection": { "type": "server_vad" },
    "tools": [{ "type": "function", "name": "getRunStatus",
                "parameters": { "type": "object",
                  "properties": { "id": { "type": "string" } } } }]
  }}
```

Front the socket with your own gateway to enforce [[Tool Permission Boundaries]], [[Secrets Isolation]], and
[[Tool-Call Audit Logs]], and ground responses through [[Hosted MCP Tools]] or [[GPT Actions]]-equivalent
backend calls. Because turns are conversational and interruptible, design tools to be fast and idempotent.

> [!important]
> The scaling constraint is *end-to-end latency budget*, not throughput: a natural voice turn needs
> sub-second response, so every mid-turn [[Tool Calling & Function Calling|tool call]] and retrieval hop
> eats directly into perceived responsiveness. Pre-warm connections, cap tool latency, and keep injected
> context tight — [[Cost, Latency & Quality Tradeoffs]] are felt in milliseconds here, not tokens.

## Design Trade-offs
| Axis | Realtime API | Sync ([[Responses API]]) |
| --- | --- | --- |
| Latency | Sub-second, streaming | Full-turn round-trip |
| Connection | Persistent socket | Stateless request |
| State | Server-side session | Client re-sends context |
| Ops complexity | High (sockets, VAD, barge-in) | Low |

- **Statefulness:** dropped sockets lose session state — add reconnect + [[Checkpoint, Rollback & Resume]] logic.
- **Cost:** audio tokens and always-open sessions cost more than discrete text turns.
- **Debuggability:** streaming, interruptible turns are harder to trace than request/response — invest in [[Agent Tracing]].

## References
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [OpenAI function calling](https://platform.openai.com/docs/guides/function-calling)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
