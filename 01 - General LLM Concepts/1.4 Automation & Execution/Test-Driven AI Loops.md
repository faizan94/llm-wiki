---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Automation & Execution"
importance: "Good to Have"
tags:
  - ai-architecture
  - verification
  - agent-patterns
---

# Test-Driven AI Loops

> [!abstract]
> A test-driven AI loop pins the *specification* as executable tests first, then lets the agent iterate
> code against those tests until they pass — the test suite is the objective function and the stop
> condition. It converts open-ended "make it work" into a bounded, verifiable search with a deterministic
> success signal, which is the single most effective guard against hallucinated correctness.

## Architectural Core
The loop is **write/obtain failing test → generate code → run tests → read failures → repair → repeat
until green**. The tests are the ground truth the model cannot argue with: an LLM can be confidently
wrong about whether code works, but a red test is unambiguous. This is a `[[ReAct Loop]]` whose
observation is the test runner's structured output and whose termination is a deterministic gate rather
than the model's self-assessment. Anchoring on tests *before* generation (rather than asking the model
to also write the tests it must pass) is what prevents the degenerate case where the agent weakens the
test to make it pass. It is the concrete mechanism behind `[[Unit-Test Verification Loops]]` and
`[[Critic & Verifier Loop]]`.

## Implementation & Orchestration
Freeze the tests, then loop generation against them inside a sandbox, committing each green state:

```python
freeze(tests)                                  # spec is fixed and untouchable
while True:
    result = run(tests)                        # in a Code Execution Sandbox
    if result.all_passed: break
    patch = agent.repair(result.failures)      # only the code may change
    apply(patch)
    if budget_exceeded(): escalate()           # Human-in-the-Loop Escalation
git.commit("green: N/N tests passing")         # checkpoint
```

Run inside `[[Code Execution Sandboxes]]`, checkpoint green states via `[[Git-as-Memory]]`, and slot the
loop into `[[CI-CD Agent Workflows]]` so it runs headless on every PR. Guard against the model editing the
spec with `[[Hooks]]` (block writes to the test files) and back it with `[[Golden Tests]]` and
`[[Lint & Typecheck Gates]]`. Pairs naturally with `[[Spec-Driven AI Development]]`, which produces the
tests upstream.

> [!important]
> Test-driven loops are what make agentic coding *trustworthy at scale*: they replace human review of
> every line with a deterministic gate, so you can let `[[Headless CLI Agents]]` run unattended and only
> escalate on failure. The entire reliability story hinges on the tests being the immutable spec — the
> moment the agent can edit them, the guarantee collapses.

## Design Trade-offs
- **Test quality ceiling**: the loop only guarantees what the tests assert; weak coverage → confidently
  wrong "green" code.
- **Overfitting to tests**: agent may hardcode to pass specific cases; use property/`[[Golden Tests]]` to
  broaden the target.
- **Iteration cost**: each cycle is a full model call + test run; cap the budget and escalate on stall.
- **Flaky tests poison the signal**: non-deterministic tests send the loop chasing ghosts — stabilize
  first.

## References
- [ReAct paper](https://arxiv.org/abs/2210.03629)
- [Aider — test-driven workflows](https://aider.chat/docs/usage/tips.html)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
