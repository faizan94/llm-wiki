---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Local & Open Coding Tools"
importance: "Good to Have"
tags:
  - ai-architecture
  - local-coding
  - agent-patterns
---

# OpenHands

> [!abstract]
> OpenHands (formerly OpenDevin) is an open-source autonomous software-engineering agent that operates a full developer environment — shell, file editor, and browser — inside a sandboxed runtime. Where a diff-oriented tool like `[[Aider]]` edits files in a request/response loop, OpenHands runs a longer-horizon **agent event loop** that plans, executes commands, observes results, and self-corrects, making it closer to a `[[SWE-Agent-Style Agents|SWE-agent]]` than a code-completion surface.

## Architectural Core
The core is an **action/observation event stream**. The agent emits typed *Actions* (`CmdRunAction`, `FileEditAction`, `BrowseURLAction`, `MessageAction`); the runtime executes them and returns *Observations* (command output, file contents, page DOM). This stream is the agent's working memory — an explicit, replayable `[[Episodic Memory|episodic]]` log that drives a `[[ReAct Loop]]` of reason → act → observe. It is a direct implementation of the `[[Plan-and-Execute]]` and `[[Reflection & Reflexion]]` patterns over a real toolchain.

Execution is isolated in a container-backed runtime (a `[[Code Execution Sandboxes|sandbox]]`), so the agent can freely install dependencies, run tests, and mutate the filesystem without touching the host. State persistence rides on the workspace's git repo — commits and branches become the durable record, aligning with `[[Git-as-Memory]]` and `[[Git-Integrated Coding Agents]]`. A pluggable agent abstraction (CodeActAgent and others) lets you swap planning strategies without rewriting the runtime.

## Implementation & Orchestration
OpenHands is LLM-agnostic via LiteLLM, so any `[[OpenAI-Compatible Local Endpoints|OpenAI-compatible endpoint]]` — `[[vLLM]]`, `[[Ollama]]`, or hosted — drops in, and `[[Local Model Routing]]` can assign planner vs. executor models. Tools extend over the `[[Model Context Protocol]]`.

```toml
# config.toml — local model + containerized runtime
[llm]
model = "openai/qwen2.5-coder-32b-instruct"
base_url = "http://localhost:8000/v1"

[core]
runtime = "docker"
workspace_base = "./workspace"
```

Headless and CI modes let it run as an unattended `[[CI-CD Agent Workflows|CI agent]]` resolving GitHub issues end-to-end. Repo conventions load through `[[Repository Instructions]]` (e.g. a `.openhands` microagent / `AGENTS.md`).

> [!important]
> The autonomy that makes OpenHands powerful is also its scaling risk: an unbounded event loop can thrash — reinstall deps, re-run failing tests, drift off-task — burning tokens and wall-clock. Production use demands hard step/turn caps, a `[[Critic & Verifier Loop|verifier gate]]`, and `[[Human-in-the-Loop Escalation]]` on high-cost or destructive actions.

## Design Trade-offs
- **Autonomy vs. cost/latency:** multi-turn loops on hard tasks can run dozens of LLM calls; excellent for issue resolution, expensive for trivial edits better handled by `[[Aider]]` or `[[Cline]]`.
- **Sandbox overhead:** container startup and volume mounting add latency and ops burden vs. an in-process editor.
- **Failure modes:** loop non-termination, test-oracle gaming, and browser-action brittleness — cap turns and require green `[[Unit-Test Verification Loops|tests]]` as the exit condition.
- **Local-model ceiling:** long-horizon planning stresses weaker quantized models; reserve them for executor roles.

## References
- [OpenHands docs](https://docs.openhands.dev/overview/introduction)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)
- [ReAct paper](https://arxiv.org/abs/2210.03629)
- [Reflexion paper](https://arxiv.org/abs/2303.11366)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
