---
author: Faizan Khan
ecosystem: "GLM & Local Open-Weight"
category: "GLM & Z.ai"
importance: "Good to Have"
tags:
  - ai-architecture
  - glm
  - agent-patterns
---

# GLM Long-Horizon Coding

> [!abstract]
> Long-horizon coding is GLM's ability to sustain a coherent, multi-step engineering task — clone,
> plan, edit across dozens of files, run tests, read failures, and iterate — over hundreds of turns
> without losing the thread. Z.ai's GLM coding checkpoints are explicitly RL-trained on agent
> trajectories, which is what separates "autocomplete" from an agent that can close a real ticket.

## Architectural Core
Horizon length is bounded by three things: context capacity, state fidelity, and error accumulation.
GLM addresses the first with the 1M-token regime (`[[GLM 1M-Context Workflows]]`,
`[[Long-Context Scaling]]`) so a large working set of files, diffs, and test logs stays resident.
The second and third are agent-harness responsibilities: the model only stays on-task if the loop
feeds it faithful tool results and prunes stale context. Under the hood the model emits a
plan-then-act trajectory that maps cleanly onto a `[[ReAct Loop]]` or `[[Plan-and-Execute]]` pattern,
with `[[GLM Thinking Mode]]` supplying the deliberation step between observations.

## Implementation & Orchestration
Long-horizon runs need explicit durability, not just a big context window. Layer:

- **Checkpointing** — persist plan + file state per step so a crash resumes, not restarts
  (`[[Checkpoint, Rollback & Resume]]`, `[[Git-as-Memory]]`).
- **Compaction** — summarize completed sub-tasks out of the live window (`[[Context Compaction]]`,
  `[[Context Window Budgeting]]`) before the 1M budget is spent.
- **Verification gates** — a `[[Critic & Verifier Loop]]` or `[[Test-Driven AI Loops]]` step so errors
  are caught within a few turns rather than compounding.

```yaml
loop:
  model: glm-4.6
  max_steps: 300
  checkpoint_every: 1        # git commit per accepted diff
  verify: pytest -q          # gate before continuing
  compact_when_tokens_gt: 700000
```

> [!important]
> The failure mode of long-horizon agents is *silent drift*: the model confidently continues on a
> plan that diverged 40 turns ago. Anchor it with periodic re-grounding — re-read the spec
> (`[[Spec-Driven AI Development]]`) and re-run tests — so `[[GLM Reasoning Effort]]` is spent on the
> real state, not a hallucinated one.

## Design Trade-offs
- **Context cost scales with horizon** — every retained turn is re-attended; compaction trades a small
  summarization cost for a large per-turn saving.
- **Autonomy vs. control** — more steps between `[[Human-in-the-Loop Escalation]]` checkpoints means
  higher throughput but larger blast radius on a bad plan.
- **Verification latency** — running the full suite each turn is safest but slow; gate on affected tests.

## References
- [Z.ai GLM docs](https://docs.z.ai/guides/llm/glm-5.2)
- [ReAct paper](https://arxiv.org/abs/2210.03629)
- [Reflexion paper](https://arxiv.org/abs/2303.11366)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
