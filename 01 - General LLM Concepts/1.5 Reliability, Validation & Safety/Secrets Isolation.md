---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Reliability, Validation & Safety"
importance: "Good to Have"
tags:
  - ai-architecture
  - security
  - agent-patterns
---

# Secrets Isolation

> [!abstract]
> Secrets Isolation keeps credentials — API keys, tokens, DB passwords — out of the model's context and reach entirely: the agent references a secret by handle, and a trusted broker resolves it at the point of use, outside the LLM. The governing rule is that a token the model never sees is a token it can never leak, hallucinate into a log, or be tricked into exfiltrating.

## Architectural Core
The threat is specific to LLM systems: anything in the context window can be reproduced in an output, echoed into `[[Agent Tracing|traces]]`, or extracted by `[[Prompt Injection Defense|prompt injection]]`. So secrets must live *outside* the model's information boundary. The pattern is indirection: the agent works with opaque references (`{{secret:stripe_key}}`, a connection alias, a tool that "uses the payment credential") while the actual value is injected by a broker at the execution layer — a secrets manager, a proxy that attaches auth headers, or a `[[Sandboxed Execution|sandbox]]` with credentials mounted as environment/vault refs the agent can't read back.

This composes with `[[Tool Permission Boundaries]]`: not only does the model not hold the secret, the tool that *uses* it is itself permission-gated, so even a resolved credential is constrained to a narrow operation. The secret's blast radius is thus bounded by both isolation (model can't see it) and least-privilege (the operation it enables is scoped).

## Implementation & Orchestration
Never interpolate secrets into prompts. Resolve them in the tool layer via a manager (Vault, cloud KMS, SOPS) or an auth-injecting proxy, and scope tokens tightly.

```python
# BAD: secret enters context → leakable
prompt = f"call the API with key {STRIPE_KEY}"

# GOOD: agent passes a handle; broker attaches the real credential
def charge(amount, ref="secret:stripe"):     # tool signature
    key = vault.resolve(ref)                  # outside the model
    return stripe.charge(amount, api_key=key) # value never returns to LLM
```

Redact any secret-shaped strings before writing `[[Tool-Call Audit Logs]]` or traces, and scan agent-authored diffs for hard-coded credentials.

> [!tip]
> For agentic pipelines that read untrusted content, secrets isolation is what turns a prompt-injection *incident* into a *non-event*: even if an attacker convinces the agent to "print all credentials," there are none in scope to print. Pair it with short-lived, narrowly-scoped tokens so a leaked-at-use credential expires fast and does little.

## Design Trade-offs
- **Indirection overhead**: a broker/proxy adds a hop and operational surface — worth it for any real credential.
- **Resolution-time exposure**: the secret still exists at the moment of use; keep that window in trusted, non-logged code and never round-trip the value back to the model.
- **Scope discipline**: broad, long-lived tokens undercut the whole control — prefer per-task, short-TTL, least-privilege credentials.
- **Leak surfaces multiply**: traces, error messages, and stack dumps can all echo a secret — redaction must cover every sink, not just prompts.

## References
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [HashiCorp Vault](https://developer.hashicorp.com/vault/docs)
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
