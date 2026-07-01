---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Reliability, Validation & Safety"
importance: "Very Important"
tags:
  - ai-architecture
  - security
  - agent-patterns
---

# Approval Policies

> [!abstract]
> Approval Policies define which agent actions require a human to sign off before they execute — the codified boundary between what an agent may do autonomously and what demands a person in the loop. They convert `[[Human-in-the-Loop Escalation]]` from an ad-hoc interrupt into a declarative, risk-tiered rule set enforced at the tool-dispatch layer.

## Architectural Core
An approval policy is a predicate over a proposed action — tool, arguments, resource, blast radius, provenance — that resolves to `auto`, `approve`, or `deny`. It sits at the same dispatch choke point as `[[Tool Permission Boundaries]]`, but expresses a different axis: permissions decide *whether the agent may ever* do X; approval decides *whether it may do this specific X right now without a human*. Low-risk, reversible actions (read a file, run tests) flow through automatically; high-risk, irreversible ones (deploy, delete, move money, `git push --force`) pause and route to an approver.

The control flow gates the effect, not the plan: the agent proposes the fully-formed, `[[Typed Function Calling|typed]]` call; the policy evaluates it; if approval is required, execution suspends (via `[[Checkpoint, Rollback & Resume|checkpoint]]`) until a human approves, edits, or rejects. Risk-tiering is the key design lever — too many approvals and the agent isn't autonomous; too few and it's unsafe.

## Implementation & Orchestration
Express policy declaratively keyed on action risk and reversibility, and enforce it at dispatch alongside permissions. Surfaces like `[[Claude Permission Modes]]` and the `[[Agents SDK]]` expose approval hooks.

```yaml
approval:
  auto:    [fs.read, tests.run, lint.run]        # reversible, low-risk
  approve:                                        # human sign-off required
    - deploy.*
    - db.delete
    - payments.transfer
    - shell.exec: { when: "irreversible || prod" }
  deny:    [secrets.read]
escalate_to: on_call_engineer
```

Record the proposed call, the decision, and the approver identity in `[[Tool-Call Audit Logs]]`; surface the pending action with full `[[Agent Tracing|trace context]]` so the human decides with the same information the agent had.

> [!important]
> Approval policies are how you dial an agent's autonomy without an all-or-nothing choice. They let low-risk work run unattended at machine speed while forcing a human checkpoint exactly where a mistake or a `[[Prompt Injection Defense|hijack]]` would be costly and irreversible — the practical mechanism that makes semi-autonomous agents deployable in production.

## Design Trade-offs
- **Autonomy vs. safety**: the whole design is tuning this dial; miscalibration either drowns humans in prompts or waves through the dangerous 1%.
- **Approval fatigue**: too many low-value prompts train approvers to rubber-stamp — reserve gates for genuinely risky actions and batch where safe.
- **Reversibility as the axis**: gate on whether an action can be undone, not just its nominal label — a "write" to prod config is riskier than its name implies.
- **Latency of human response** stalls the loop; provide timeouts with safe defaults (deny) and async approval channels.

## References
- [Anthropic Claude Code — Permission Modes](https://code.claude.com/docs/en/memory)
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
