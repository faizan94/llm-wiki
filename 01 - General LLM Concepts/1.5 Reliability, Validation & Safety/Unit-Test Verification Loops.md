---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Reliability, Validation & Safety"
importance: "Very Important"
tags:
  - ai-architecture
  - verification
  - agent-patterns
---

# Unit-Test Verification Loops

> [!abstract]
> A Unit-Test Verification Loop closes the agent's control loop with an executable oracle: the model writes or edits code, the runtime runs the unit suite, and the pass/fail result (with failing assertions and stack traces) is fed back as context for the next iteration. It turns a one-shot generation into a self-correcting loop where the test suite — not the model's self-assessment — decides "done".

## Architectural Core
This is `[[Reflection & Reflexion|reflexion]]` grounded in a deterministic signal. The state machine is: generate/patch → execute tests in a `[[Sandboxed Execution|sandbox]]` → parse the result → if red, inject the failure trace and loop; if green, exit or escalate. The critical property is that the verifier is *external and deterministic* — unlike an `[[Critic & Verifier Loop|LLM critic]]`, a passing unit test is objective evidence, so the loop cannot convince itself it succeeded. This is the engine behind `[[Test-Driven AI Loops]]`: write the test first, let the agent iterate until green.

The loop must be bounded — a max-iteration counter and a `[[Checkpoint, Rollback & Resume|checkpoint]]` before each edit prevent runaway token spend and let you roll back a regression-introducing patch. Test output is the highest-signal context you can give a coding agent: a failing assertion names the exact expected-vs-actual gap far more precisely than any natural-language instruction.

## Implementation & Orchestration
Wire the test runner as a first-class tool via `[[Typed Function Calling]]` or `[[Model Context Protocol|MCP]]`, executed inside `[[Code Execution Sandboxes]]`, and run the same suite as a `[[Lint & Typecheck Gates|gate]]` in `[[CI-CD Agent Workflows|CI]]`.

```python
for attempt in range(MAX_ITERS):
    apply_patch(agent_edit)                 # checkpoint first
    result = sandbox.run("pytest -q --tb=short")
    if result.exit_code == 0:
        break
    context += format_failures(result.stdout)   # feed red back in
```

Pair with `[[Pydantic & Zod Validation]]` assertions so schema violations surface as ordinary test failures, and stream each iteration into `[[Agent Tracing]]`.

> [!important]
> This loop is what makes coding agents *trustworthy at scale*: a green suite is a hard gate that no amount of confident-sounding model output can bypass. It converts "the agent thinks it fixed the bug" into "the regression test that reproduced the bug now passes" — the single highest-leverage reliability pattern for autonomous code changes.

## Design Trade-offs
- **Coverage is the ceiling**: the loop only verifies what the tests assert — an agent can pass a weak suite while breaking untested behavior. Complements, not replaces, `[[Integration-Test Verification Loops]]` and `[[Evals]]`.
- **Reward hacking**: an agent may "fix" a failing test by weakening the assertion or hard-coding the expected value — freeze the test files or diff-guard them.
- **Cost/latency per iteration**: each loop is a full model call plus a test run; cap iterations and cache unchanged results.
- **Flaky tests poison the signal**: non-deterministic tests make the oracle lie — quarantine flakies before handing the suite to an agent.

## References
- [Reflexion (Shinn et al.)](https://arxiv.org/abs/2303.11366)
- [Aider — Automated Testing](https://aider.chat/docs/)
- [OpenHands](https://docs.openhands.dev/overview/introduction)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
