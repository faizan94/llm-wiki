---
author: Faizan Khan
ecosystem: "GLM & Local Open-Weight"
category: "GLM & Z.ai"
importance: "Less Important"
tags:
  - ai-architecture
  - glm
  - agent-patterns
---

# GLM with Claude Code, Cline, Kilo & OpenCode

> [!abstract]
> Because GLM is served through an `[[GLM OpenAI-Compatible API]]`, agentic coding tools —
> `[[Claude Code]]`, `[[Cline]]`, `[[Kilo Code]]`, and `[[OpenCode]]` — can drive GLM as their model
> backend with only a base-URL, key, and model-name change. This lets an architect run a familiar
> agent harness against a cost-controlled or self-hosted GLM without swapping tooling.

## Architectural Core
Each of these tools is a harness — file access, a `[[Code Execution Sandboxes|sandbox]]`, a plan/act
loop, and a diff applier — sitting on top of an interchangeable model endpoint. GLM plugs into the
model slot via the OpenAI-compatible contract, contributing reasoning (`[[GLM Thinking Mode]]`,
`[[GLM Reasoning Effort]]`) and structured actions (`[[GLM Function Calling]]`) while the tool owns
state and verification. The tools differ in loop design — `[[Claude Code]]` and `[[OpenCode]]` are
CLI-first `[[Headless CLI Agents]]`; `[[Cline]]` and `[[Kilo Code]]` are IDE-embedded — but all
consume the same request shape, so GLM behaves as a drop-in core across them and supports the runs in
`[[GLM Long-Horizon Coding]]`.

## Implementation & Orchestration
Point the tool's OpenAI-compatible provider at Z.ai (or a self-hosted `[[vLLM]]` endpoint from
`[[GLM Open-Weight Deployment]]`). Environment or config-file overrides carry the base URL and model:

```bash
# Claude Code / OpenCode style: OpenAI-compatible base override
export OPENAI_BASE_URL="https://api.z.ai/api/paas/v4"
export OPENAI_API_KEY="$ZAI_KEY"
export OPENAI_MODEL="glm-4.6"
```

`[[Cline]]` and `[[Kilo Code]]` expose the same three fields in their provider settings UI. Combine
with `[[GLM Coding Plan Integrations]]` for predictable cost, and use `[[Model Routing]]` /
`[[Model Fallback]]` inside the harness to mix GLM with other models per task.

> [!tip]
> The harness, not the model, owns reliability — verification, `[[Tool Permission Boundaries]]`, and
> `[[Checkpoint, Rollback & Resume]]` live in `[[Claude Code]]`/`[[Cline]]`/`[[Kilo Code]]`/`[[OpenCode]]`.
> That separation is exactly what lets you swap GLM in behind the `[[GLM OpenAI-Compatible API]]`
> without changing how you review or gate agent actions.

## Design Trade-offs
- **Compatibility gaps** — a tool may assume vendor-specific behaviors (tool-choice modes, streaming
  chunking); validate GLM against the harness with `[[Evals]]`.
- **Feature exposure** — GLM-only flags ride on `extra_body`, which some tool configs do not surface;
  you may lose fine control over thinking/effort.
- **Cost vs. residency** — hosted GLM is easiest; self-hosted via `[[vLLM]]` keeps data in-boundary at
  higher ops cost.

## References
- [Z.ai GLM docs](https://docs.z.ai/guides/llm/glm-5.2)
- [Aider docs](https://aider.chat/docs/)
- [OpenHands docs](https://docs.openhands.dev/overview/introduction)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
