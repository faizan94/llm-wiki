---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Automation & Execution"
importance: "Good to Have"
tags:
  - ai-architecture
  - automation
  - agent-patterns
---

# AutoResearch

> [!abstract]
> AutoResearch is closed-loop experiment automation: an agent proposes a hypothesis, implements the
> change, runs the experiment, reads the metric, and feeds the result back into the next proposal —
> iterating the full scientific loop with no human in the inner cycle. Karpathy's `autoresearch` framing
> makes the agent the *experimenter*, not just the coder.

## Architectural Core
The pattern closes the loop **hypothesis → implement → run → measure → update** entirely in code, with an
*objective metric* as the fitness signal. This is `[[Reflection & Reflexion]]` scaled to whole
experiments: the observation isn't a test's pass/fail but a scalar (accuracy, loss, latency, cost), and
the agent's memory of what it already tried is the search state. Because the loop can run for many
iterations, durable state is mandatory — each trial is a commit (`[[Git-as-Memory]]`) with its config
and result, so the agent can compare runs, avoid re-trying dead ends, and resume. It is effectively a
hill-climb over a program's design space where the LLM is the mutation/proposal operator and the metric
is selection pressure.

## Implementation & Orchestration
Wrap a measurable target in a loop that logs every trial to durable memory and forks the search across
`[[Git Worktrees for Parallel Agents|worktrees]]`:

```python
best = baseline
for trial in range(N):
    hyp   = agent.propose(history)                 # LLM = mutation operator
    apply(hyp); metric = run_experiment()          # in a sandbox, isolated
    git.commit(f"trial {trial}: {hyp} -> {metric}")# durable trial record
    history.append((hyp, metric))
    best = max(best, metric)
```

Run trials in `[[Code Execution Sandboxes|sandboxes]]`, parallelize the search across worktrees, and
grade outcomes with `[[Evals]]`-style harnesses so the metric is trustworthy. The loop is the same
engine as `[[Test-Driven AI Loops]]` but optimizing a continuous objective instead of a binary gate;
kick it off unattended via `[[Scheduled Automations]]`.

> [!tip]
> The make-or-break element is the *metric*. A cheap, fast, and faithful objective turns AutoResearch
> into a genuine optimizer; a slow or gameable one turns it into an expensive random walk. Invest in a
> reliable eval harness before you scale iterations — the loop is only as smart as its fitness function.

## Design Trade-offs
- **Compute cost**: many trials × full experiment runs is expensive; use cheap proxies to prune before
  full runs.
- **Metric gaming / reward hacking**: the agent optimizes the number, not the intent — validate winners
  out-of-distribution.
- **Search efficiency**: naive iteration wastes budget; give the agent prior history so it climbs, not
  wanders.
- **Reproducibility**: seed control and per-trial `[[Git-as-Memory]]` records are required to trust results.

## References
- [Karpathy AutoResearch](https://github.com/karpathy/autoresearch)
- [Reflexion paper](https://arxiv.org/abs/2303.11366)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
