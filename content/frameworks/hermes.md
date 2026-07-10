---
description: >-
  Hermes Agent is a self-hosted, MIT-licensed, model-agnostic runtime that turns any LLM endpoint into a persistent, learning agent with memory, tools, and scheduling.
---

# Hermes Agent

{% hint style="info" %}
**Executive summary.** Two distinct things from Nous Research share the name "Hermes." The **Hermes models** (Hermes 2/3/4) are open-weight LLM fine-tunes on Llama bases, known for steerability, reasoning, and a `<tool_call>{...}</tool_call>` function-calling format — that is the model layer, the brain. **Hermes Agent** — the subject of this page — is a separate, open-source (MIT) self-hosted agent *runtime* released in February 2026. It orchestrates any compatible LLM endpoint into a persistent autonomous agent with three-level memory, a large built-in toolset, pluggable execution backends, and a cron scheduler. In the shared mental model, Hermes Agent is the runtime, not the model. Its governance surface is lighter than a dedicated enterprise harness, so treat it as a capable worker that still needs a surrounding control layer in production.
{% endhint %}

> **Note — read before continuing.** Do not conflate the Hermes *model* with the Hermes *Agent*. The model's `<tool_call>` tag format is an inference-layer output convention; it is **not** the runtime's API. Runtime features described below — persistent memory, subagents, cron scheduling, the tool gateway — belong to Hermes Agent and are model-agnostic. You can run Hermes Agent on a Hermes model, on Anthropic Claude, on OpenAI, on OpenRouter, or on a local vLLM deployment; the runtime does not depend on which brain you plug in.

## Why this matters

Most agent frameworks assume a hosted control plane or a stateless task-by-task loop: you send a request, the agent runs a plan-execute-observe cycle, and the process ends. Hermes Agent takes a different position. It is a long-lived runtime that lives on your own infrastructure, curates its own memory, and accumulates a model of the user across sessions. For teams with data-residency constraints, a no-SaaS mandate, or a need for an assistant that persists rather than resets, that self-hosted, zero-telemetry posture is the reason to evaluate it.

The trade-off is directional. A persistent, learning runtime with broad built-in tools is convenient for individual operators and small teams, but the same properties — self-modifying memory, a large default toolset, autonomous scheduling — are exactly what an enterprise governance review scrutinizes. This page maps Hermes Agent onto the planning / memory / execution / reflection / governance model so you can see precisely where it is strong and where you will need to add a layer.

## Core concepts

The intelligence is in the model, but the employee is in the runtime. Hermes Agent is that runtime: it supplies the memory, the control loop, the tool surface, and the scheduling around a stateless LLM.

| Term | Definition in Hermes Agent |
| --- | --- |
| Model-agnostic endpoint | Any OpenAI-compatible or provider LLM (Nous Portal, OpenRouter, OpenAI, Anthropic Claude, local vLLM) supplied as the brain. |
| Persistent learning loop | A continuously running agent that curates memory, captures skills from successful tasks, and refines them over time. |
| Three-level memory | Cross-session persistent memory, a deepening user model, and reusable skill/procedural memory. |
| Skill | A reusable procedure the agent creates from experience and invokes later, compatible with an open skills standard. |
| Terminal backend | A pluggable execution target (local, Docker, SSH, Daytona, Singularity, Modal) that decouples where commands run from the runtime. |
| Tool gateway | The surface exposing dozens of built-in tools, invoked via an RPC mechanism and callable programmatically from Python. |
| Subagent | An isolated agent the runtime spawns to parallelize a workstream. |
| Gateway mode | An asynchronous mode reaching the agent across CLI and messaging platforms from one entry point. |

## Architecture diagram

```mermaid
flowchart TD
    User[User via CLI or messaging] --> Gateway[Hermes gateway]
    Gateway --> Loop[Persistent learning loop]
    Loop --> Model[Any LLM endpoint]
    Model --> Loop
    Loop --> Memory[Three level memory]
    Loop --> Tools[Tool gateway via RPC]
    Tools --> Backend[Pluggable terminal backend]
    Backend --> Local[Local or Docker or SSH or Modal]
    Loop --> Sub[Isolated subagents]
    Cron[Cron scheduler] --> Loop
    Loop --> Memory
    Memory --> Loop
```

## Deep explanation

### What it is

Hermes Agent is an open-source (MIT) autonomous agent framework from Nous Research, released in February 2026. It is the body that puts an LLM brain to work: it orchestrates tool calls, memory, subagents, and scheduling on your own infrastructure with zero telemetry. You supply the endpoint; Hermes runs it as a persistent, on-device agent rather than a stateless one-shot loop. It reaches the user where they already are — an interactive CLI plus many messaging platforms — without a SaaS dependency.

### Runtime model

The central abstraction is a persistent learning loop, not an execute-once loop. The agent runs continuously, curates its own memory, creates reusable skills from successful task completions, refines those skills through use, and compounds a model of the user across sessions. It operates in two modes: an interactive CLI and an asynchronous gateway, both supporting interrupt-and-redirect during execution. Because execution is decoupled from the runtime via pluggable terminal backends, the same agent can run on a small VPS, a GPU cluster, or a serverless target. This is the runtime's answer to the "employee lives somewhere" problem: the brain is swappable, and the body is portable.

### Planning and control flow

Planning is driven by the LLM agent loop combined with a procedural-skill system rather than an explicit static graph. This contrasts with LangGraph's node/edge state machine: Hermes decides actions turn-by-turn instead of following a predefined graph. It reduces multi-step overhead through programmatic tool calling — the agent can write Python that calls tools via RPC to collapse a multi-step pipeline into a single-inference turn. Reusable skills captured from experience act as learned procedures the agent can invoke later, and isolated subagents parallelize independent work. In the shared model, this is the framework's answer to **planning**: emergent, model-driven control augmented by learned procedures rather than a hand-authored flow.

### Memory

Memory is a three-level architecture, and it is the framework's answer to **memory** and **reflection**:

- **Persistent cross-session memory** — agent-curated, backed by SQLite full-text session search plus LLM summarization for cross-session recall.
- **User modeling** — a deepening model of the user built up over time.
- **Skill / procedural memory** — reusable skills the agent creates, refines, and reuses, compatible with an open skills standard.

Conversation context can be managed and compacted through commands, keeping the working window bounded while long-term recall lives in the persistent stores.

### Execution and tools

The built-in toolset is large — dozens of tools across many toolsets, including web search, code execution, browser automation, image generation, and text-to-speech — many surfaced through a tool gateway. Tools are invoked via an RPC mechanism, and the agent can call them programmatically from Python to collapse pipelines into single turns. Hermes supports MCP (Model Context Protocol) servers for extending capabilities. Actual command and code execution is sandboxed through the pluggable terminal backends, and a built-in cron scheduler can trigger tasks and deliver results to any connected platform. This is the answer to **execution**: broad default reach, RPC-based invocation, and sandboxed backends.

### Governance and observability

This is the honest gap. Built-in controls are lighter than a dedicated enterprise harness. Hermes provides command-approval workflows (stop points before actions), DM pairing and authorization for messaging platforms, and container/terminal-backend isolation for bounded execution; being fully self-hosted with zero telemetry aids data governance. Observability is research-grade: trajectory export plus context-tracking commands. There is **no** documented first-class distributed tracing, no structured audit-log API, no versioned write rollback, and no scoped least-privilege identity system. As the answer to **governance**, Hermes Agent is the worker that still needs a surrounding layer.

## Enterprise perspective

Hermes Agent fits enterprises that must self-host, cannot send data to a third-party control plane, and want an assistant that persists and learns. The MIT license, model-agnostic endpoints, sandboxed backends, and zero telemetry are genuine strengths for data-residency and privacy-sensitive deployments. It is well suited to individual operators and small teams who want autonomous, scheduled, memory-rich agents on their own hardware.

The candid gap is production governance. A self-modifying memory system, a large default toolset, and an autonomous cron scheduler are the surfaces a security review will focus on. Hermes does not ship scoped least-privilege identity, immutable audit logs, write versioning with rollback, or verification gates — you supply those around it.

{% hint style="warning" %}
Do not deploy Hermes Agent into a regulated production workflow assuming its command-approval prompts and trajectory export constitute an audit trail. They do not. For identity, forensic audit logs, write versioning and rollback, and verified safe tool execution, wrap Hermes in a dedicated governance layer before it touches production systems or customer data.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Confusing the Hermes model with Hermes Agent | Both are from Nous Research and share the name | Treat the model as the brain and Hermes Agent as the runtime; they are operationally separate. |
| Treating the `<tool_call>` format as the runtime API | The model's output convention looks like a tool interface | Use the runtime's RPC tool gateway and MCP support; the tag format is an inference-layer detail. |
| Assuming built-in controls equal enterprise governance | Approval prompts and trajectory export resemble oversight | Add scoped identity, immutable audit logs, and rollback around the runtime. |
| Enabling the full default toolset in production | The large toolset is convenient by default | Restrict to the minimum tools the task needs and gate execution through a controlled backend. |
| Expecting a deterministic control graph | The agent loop feels like it should be reproducible | Use a static state machine framework where determinism is a compliance requirement. |
| Citing star or download counts to justify adoption | Popularity numbers circulate widely | Describe it as open-source and rapidly adopted; do not quote unverified metrics. |

## Key takeaways

- Hermes Agent is a self-hosted, MIT-licensed, model-agnostic *runtime* — distinct from the Hermes 2/3/4 *models*.
- Its core abstraction is a persistent learning loop that curates memory, captures skills, and models the user across sessions.
- Planning is model-driven and turn-by-turn, augmented by learned procedural skills rather than a static graph.
- Memory is three levels: cross-session persistent, user model, and reusable skills.
- Execution spans a large built-in toolset over RPC, MCP servers, and pluggable sandboxed backends, with a built-in cron scheduler.
- Governance is lighter than a dedicated harness: capable worker, but it needs a surrounding layer for identity, audit, versioning, and verified execution.

## What's next

Continue with [LangGraph](./langgraph.md) to contrast Hermes Agent's emergent, model-driven loop against an explicit node/edge state machine built for deterministic, reproducible control flow.

**Further reading:**

- https://github.com/nousresearch/hermes-agent
- https://hermes-agent.nousresearch.com/docs/
- https://nousresearch.com/
- https://blogs.nvidia.com/blog/rtx-ai-garage-hermes-agent-dgx-spark/
- https://github.com/NousResearch/Hermes-Function-Calling
