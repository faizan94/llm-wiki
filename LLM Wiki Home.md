---
author: Faizan Khan
ecosystem: "Vault Root"
category: "Map of Content"
importance: "Very Important"
tags:
  - ai-architecture
  - moc
  - index
---

# 🧠 LLM & Agentic Engineering Wiki — Home

> [!abstract]
> Master **Map of Content (MOC)** for a production-grade knowledge base on LLM development, agent
> architecture, retrieval/memory systems, and the tooling ecosystems (Claude, IDE-native, OpenAI, GLM/local).
> Every concept below is an atomic note. Shared concepts (e.g. `[[AGENTS.md]]`, `[[Model Context Protocol]]`,
> `[[Ollama]]`) are single canonical notes linked from every ecosystem that uses them.

> [!tip] How to read the priority badges
> 🔴 **Very Important** — core architecture, learn/deploy first · 🟡 **Good to Have** — high-leverage
> specialization · ⚪ **Less Important** — surface-specific or niche. Priorities mirror the source taxonomy.

---

## 1 · General LLM Concepts

### 1.1 Context, Instructions & Project Knowledge
- [[AGENTS.md]] 🔴
- [[CLAUDE.md]] 🔴
- [[copilot-instructions.md]] 🔴
- [[.cursor rules directory]] 🟡
- [[.claude rules directory]] ⚪
- [[.instructions.md]] ⚪
- [[llms.txt]] 🟡
- [[llms-full.txt]] 🟡
- [[LLM Wiki Pattern]] 🟡
- [[Prompt Files]] 🟡
- [[Reusable Agent Skills]] 🟡
- [[Directory-Scoped Instruction Loading]] ⚪
- [[Context Compaction]] 🟡
- [[Context Window Budgeting]] 🟡
- [[Project-Specific System Files]] ⚪
- [[Global User-Level Instructions]] ⚪
- [[Organization-Level Instructions]] ⚪

### 1.2 Knowledge, Retrieval & Memory
- [[Standard RAG]] 🔴
- [[Vector Databases]] 🔴
- [[Embeddings]] 🔴
- [[Semantic Search]] 🟡
- [[Hybrid Search]] 🟡
- [[Knowledge Graphs]] 🔴
- [[GraphRAG]] 🔴
- [[Codebase Knowledge Graphs]] 🔴
- [[Semantic Memory]] 🟡
- [[Episodic Memory]] 🟡
- [[Procedural Memory]] 🟡
- [[Working Memory]] 🟡
- [[Long-Term Memory Stores]] 🟡
- [[Entity Resolution]] ⚪
- [[Metadata Filtering]] ⚪
- [[Source Provenance]] ⚪
- [[Memory Pruning]] ⚪
- [[Memory Refresh & Drift Detection]] ⚪

### 1.3 Agent Design Patterns
- [[Tool Calling & Function Calling]] 🔴
- [[ReAct Loop]] 🔴
- [[Plan-and-Execute]] 🔴
- [[Reflection & Reflexion]] 🔴
- [[Human-in-the-Loop Escalation]] 🔴
- [[Multi-Agent Coordinator]] 🟡
- [[Specialist Subagents]] 🟡
- [[Hierarchical Task Decomposition]] 🟡
- [[Planner & Executor Split]] 🟡
- [[Reviewer & Implementer Split]] 🟡
- [[Critic & Verifier Loop]] 🔴
- [[Agent Handoff]] 🟡
- [[Checkpoint, Rollback & Resume]] 🟡

### 1.4 Automation & Execution
- [[Model Context Protocol]] 🔴
- [[Code Execution Sandboxes]] 🔴
- [[Browser Automation]] ⚪
- [[Computer Use]] ⚪
- [[Headless CLI Agents]] ⚪
- [[Long-Running Agent Environments]] ⚪
- [[Scheduled Automations]] ⚪
- [[Monitors & Recurring Checks]] ⚪
- [[Hooks]] 🟡
- [[CI-CD Agent Workflows]] ⚪
- [[Git-as-Memory]] 🔴
- [[Git Worktrees for Parallel Agents]] 🔴
- [[AutoResearch]] 🟡
- [[Test-Driven AI Loops]] 🟡
- [[Spec-Driven AI Development]] 🟡

### 1.5 Reliability, Validation & Safety
- [[Strict JSON Schema Outputs]] 🔴
- [[Pydantic & Zod Validation]] 🔴
- [[Typed Function Calling]] 🔴
- [[Evals]] 🔴
- [[Unit-Test Verification Loops]] 🔴
- [[Integration-Test Verification Loops]] 🟡
- [[Golden Tests]] 🟡
- [[Lint & Typecheck Gates]] 🟡
- [[Agent Tracing]] 🔴
- [[Tool-Call Audit Logs]] 🔴
- [[Prompt Injection Defense]] 🔴
- [[Tool Permission Boundaries]] 🔴
- [[Secrets Isolation]] 🟡
- [[Sandboxed Execution]] 🔴
- [[Approval Policies]] 🔴
- [[Deterministic Guardrails]] 🟡

### 1.6 Model & Infrastructure Concepts
- [[Model Routing]] 🟡
- [[Model Fallback]] 🟡
- [[Reasoning vs Non-Reasoning Models]] 🟡
- [[Long-Context Scaling]] 🟡
- [[Prompt Caching]] 🟡
- [[Quantization]] ⚪
- [[Local Inference]] 🟡
- [[vLLM]] 🟡
- [[Ollama]] 🟡
- [[OpenAI-Compatible APIs]] 🟡
- [[Cost, Latency & Quality Tradeoffs]] 🟡

---

## 2 · Claude Ecosystem

### 2.1 Claude Project Context
- [[CLAUDE.md]] 🔴
- [[CLAUDE.local.md]] ⚪
- [[Global CLAUDE.md (User-Level)]] ⚪
- [[Project .claude CLAUDE.md]] ⚪
- [[.claude rules directory]] ⚪
- [[Path-Specific Claude Rules]] ⚪
- [[Claude Imports with @file]] ⚪
- [[Additive Directory-Walk Context Loading]] ⚪
- [[Claude Auto Memory]] 🟡
- [[Claude Memory Command]] 🟡
- [[Claude Context Compaction]] 🟡
- [[Claude Permission Modes]] 🟡

### 2.2 Claude Automation
- [[Claude Code]] 🔴
- [[Claude Code CLI]] 🟡
- [[Claude Code IDE Integrations]] ⚪
- [[Claude Code Web]] ⚪
- [[Claude Code Headless Usage]] 🟡
- [[Claude Subagents]] 🟡
- [[Claude Hooks]] 🟡
- [[Claude Skills]] 🟡
- [[Claude Slash Commands]] ⚪
- [[Claude MCP Servers]] 🟡
- [[Claude Computer Use]] ⚪
- [[Claude Prompt Caching]] 🟡
- [[Claude Session Management]] ⚪

---

## 3 · VS Code / IDE-Native Ecosystems

### 3.1 Shared IDE Concepts
- [[Agent Mode]] 🟡
- [[Inline Chat]] ⚪
- [[Repository Instructions]] 🟡
- [[File-Pattern Instructions]] 🟡
- [[Prompt Files]] 🟡
- [[Custom Agents]] 🟡
- [[Code Review Instructions]] ⚪
- [[Commit Message Instructions]] ⚪
- [[PR Description Instructions]] ⚪
- [[Workspace Indexing]] 🟡
- [[Editor-State Synchronization]] ⚪
- [[Multi-File Refactoring]] 🟡
- [[AI Diagnostics]] ⚪
- [[MCP Tools Inside IDEs]] 🟡

### 3.2 Cursor
- [[Cursor Rules]] 🟡
- [[.cursor rules directory]] 🟡
- [[.mdc Rules]] 🟡
- [[Always-Attached Rules]] ⚪
- [[Auto-Attached Rules]] ⚪
- [[Agent-Requested Rules]] ⚪
- [[Manual Rules]] ⚪
- [[User Rules]] ⚪
- [[Team Rules]] ⚪
- [[Cursor Composer & Agent Workflows]] 🟡
- [[Cursor MCP Integrations]] ⚪
- [[Cursor Codebase Indexing]] 🟡

### 3.3 GitHub Copilot / VS Code
- [[copilot-instructions.md]] 🔴
- [[Copilot .instructions.md Files]] 🟡
- [[VS Code Custom Instructions]] 🟡
- [[VS Code AGENTS.md Support]] ⚪
- [[VS Code CLAUDE.md Support]] ⚪
- [[Copilot Custom Agents]] 🟡
- [[Copilot Prompt Files]] ⚪
- [[Copilot Code Review Instructions]] ⚪
- [[Copilot Workspace]] ⚪
- [[Copilot Organization Instructions]] ⚪

### 3.4 Windsurf / Devin Desktop / Cascade
- [[AGENTS.md]] 🔴
- [[.devin rules directory]] ⚪
- [[.windsurf rules directory]] ⚪
- [[Cascade Rules]] ⚪
- [[Cascade Memories]] 🟡
- [[Cascade Workflows]] ⚪
- [[Directory-Scoped Agent Instructions]] ⚪

### 3.5 JetBrains
- [[.aiassistant rules directory]] ⚪
- [[JetBrains Project Rules]] ⚪
- [[Always Rules]] ⚪
- [[JetBrains Manual Rules]] ⚪
- [[Model-Decision Rules]] ⚪
- [[File-Pattern Rules]] ⚪
- [[JetBrains MCP Integration]] ⚪

### 3.6 Local / Open Coding Tools
- [[Aider]] 🟡
- [[OpenHands]] 🟡
- [[Cline]] 🟡
- [[Kilo Code]] ⚪
- [[OpenCode]] ⚪
- [[Local Model Routing]] 🟡
- [[Git-Integrated Coding Agents]] 🟡

---

## 4 · ChatGPT / OpenAI Ecosystem

### 4.1 OpenAI Coding & Agent Surfaces
- [[Codex]] 🟡
- [[Codex CLI]] 🟡
- [[Codex IDE Extension]] ⚪
- [[Codex App]] ⚪
- [[Codex Cloud Tasks]] ⚪
- [[AGENTS.md]] 🔴
- [[Codex MCP]] ⚪
- [[Codex Hooks]] ⚪
- [[Codex Plugins]] ⚪
- [[Codex Skills]] ⚪
- [[Codex Sandboxes]] 🟡
- [[Codex Automations]] ⚪

### 4.2 OpenAI APIs & Agent Architecture
- [[Responses API]] 🟡
- [[Agents SDK]] 🟡
- [[Chat Completions API]] 🟡
- [[OpenAI Function Calling]] 🟡
- [[Structured Outputs]] 🔴
- [[Strict JSON Schema Validation]] 🔴
- [[Built-in Tools]] ⚪
- [[Web Search Tool]] ⚪
- [[File Search Tool]] 🟡
- [[Code Interpreter]] 🟡
- [[Hosted MCP Tools]] 🟡
- [[Computer Use]] ⚪
- [[Tool Search]] ⚪
- [[Agent Handoff]] 🟡
- [[Agent Tracing]] 🔴
- [[OpenAI Vector Stores]] 🟡
- [[OpenAI Evals]] 🟡

### 4.3 ChatGPT Product Extensions
- [[Custom GPTs]] 🟡
- [[GPT Actions]] 🟡
- [[ChatGPT Apps SDK]] ⚪
- [[Workspace Agents]] ⚪
- [[Custom Instructions]] 🟡
- [[ChatGPT Memory]] 🟡
- [[Advanced Data Analysis]] ⚪
- [[Realtime API]] 🟡
- [[Voice & Multimodal Interaction]] ⚪

---

## 5 · GLM / Local / Open-Weight Ecosystem

### 5.1 GLM / Z.ai Concepts
- [[GLM Coding Models]] 🟡
- [[GLM Long-Horizon Coding]] 🟡
- [[GLM Thinking Mode]] 🟡
- [[GLM Reasoning Effort]] 🟡
- [[GLM OpenAI-Compatible API]] 🟡
- [[GLM Function Calling]] ⚪
- [[GLM Agentic Engineering]] 🟡
- [[GLM 1M-Context Workflows]] 🟡
- [[GLM Open-Weight Deployment]] 🟡
- [[GLM Coding Plan Integrations]] ⚪
- [[GLM with Claude Code, Cline, Kilo & OpenCode]] ⚪

### 5.2 Local Model Execution
- [[Ollama]] 🟡
- [[vLLM]] 🟡
- [[llama.cpp]] 🟡
- [[LM Studio]] ⚪
- [[OpenAI-Compatible Local Endpoints]] 🟡
- [[Quantized Model Serving]] 🟡
- [[GPU & VRAM Planning]] 🟡
- [[Context-Length Planning]] 🟡
- [[Local Embeddings]] 🟡
- [[Local RAG]] 🟡
- [[Offline Codebase Ingestion]] 🟡

### 5.3 Open-Source Agent Frameworks
- [[OpenHands]] 🟡
- [[Aider]] 🟡
- [[AutoGPT-Style Agents]] ⚪
- [[SWE-Agent-Style Agents]] 🟡
- [[Local Sandboxed Workspaces]] 🟡
- [[Docker & Kubernetes Agent Execution]] 🟡
- [[Self-Hosted Agent Runners]] 🟡

---

## 🔴 Very Important — Fast Path
The load-bearing concepts for any production agentic/data pipeline:

- **Context & instruction files:** [[AGENTS.md]] · [[CLAUDE.md]] · [[copilot-instructions.md]]
- **Protocol & tools:** [[Model Context Protocol]] · [[Tool Calling & Function Calling]] · [[Strict JSON Schema Outputs]]
- **Retrieval & knowledge:** [[Standard RAG]] · [[Vector Databases]] · [[Knowledge Graphs]] · [[GraphRAG]] · [[Codebase Knowledge Graphs]]
- **Agent loops:** [[ReAct Loop]] · [[Plan-and-Execute]] · [[Reflection & Reflexion]] · [[Critic & Verifier Loop]]
- **Safety & verification:** [[Code Execution Sandboxes]] · [[Approval Policies]] · [[Evals]] · [[Unit-Test Verification Loops]] · [[Agent Tracing]] · [[Tool-Call Audit Logs]] · [[Prompt Injection Defense]] · [[Tool Permission Boundaries]]
- **Multi-file & git:** [[Multi-File Refactoring]] · [[Git Worktrees for Parallel Agents]] · [[Git-as-Memory]]

## 🟡 Good to Have — High Leverage
[[llms.txt]] · [[LLM Wiki Pattern]] · [[Semantic Memory]] · [[Episodic Memory]] · [[Procedural Memory]] ·
[[Prompt Caching]] · [[Long-Context Scaling]] · [[Multi-Agent Coordinator]] · [[Claude Subagents]] ·
[[Claude Hooks]] · [[Claude Skills]] · [[.mdc Rules]] · [[Copilot .instructions.md Files]] ·
[[Custom Agents]] · [[AutoResearch]] · [[Checkpoint, Rollback & Resume]] · [[Ollama]] · [[vLLM]] ·
[[OpenHands]] · [[Aider]]

---
*Vault authored by **Faizan Khan**. Structure: 5 ecosystems → 20 categories → ~225 atomic notes.*
