---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Shared IDE Concepts"
importance: "Good to Have"
tags:
  - ai-architecture
  - ide-agents
  - refactoring
---

# Multi-File Refactoring

> [!abstract]
> Multi-File Refactoring is the agentic capability to execute a coordinated change across many files — rename a symbol through its call graph, migrate an API, extract a module — while preserving invariants. It is the flagship use case for `[[Agent Mode]]`, demanding whole-repo awareness from `[[Workspace Indexing]]` and a disciplined verify-as-you-go loop to keep the codebase compilable throughout.

## Architectural Core
A refactor is a graph transformation: the target symbol's definition, all references, and dependent types must change atomically to avoid a broken intermediate state. The agent first *scopes* the blast radius via `[[Semantic Search]]` plus symbol/`[[Codebase Knowledge Graphs|call-graph]]` traversal, then plans an ordered edit sequence (`[[Plan-and-Execute]]`), applies edits through the `[[Editor-State Synchronization|editor edit API]]`, and after each batch reads `[[AI Diagnostics]]` and runs the test suite to detect regressions. Control flow is a `[[Reflection & Reflexion|reflexive loop]]`: compile errors become the next observation, driving corrective edits. State that matters is the *set of touched files* and a rollback point, so a failed convergence can `[[Checkpoint, Rollback & Resume|roll back]]` cleanly.

## Implementation & Orchestration
The architect's job is to bound scope and enforce verification. Scope with `[[Metadata Filtering]]` (restrict retrieval to affected packages) and gate with tests.

```text
1. index → find all refs to `OldClient`  (symbol + semantic)
2. plan  → ordered edits: interface → impls → call sites → tests
3. apply → batch edit via host API
4. verify→ get_diagnostics + run tests
5. if red → reflect + repair; else checkpoint
```

For large migrations, split into a `[[Reviewer & Implementer Split]]` or delegate slices to `[[Specialist Subagents]]`. Expensive cross-repo changes can run headless in `[[CI-CD Agent Workflows|CI]]` rather than interactively.

> [!important]
> For scaling, the defining risk is the *broken intermediate state*: a partial rename leaves the repo uncompilable and every subsequent `[[AI Diagnostics|diagnostic]]` becomes noise, derailing the loop. Order edits so the tree stays green (or fails loudly at known points), checkpoint aggressively, and treat a red build after a batch as a hard stop — not a signal to keep editing.

## Design Trade-offs
| Axis | Agent refactor | Deterministic IDE refactor (LSP rename) |
| --- | --- | --- |
| Scope | Semantic, fuzzy, cross-language | Exact, symbol-bound |
| Safety | Needs test gating | AST-guaranteed |
| Reach | Handles intent, not just syntax | Limited to what the LSP models |

- Prefer the language server's deterministic rename when it can express the change — reserve the agent for semantic migrations it cannot.
- Failure mode: token blow-up on wide blast radius — scope via `[[Workspace Indexing]]`, don't dump the repo.
- Operational burden: large diffs demand strong `[[PR Description Instructions]]` and human review.

## References
- [Cursor rules](https://cursor.com/docs/rules)
- [ReAct paper](https://arxiv.org/abs/2210.03629)
- [Reflexion paper](https://arxiv.org/abs/2303.11366)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
