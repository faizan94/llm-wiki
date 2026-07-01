---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "ChatGPT Product Extensions"
importance: "Less Important"
tags:
  - ai-architecture
  - sandboxing
  - openai
---

# Advanced Data Analysis

> [!abstract]
> Advanced Data Analysis (formerly "Code Interpreter" in ChatGPT) is a sandboxed Python runtime the model
> can write to and execute inside a conversation, with file upload/download and stateful session variables.
> It is the ChatGPT-product surface of the API's [[Code Interpreter]] tool — a [[Code Execution Sandboxes|code-execution sandbox]]
> that turns the model from a text generator into an agent that runs, inspects, and iterates on real code.

## Architectural Core
Under the hood this is an ephemeral, network-isolated container executing model-generated Python against a
persistent kernel for the session's lifetime. The model operates a [[ReAct Loop]]: generate code →
execute → observe stdout/stderr/plots → correct → repeat, using execution results as ground truth rather
than reasoning in the blind. Uploaded files land on the container filesystem; the kernel holds variable
state across cells within the session but is destroyed afterward — so this is [[Working Memory]], not a
[[Long-Term Memory Stores|durable store]]. The [[Sandboxed Execution]] boundary (no outbound network,
resource caps, ephemeral disk) is the security-critical layer: the model runs arbitrary code, so isolation
is what makes it safe. It sits mid-pipeline as a *compute* tool the model calls, architecturally identical
to the API's [[Code Interpreter]] exposed via [[Built-in Tools]].

## Implementation & Orchestration
In the product it is toggle-on; the architecturally interesting form is the programmatic [[Code Interpreter]]
tool on the [[Responses API]], where the same sandbox is a callable [[Built-in Tools|Built-in Tool]] within an agent loop.

```python
# programmatic equivalent: Code Interpreter as a Responses API tool
client.responses.create(
    model="gpt-...",
    tools=[{"type": "code_interpreter"}],
    input="Load sales.csv, compute weekly cohort retention, plot it.",
)
```

The execute-observe-correct loop pairs naturally with [[Unit-Test Verification Loops]] and
[[Test-Driven AI Loops]]: let the model write code, *run it*, and self-correct against real errors instead
of hallucinated output. Keep the sandbox strictly network-isolated and enforce [[Tool Permission Boundaries]]
and [[Secrets Isolation]] — treat generated code as untrusted.

> [!tip]
> The step-change is grounding: a model that can *execute* replaces plausible-looking numeric answers with
> verified ones. Wire the sandbox into a [[Critic & Verifier Loop]] so numerical and data-manipulation
> claims are checked by running code, not asserted — the highest-leverage reliability upgrade for
> data-engineering tasks.

## Design Trade-offs
- **Latency + cost:** each execution adds container round-trips inside the turn; cache results where possible.
- **Ephemerality:** session state and files vanish afterward — persist deliberately to [[OpenAI Vector Stores]] or your store.
- **Isolation limits:** no network by design, so it cannot hit live warehouses; move heavy pipelines to real infra.
- **Security:** arbitrary code execution demands hardened [[Sandboxed Execution]]; never relax the network/FS boundary.

## References
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [OpenAI function calling](https://platform.openai.com/docs/guides/function-calling)
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
