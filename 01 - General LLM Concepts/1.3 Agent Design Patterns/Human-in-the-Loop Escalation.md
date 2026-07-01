---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Agent Design Patterns"
importance: "Very Important"
tags:
  - ai-architecture
  - agent-patterns
  - safety
---

# Human-in-the-Loop Escalation

> [!abstract]
> Human-in-the-loop (HITL) escalation inserts a human decision point into an otherwise autonomous agent flow — for approval of a risky action, disambiguation of intent, or takeover when confidence drops. It is the release valve that lets you run agents with real side effects in production without granting them unbounded autonomy.

## Architectural Core
Escalation is a **conditional pause-and-yield in the control loop**. The agent runs until a trigger fires — a low-confidence signal, a destructive tool call, a policy match, or a step-budget breach — at which point the loop *suspends*, serializes its state, and emits a request for human input. The human's response is injected back as an observation (or an approval token) and execution resumes. Architecturally this demands durable state: the run must survive the arbitrary latency of a human reply, which is why HITL is tightly coupled to [[Checkpoint, Rollback & Resume]] and durable execution runtimes.

The trigger logic is the design surface. Triggers can be *static* (any call to `delete_*` requires approval), *policy-driven* via [[Approval Policies]] and [[Tool Permission Boundaries]], or *dynamic* (model-estimated uncertainty). This is where a [[ReAct Loop]] or [[Plan-and-Execute]] pipeline hands control to a person instead of guessing.

## Implementation & Orchestration
Model escalation as a first-class tool the agent can call, plus interceptors on high-risk tools.

```yaml
approval_policy:
  auto_allow:  [read_file, search, run_query_readonly]
  require_human: [write_prod_db, send_email, delete_*, transfer_funds]
  escalate_if:  { confidence_below: 0.6, step_budget_exceeded: true }
```

The runtime must persist the full transcript and pending call so a human can review context, then approve/edit/deny. In [[Claude Hooks]] and [[Codex Hooks]], a `PreToolUse` interceptor is the canonical enforcement point; [[Claude Permission Modes]] expose ask/allow/deny tiers directly. Route the request to a real channel (Slack, a review UI, a ticket) and record the decision in [[Tool-Call Audit Logs]] for compliance.

> [!important]
> HITL is what makes agent autonomy *tunable* rather than binary. The engineering goal is to escalate on exactly the right set of actions: escalate too little and you ship an unsupervised agent with `rm -rf` privileges; escalate too much and the human becomes a rubber-stamp bottleneck that destroys throughput. Calibrate the trigger set against observed failure modes, not fear.

## Design Trade-offs
| Axis | Aggressive escalation | Minimal escalation |
| --- | --- | --- |
| Safety | High | Low |
| Throughput / autonomy | Low | High |
| Human cognitive load | High (alert fatigue) | Low |

- Latency becomes unbounded — a run can stall for hours awaiting a human; requires durable, resumable state.
- Alert fatigue degrades safety: over-escalation trains reviewers to approve blindly. Tune with [[Deterministic Guardrails]] so only genuinely ambiguous cases reach a human.
- Complements but does not replace automated verification — pair with a [[Critic & Verifier Loop]] so humans see only what machines cannot adjudicate.

## References
- [Anthropic Claude Code hooks](https://code.claude.com/docs/en/hooks)
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
