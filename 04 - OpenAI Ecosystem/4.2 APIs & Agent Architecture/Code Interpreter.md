---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "APIs & Agent Architecture"
importance: "Good to Have"
tags:
  - ai-architecture
  - sandboxing
  - openai
---

# Code Interpreter

> [!abstract]
> Code Interpreter is a hosted `[[Built-in Tools|built-in]]` that gives the `[[Responses API]]` a
> sandboxed Python runtime: the model writes code, executes it, reads the result, and iterates — turning
> a language model into a computational agent for data analysis, file transforms, and math it cannot do
> reliably in-weights. It is OpenAI's managed instance of the generic `[[Code Execution Sandboxes]]`
> pattern.

## Architectural Core
The tool exposes a stateful, ephemeral container with a filesystem and common libraries. The model
emits code, the sandbox runs it, and stdout/errors/artifacts are fed back — a tight
generate-execute-observe loop that is the `[[ReAct Loop]]` applied to computation. Crucially, execution
is *grounded*: instead of hallucinating a sum over a CSV, the model runs `pandas` and reads the true
answer. State (variables, uploaded files) persists across turns within a session, so multi-step
analyses compose. This is the same isolation posture as `[[Sandboxed Execution]]` — untrusted,
model-generated code confined away from your infrastructure.

## Implementation & Orchestration
Enable the tool and, for data workflows, attach input files; retrieve generated artifacts (charts,
transformed datasets) from the output items. Combine with `[[File Search Tool]]` for retrieval-plus-compute
pipelines and `[[Structured Outputs]]` to return typed results.

```json
{ "model": "gpt-5.1",
  "tools": [{ "type": "code_interpreter", "container": { "type": "auto" } }],
  "input": "Fit a trend line to sales.csv and return slope and R²." }
```

> [!important]
> For data engineering, Code Interpreter converts probabilistic reasoning into deterministic
> computation — the antidote to arithmetic and aggregation hallucination. But hosted execution means the
> user's data enters OpenAI's sandbox; for sensitive pipelines, a self-run `[[Code Execution Sandboxes]]`
> behind `[[Model Context Protocol|MCP]]` keeps data in your perimeter.

## Design Trade-offs
- Grounded compute vs. data residency: powerful, but files leave your environment.
- Ephemeral sessions can expire mid-task — persist artifacts you need for `[[Checkpoint, Rollback & Resume]]`.
- Arbitrary code execution demands `[[Tool Permission Boundaries]]` and `[[Approval Policies]]`, since
  the model can generate anything the sandbox allows.
- Latency and cost per container spin-up; avoid trivial calls that don't need execution.

## References
- [OpenAI Agents Guide](https://developers.openai.com/api/docs/guides/agents)
- [OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
