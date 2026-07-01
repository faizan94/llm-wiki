---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Automation & Execution"
importance: "Less Important"
tags:
  - ai-architecture
  - automation
  - agent-patterns
---

# Monitors & Recurring Checks

> [!abstract]
> A monitor is a scheduled agent whose job is *evaluation, not production*: it polls a source on a
> cadence, compares observed state against expected state, and fires an action only when a condition is
> met — a drift, a regression, a new event. It applies LLM judgment to signals that are too fuzzy for a
> plain threshold alert.

## Architectural Core
Structurally a monitor is a `[[Scheduled Automations|scheduled automation]]` with a **conditional gate**:
`observe → evaluate(condition) → act|noop`. The differentiator is the evaluation step — the agent reasons
over semi-structured signals (log deltas, a changed page, PR review comments, metric shifts) where a
regex or numeric threshold would be brittle, and decides whether the condition is genuinely tripped. To
avoid alert fatigue it must be **stateful across runs**: it remembers the last-seen baseline (a hash, a
watermark, a prior snapshot) so it fires on *change*, not on every poll. This makes idempotency and
debounce first-class concerns.

## Implementation & Orchestration
Define the source, the cadence, and the condition; persist the baseline between runs:

```yaml
monitor: prod-error-budget
schedule: "*/15 * * * *"
observe: "query logs: 5xx rate last 15m vs 7-day baseline"
condition: "LLM-judge: is this a real regression, not a known flaky deploy?"
on_true: [ "page:oncall", "open:incident" ]
state: { store: "git", key: "monitors/error-budget.baseline" }
```

Anchor the baseline in `[[Git-as-Memory]]` or a small state store, gate any remediating action behind
`[[Approval Policies]]`, and route genuine ambiguity to `[[Human-in-the-Loop Escalation]]`. Pair the
evaluation step with `[[Evals]]`-style rubrics so the "is this tripped?" judgment is measured, not
vibes. Runs execute as `[[Headless CLI Agents|headless agents]]` and log to `[[Tool-Call Audit Logs]]`.

> [!important]
> The scaling risk with LLM monitors is **false-positive amplification**: a slightly over-eager judge
> firing every 15 minutes trains humans to ignore it. Tune the condition against a labeled set, add
> debounce/hysteresis, and require a *sustained* signal before paging — precision matters more than
> recall for anything that wakes a human.

## Design Trade-offs
- **Precision vs. recall**: aggressive conditions catch more but page more; err toward precision for
  human-facing alerts.
- **Polling cost**: frequent LLM evaluation is expensive; use a cheap deterministic pre-filter, invoke
  the model only when the pre-filter trips.
- **State drift**: a stale baseline mutes real alerts; refresh baselines deliberately.
- **Cascade risk**: an auto-remediating monitor can worsen an incident — keep destructive actions gated.

## References
- [Prometheus alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
- [Reflexion paper](https://arxiv.org/abs/2303.11366)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
