---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Agent Design Patterns"
importance: "Very Important"
tags:
  - ai-architecture
  - agent-patterns
  - reasoning
---

# ReAct Loop

> [!abstract]
> ReAct (Reason + Act) interleaves free-form reasoning traces with concrete tool actions in a single autoregressive loop: the model thinks, acts, observes the result, and thinks again. This tight thought-action-observation cycle grounds the model's reasoning in real environment feedback rather than a one-shot plan, making it the default control structure for interactive agents.

## Architectural Core
ReAct is a **feedback loop that folds observations back into the reasoning context** at every step. The state is the growing transcript: `[Thought → Action → Observation]*`. Control flow is a `while` loop owned by the orchestrator that terminates when the model emits a final answer (or a step/budget cap trips). Each `Action` is a [[Tool Calling & Function Calling]] invocation; each `Observation` is the tool result injected back into the window. Because reasoning and acting share one context, the model can *replan mid-task* — it sees a failed observation and adjusts, unlike a rigid [[Plan-and-Execute]] pipeline that commits its plan up front.

Sitting in a data pipeline, ReAct is the *online* decision layer: it decides which retrieval, query, or transformation to run next based on what the previous step actually returned. This makes it the natural host for [[Standard RAG]]-style retrieval-then-reason and for [[Semantic Search]] over intermediate results.

## Implementation & Orchestration
The orchestrator loop is deliberately thin — the intelligence lives in the model and the tool schemas.

```python
history = [system_prompt, user_task]
for step in range(MAX_STEPS):
    resp = model(history, tools=tool_schemas)   # emits Thought + tool_call
    if resp.final_answer:
        return resp.final_answer
    obs = dispatch(resp.tool_call)               # real code runs here
    history += [resp, obs]                        # observation folded back
raise StepBudgetExceeded
```

Wire `MAX_STEPS`, a wall-clock budget, and a no-progress detector as hard stops. Emit an [[Agent Tracing]] span per step so each Thought/Action/Observation is inspectable. Expose tools via [[Model Context Protocol]] so the same loop drives many backends. For long tasks, pair ReAct with [[Reflection & Reflexion]] to convert repeated failures into revised strategy, and with [[Context Compaction]] so the transcript does not overrun the window.

> [!tip]
> ReAct's superpower is *recovery*: because the model re-reads each observation, a well-instrumented loop self-corrects from transient tool errors. The failure to guard against is the **doom loop** — the model repeating the same failing action. Detect it by hashing recent (action, observation) pairs and escalate via [[Human-in-the-Loop Escalation]] when a cycle is detected.

## Design Trade-offs
- Latency and token cost scale linearly with step count; every observation permanently inflates the context, so deep tasks strain [[Context Window Budgeting]].
- Strong at *interactive, uncertain* tasks; wasteful for tasks with a knowable fixed plan — there, [[Plan-and-Execute]] or [[Hierarchical Task Decomposition]] amortize the reasoning cost.
- No built-in verification: a confidently wrong Thought executes just as readily as a correct one. Bolt on a [[Critic & Verifier Loop]] for high-stakes actions.
- Primary failure mode is the non-terminating doom loop — always cap steps and add [[Checkpoint, Rollback & Resume]] for expensive long runs.

## References
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
