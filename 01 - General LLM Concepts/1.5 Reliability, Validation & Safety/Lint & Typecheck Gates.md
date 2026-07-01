---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Reliability, Validation & Safety"
importance: "Good to Have"
tags:
  - ai-architecture
  - verification
  - agent-patterns
---

# Lint & Typecheck Gates

> [!abstract]
> Lint and typecheck gates are the cheapest, fastest deterministic verifier in an agent's loop: static analysis (ruff/eslint) and type checking (mypy/tsc/pyright) run in milliseconds-to-seconds and reject broken code before any test executes. They catch syntax errors, undefined names, type mismatches, and unused imports that LLM-generated edits routinely introduce — a first line of defense that shifts failures left.

## Architectural Core
These gates operate purely on source, no execution required — they parse the AST and reason about types and lint rules. In an agent's control flow they sit *before* `[[Unit-Test Verification Loops]]`: there's no point spinning up a test run for code that won't even import. The value is signal quality per unit cost — a type error names the exact file, line, and mismatch, which is high-density feedback an agent can act on directly, and it's deterministic (no flakiness) and near-instant.

Type checking in particular closes a gap the model is bad at: LLMs confidently call methods that don't exist, pass the wrong shape, or ignore `None`. A static type gate turns those hallucinated APIs into a hard failure at the boundary, complementing the runtime enforcement of `[[Pydantic & Zod Validation]]` and `[[Typed Function Calling]]` with a compile-time layer.

## Implementation & Orchestration
Expose the linter/type checker as an agent tool and run the identical command as a required `[[CI-CD Agent Workflows|CI]]` gate, so local agent loops and the merge gate agree. Order gates cheapest-first.

```bash
# fastest → slowest; short-circuit on first failure
ruff check . && mypy --strict src/ \
  && pytest -q                     # only if static gates pass
```

Feed the checker's structured output straight back into the agent context, and enforce the same commands via `[[Hooks]]` on pre-commit so an agent can't sidestep them.

> [!tip]
> For autonomous coding agents, a strict typecheck gate is disproportionately effective: it's the single fastest way to kill the "calls a nonexistent method" and "wrong argument shape" failure modes that dominate LLM code edits, and it does so before a single expensive test or `[[Sandboxed Execution|sandbox]]` run is spent.

## Design Trade-offs
- **Strictness vs. friction**: maximal type strictness catches more but can trap an agent in fixable-but-noisy errors; tune rules to the codebase's real invariants.
- **False confidence**: green lint/types means *well-formed*, not *correct* — it says nothing about behavior, which is why it gates rather than replaces `[[Unit-Test Verification Loops]]` and `[[Evals]]`.
- **Suppression abuse**: agents love to silence errors with `# type: ignore` / `eslint-disable` — diff-guard suppressions or ban them in agent-authored diffs.
- **Config drift** between local and CI produces "works for the agent, fails in CI" — pin one shared config.

## References
- [Ruff](https://docs.astral.sh/ruff/)
- [mypy](https://mypy.readthedocs.io/en/stable/)
- [TypeScript — tsc](https://www.typescriptlang.org/docs/handbook/compiler-options.html)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
