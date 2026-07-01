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

# Integration-Test Verification Loops

> [!abstract]
> An Integration-Test Verification Loop verifies an agent's change against *real wired components* — database, message bus, external APIs, adjacent services — rather than isolated functions. It catches the failure class that unit tests structurally cannot see: contract mismatches, migration breakage, and cross-service side effects, at the cost of slower, statefully-messier runs.

## Architectural Core
Where `[[Unit-Test Verification Loops]]` exercise a single component with everything else mocked, the integration loop stands up a realistic slice of the system and asserts on behavior across boundaries. The oracle is still deterministic (assert on a DB row, an HTTP response, a published event), but the state space is larger and the environment must be provisioned and torn down each iteration — typically ephemeral containers, seeded fixtures, and network to stubbed or sandboxed dependencies.

The loop structure mirrors the unit case — generate → run → feed failures back — but each iteration is heavier and the failure signal is noisier (a red test could be the change, a fixture, or a flaky dependency). This places integration verification later in the agent's control flow: run the fast unit loop to convergence first, then gate the candidate through the integration loop before it reaches `[[Golden Tests]]` or a `[[Human-in-the-Loop Escalation|human reviewer]]`.

## Implementation & Orchestration
Provision the environment inside `[[Code Execution Sandboxes]]` or ephemeral containers, run in `[[CI-CD Agent Workflows|CI]]` as a stage after unit + `[[Lint & Typecheck Gates|lint/typecheck]]`, and expose the runner to the agent as a tool.

```yaml
integration-verify:
  services: [postgres:16, redis, wiremock]   # ephemeral, seeded
  steps:
    - migrate && seed fixtures
    - pytest tests/integration -q
    - assert: contract snapshots unchanged
  on_fail: feed trace back to agent (bounded retries)
```

Route external calls through stubs to keep the loop hermetic; log each run into `[[Agent Tracing]]` and `[[Tool-Call Audit Logs]]`.

> [!tip]
> Integration loops are where agents earn trust for changes that touch schemas, APIs, or infra. A unit-green patch that breaks a migration or a downstream contract is exactly the bug that reaches production undetected — this loop is the guard, and it pairs naturally with `[[Checkpoint, Rollback & Resume]]` so a bad integration run rolls back cleanly.

## Design Trade-offs
| Axis | Integration Loop | Unit Loop |
| --- | --- | --- |
| Failure classes caught | Cross-boundary, contracts, migrations | In-function logic |
| Iteration latency | High (provision + teardown) | Low |
| Flakiness surface | Large (network, timing, state) | Small |
| Setup/operational burden | Heavy | Light |

- **Environment drift**: fixtures that lag the real system give false greens — refresh seeds and pin dependency versions.
- **Cost per iteration** makes tight generate-run loops expensive; run integration less frequently than unit, often once per candidate rather than per edit.
- **Hermeticity**: real external calls introduce nondeterminism and quota/cost risk — stub aggressively and gate live calls behind `[[Tool Permission Boundaries]]`.

## References
- [Testcontainers](https://testcontainers.com/)
- [Martin Fowler — Integration Test](https://martinfowler.com/bliki/IntegrationTest.html)
- [OpenHands](https://docs.openhands.dev/overview/introduction)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
