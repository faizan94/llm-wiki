---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Agent Design Patterns"
importance: "Very Important"
tags:
  - ai-architecture
  - agent-patterns
  - self-improvement
---

# Reflection & Reflexion

> [!abstract]
> Reflection is the pattern of having a model critique its own output and revise; Reflexion formalizes this into a loop that converts failure signals into *verbal self-feedback* stored in memory and reinjected on the next attempt. Instead of updating weights, the agent updates its own working context — a lightweight, inference-time analog to reinforcement learning that measurably lifts success on multi-step tasks.

## Architectural Core
Reflexion introduces a **self-critique episode into the agent's state**. After an attempt, an evaluator (a heuristic, a test result, or an LLM judge) produces a reward or error signal. A reflection step turns that signal into natural-language lessons — "the query failed because the date filter was inclusive" — which are written to an [[Episodic Memory]] buffer. On the next trial, those reflections are prepended to context, biasing the policy away from the previous failure. The loop is: *act → evaluate → reflect → store → retry*.

This makes Reflexion a superset of a plain [[Critic & Verifier Loop]]: the verifier says *whether* it failed, reflection says *why* and *what to change*, and memory makes the lesson persist across attempts. It is the reasoning-side complement to a [[ReAct Loop]], which supplies the act/observe substrate.

## Implementation & Orchestration
Wire three roles — actor, evaluator, self-reflector — and a memory that survives across trials.

```python
memory = []                       # persistent verbal lessons
for trial in range(MAX_TRIALS):
    traj = actor(task, hints=memory)          # e.g. a ReAct rollout
    reward, signal = evaluator(traj)          # tests / evals / judge
    if reward >= threshold:
        return traj
    lesson = reflect(traj, signal)            # "why did this fail?"
    memory.append(lesson)                     # reinjected next trial
```

Ground `evaluator` in something objective wherever possible — [[Unit-Test Verification Loops]], [[Golden Tests]], or an [[Evals]] harness — so reflection learns from truth, not vibes. Keep the reflection memory bounded and [[Memory Pruning|pruned]] so it does not crowd the window. In coding agents this is the loop behind [[Test-Driven AI Loops]]: run tests, reflect on the traceback, edit, repeat.

> [!important]
> For scaling, the value of Reflexion is entirely gated by evaluator quality. A weak or sycophantic self-evaluator produces confident, wrong reflections that *entrench* errors. Anchor the reward signal in deterministic checks — [[Lint & Typecheck Gates]], test suites, [[Evals]] — before trusting an LLM to grade itself.

## Design Trade-offs
- Multiplies token and latency cost by the number of trials — a 3× retry budget is a 3× bill; cap trials hard.
- Only as good as the feedback signal; without objective grading it can amplify rather than correct mistakes.
- Reflection memory competes for context with the task itself — manage with [[Context Compaction]] and [[Memory Pruning]].
- Diminishing returns: most gains land in the first 1–2 reflections; beyond that, escalate via [[Human-in-the-Loop Escalation]].

## References
- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366)
- [ReAct paper](https://arxiv.org/abs/2210.03629)
- [OpenAI Evals](https://platform.openai.com/docs/guides/structured-outputs)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
