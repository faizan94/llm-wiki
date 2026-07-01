---
author: Faizan Khan
ecosystem: "GLM & Local Open-Weight"
category: "Open-Source Agent Frameworks"
importance: "Good to Have"
tags:
  - ai-architecture
  - infrastructure
  - local-inference
---

# Docker & Kubernetes Agent Execution

> [!abstract]
> Containerizing agent execution turns each agent run into a reproducible, resource-capped, network-scoped
> unit that Kubernetes can schedule, retry, and garbage-collect at fleet scale. It is how you take a
> single `[[Local Sandboxed Workspaces|sandboxed workspace]]` from one laptop to hundreds of concurrent,
> isolated agent jobs backed by shared open-weight inference.

## Architectural Core
Docker provides the isolation primitive — an image pinning the runtime, tools, and repo snapshot — while
Kubernetes provides the *lifecycle*: a `Job` (or short-lived `Pod`) per agent task, with requests/limits,
a `NetworkPolicy` for default-deny egress, and TTL-based cleanup. This elevates `[[Sandboxed Execution]]`
from a per-machine concern to a declarative, auditable control plane. Model inference is factored out into
a separate long-lived Deployment — a `[[vLLM]]` server exposing an `[[OpenAI-Compatible APIs|OpenAI-compatible]]`
endpoint — so many ephemeral agent pods share one warm GPU pool instead of each loading weights. State
that must survive a pod (checkpoints, exported diffs) lands in a PersistentVolume or object store, keeping
the agent container itself stateless and disposable. This is the substrate that mature
`[[Self-Hosted Agent Runners]]` and `[[OpenHands]]` deployments schedule onto.

## Implementation & Orchestration
Run each task as a `Job` with a hard active-deadline, mount only the repo slice, and route tool calls
through the pod's own boundary. Cut per-task working trees as `[[Git Worktrees for Parallel Agents|worktrees]]`
on a shared volume to avoid re-cloning.

```yaml
apiVersion: batch/v1
kind: Job
metadata: { name: agent-issue-482 }
spec:
  activeDeadlineSeconds: 1800     # hard wall-clock kill
  backoffLimit: 1
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: agent
          image: registry.local/swe-agent:pinned
          env: [{ name: OPENAI_BASE_URL, value: "http://vllm.infer.svc/v1" }]
          resources: { limits: { cpu: "4", memory: 8Gi } }
      # NetworkPolicy elsewhere: default-deny egress except the vLLM service
```

Feed completed jobs into `[[CI-CD Agent Workflows|CI/CD]]` so a green run opens a PR automatically.

> [!important]
> Separating the ephemeral agent Job from the persistent inference Deployment is the load-bearing pattern:
> it lets you scale agents horizontally against a fixed, warm GPU pool, so `[[Cost, Latency & Quality Tradeoffs|cost and latency]]`
> stay bounded even under a burst of concurrent `[[Long-Running Agent Environments|long-running]]` tasks.

## Design Trade-offs
- Pod cold-start (image pull, worktree checkout) adds seconds per task — mitigate with pre-pulled images and warm nodes.
- `NetworkPolicy` misconfiguration is the top silent isolation leak; audit egress via `[[Tool-Call Audit Logs]]`.
- GPU scheduling is coarse — an idle agent pod can pin a device unless inference is externalized to `[[vLLM]]`.
- Higher operational surface than `[[Local Sandboxed Workspaces|plain local sandboxes]]`, repaid by fleet-scale `[[Agent Tracing|traceability]]` and `[[Checkpoint, Rollback & Resume|recovery]]`.

## References
- [vLLM docs](https://docs.vllm.ai/)
- [OpenHands docs](https://docs.openhands.dev/overview/introduction)
- [Ollama docs](https://docs.ollama.com/api/introduction)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
