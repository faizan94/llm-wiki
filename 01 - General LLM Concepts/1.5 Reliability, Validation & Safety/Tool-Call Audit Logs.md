---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Reliability, Validation & Safety"
importance: "Very Important"
tags:
  - ai-architecture
  - observability
  - security
---

# Tool-Call Audit Logs

> [!abstract]
> Tool-Call Audit Logs are the append-only, tamper-evident record of every action an agent took: which tool, with what validated arguments, under whose identity, with what result, and whether it was approved. Where `[[Agent Tracing]]` exists to *debug* behavior, audit logs exist to *answer for* it — the forensic and compliance ledger of agent side effects.

## Architectural Core
An audit log is a security control, not a debugging aid, and its requirements differ accordingly: append-only, immutable, independently retained, and complete for the actions that carry risk. Each record captures the actor (agent/session/user on whose behalf it ran), the tool and its `[[Typed Function Calling|validated arguments]]`, the decision path (which `[[Tool Permission Boundaries|permission]]` and `[[Approval Policies|approval]]` were checked), the outcome, and a monotonic timestamp — enough to reconstruct *what was done* and *why it was allowed* long after the trace has been sampled away.

It sits at the tool-dispatch boundary, the same choke point where permission and approval are enforced, so the log is written *as part of* authorization rather than best-effort afterward. This co-location is what makes it trustworthy: an action that reaches a side effect necessarily left an audit record, because both happen in the same guarded dispatch path.

## Implementation & Orchestration
Emit a structured record at dispatch, before and after the effect, to an append-only sink (WORM store, `[[Git-as-Memory|git]]` history, or an immutable log service) separate from application logs.

```json
{
  "ts": "2026-07-01T14:22:09Z",
  "actor": {"agent": "billing-agent", "on_behalf_of": "user_92"},
  "tool": "refund_charge",
  "args": {"charge_id": "ch_88", "amount": 4200},
  "authz": {"permission": "billing.write", "approval": "human:ok:op_17"},
  "result": {"status": "ok"}, "trace_id": "tr_5f3"
}
```

Cross-reference `trace_id` to the full `[[Agent Tracing]]` span, and redact per `[[Secrets Isolation]]` so the audit trail is not itself a data-leak surface.

> [!important]
> For any agent that touches money, customer data, or production infrastructure, the audit log is the difference between "an agent did something and we can't say what" and a defensible, queryable record. It's the substrate for incident response, `[[Deterministic Guardrails|anomaly detection]]`, and the compliance story that lets autonomous agents operate in regulated environments at all.

## Design Trade-offs
| Axis | Audit Log | Agent Trace |
| --- | --- | --- |
| Purpose | Accountability / forensics | Debugging / optimization |
| Mutability | Append-only, immutable | Ephemeral, sampleable |
| Retention | Long, policy-driven | Short, cost-driven |
| Completeness | Must-log risky actions | Sampling acceptable |

- **Completeness vs. cost**: logging everything is expensive; scope mandatory audit to side-effecting/privileged tools and let read-only calls ride `[[Agent Tracing]]`.
- **Tamper-resistance**: an audit log an agent can edit is worthless — write to a sink outside the agent's `[[Tool Permission Boundaries|permission scope]]`.
- **Leakage**: arguments may contain PII/secrets; redact at write time, not query time.
- **Log-vs-effect ordering**: log intent pre-effect and outcome post-effect to survive crashes mid-action.

## References
- [NIST SP 800-92 — Log Management](https://csrc.nist.gov/pubs/sp/800/92/final)
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
