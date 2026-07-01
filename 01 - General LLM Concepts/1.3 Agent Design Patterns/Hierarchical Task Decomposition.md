---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Agent Design Patterns"
importance: "Good to Have"
tags:
  - ai-architecture
  - agent-patterns
  - planning
---

# Hierarchical Task Decomposition

> [!abstract]
> Hierarchical task decomposition recursively breaks a goal into subgoals, and subgoals into concrete actions, forming a tree the agent walks depth- or breadth-first. It manages complexity by keeping each reasoning step small and local, letting large multi-stage tasks stay within a window that a flat [[Plan-and-Execute]] plan would overflow.

## Architectural Core
The pattern maintains a **task tree as explicit state**: internal nodes are subgoals, leaves are executable actions. Control flow is a traversal — expand a node into children when it is too coarse to execute, execute a leaf directly, propagate results upward. Each level only needs the context of its parent and children, so the *active* window at any node is bounded regardless of total task size. This is the structural generalization of [[Plan-and-Execute]] to arbitrary depth, and it maps cleanly onto a [[Multi-Agent Coordinator]] where each subtree is handed to a fresh [[Specialist Subagents|subagent]].

Because the tree is materialized, partial progress is addressable: a failed leaf can be retried or replanned without discarding sibling subtrees — the basis for granular [[Checkpoint, Rollback & Resume]].

## Implementation & Orchestration
Represent the tree as data and drive expansion with a bounded recursion.

```python
def solve(node, depth=0):
    if depth > MAX_DEPTH or is_atomic(node):
        return execute(node)                 # leaf → tool call
    subgoals = planner.decompose(node)       # expand one level
    return synthesize(node, [solve(s, depth+1) for s in subgoals])
```

Cap `MAX_DEPTH` and node count to prevent runaway expansion — unbounded decomposition is this pattern's version of the [[ReAct Loop]] doom loop. Emit each node as an [[Agent Tracing]] span so the tree is inspectable. For parallelizable siblings, dispatch them concurrently through the coordinator; for a strict pipeline, serialize with a [[Planner & Executor Split]]. Gate leaves with side effects behind [[Approval Policies]].

> [!tip]
> Decomposition is the primary weapon against context-window pressure on long-horizon tasks. Instead of one 200k-token monolithic plan, you hold a small active frontier and let completed subtrees compact into summaries. This is why long-horizon coding and research agents (e.g. [[AutoResearch]]) lean on it — the alternative is a window that fills before the task finishes.

## Design Trade-offs
- Decomposition quality is decisive: a bad top-level split cascades into wasted work across the whole subtree.
- Over-decomposition shreds a simple task into needless nodes, each paying planning overhead — tune granularity.
- Cross-subtree dependencies break the clean tree abstraction and force shared state or an [[Agent Handoff]].
- Error propagation and result synthesis at internal nodes are non-trivial; a [[Critic & Verifier Loop]] per level helps catch drift early.

## References
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [Karpathy AutoResearch](https://github.com/karpathy/autoresearch)
- [ReAct paper](https://arxiv.org/abs/2210.03629)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
