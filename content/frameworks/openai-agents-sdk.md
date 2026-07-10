---
description: >-
  How the OpenAI Agents SDK builds multi-agent workflows from a small primitive set, a deterministic Runner loop, and built-in tracing.
---

# OpenAI Agents SDK

{% hint style="info" %}
The OpenAI Agents SDK is OpenAI's official, open-source (MIT) framework for building agentic applications from a small set of primitives: Agents, handoffs, guardrails, sessions, and tools. A `Runner` executes a deterministic agent loop, and tracing is on by default. It is the production successor to the archived Swarm project. The runtime is OpenAI-first but works with 100+ models through LiteLLM and any-llm adapters. Use it when you want minimal orchestration surface and native OpenAI tooling; look elsewhere when you need an explicit state machine with durable checkpointing as a first-class primitive.
{% endhint %}

## Why this matters

Most agent frameworks ask you to learn a graph language or a domain-specific DSL before you can ship anything. The OpenAI Agents SDK takes the opposite position: it gives you a handful of primitives and expresses orchestration in plain Python. For teams already on the OpenAI platform, this lowers the distance between a prototype and something you can observe and govern in production.

That small surface is also a design constraint worth understanding before you commit. The intelligence is in the model, but the employee is in the runtime — and this SDK's runtime is deliberately thin. It leans on the model to plan, on Sessions to remember, on guardrails to constrain, and on built-in tracing to make every run auditable. Knowing where those seams are tells you where the framework fits and where you will have to build more yourself.

## Core concepts

An Agent is a stateless LLM configured with instructions, tools, handoffs, guardrails, and an optional structured `output_type`. A Runner turns that configuration into behavior by driving the agent loop. Everything else — memory, validation, observability — attaches to those two objects.

| Term | Definition |
| --- | --- |
| Agent | An LLM plus instructions, tools, handoffs, guardrails, and an optional structured output type. |
| Runner | The executor that runs the deterministic agent loop until a final output or `max_turns`. |
| Handoff | A transfer of control that swaps the active agent, letting a triage agent route to specialists. |
| Guardrail | Input/output validation whose tripwire raises an exception to halt the run. |
| Session | Automatic conversation memory retrieved before a run and persisted after it, keyed by `session_id`. |
| Function tool | A Python function exposed to the model via `@function_tool`, with schema generated from type hints. |
| Trace | A tree of nested spans covering generations, tool calls, guardrails, and handoffs for one run. |

## Architecture diagram

```mermaid
flowchart TD
    A[User input] --> B[Runner starts loop]
    B --> C[Session loads prior items]
    C --> D[Input guardrails]
    D --> E[LLM generation]
    E --> F{Model output type}
    F -->|Tool call| G[Execute tool then re-run]
    F -->|Handoff| H[Swap active agent then re-run]
    F -->|Final output| I[Output guardrails]
    G --> E
    H --> E
    I --> J[Session persists new items]
    J --> K[Final result]
    E -.-> T[Tracing spans]
    G -.-> T
    H -.-> T
```

## Deep explanation

### What it is

The SDK ships as `openai-agents` on PyPI with a parallel TypeScript port, `openai-agents-js`. It keeps Swarm's mental model — agents, function tools, handoffs — and adds guardrails, sessions, hosted tools, tracing, human-in-the-loop approvals, voice/realtime agents, and sandboxed coding agents. The intent is an unopinionated primitive set rather than a heavy graph or DSL, so orchestration stays in ordinary Python.

### Runtime model

The core abstraction is an Agent executed by a Runner. The runtime is a deterministic agent loop: the Runner calls the LLM, then, based on the output, either returns a final result, executes tool calls and re-runs, or performs a handoff and re-runs. The loop repeats until a final output is produced or `max_turns` is exceeded. This is the runtime's answer to the control loop — the plan-execute-observe-reflect cycle is the loop itself, with the model choosing what happens on each turn.

### Planning and control flow

There is no separate planner. Planning is emergent from the LLM inside the loop, which decides which tools to call, when to hand off, and when it is done — the framework's answer to planning and reflection. Two orchestration styles exist. LLM-driven orchestration lets the model plan by choosing tools and handoffs. Code-driven orchestration sequences multiple `Runner.run` calls, uses `Agent.as_tool()`, or gates flow with guardrails when you want determinism. Handoffs let a triage agent route to specialists; `handoff()` supports `input_type`, `on_handoff` callbacks, and `input_filter`. `max_turns` bounds the loop so a wandering model cannot run indefinitely.

### Memory

Memory is handled by Sessions, which automatically retrieve prior conversation items before a run and persist new items afterward — the runtime's answer to memory. Sessions are keyed by a `session_id`. Built-in backends include `SQLiteSession`, `SQLAlchemySession`, `RedisSession`, `MongoDBSession`, `OpenAIConversationsSession` (server-side), and a compaction session for long histories. Custom stores implement the `Session` protocol. Short-lived, per-run state is passed separately through a generic context object, `RunContextWrapper`, which keeps ephemeral data out of the persisted conversation.

### Execution and tools

Tools are defined with the `@function_tool` decorator, which auto-generates JSON schemas from Python type hints via Pydantic and pulls descriptions from docstrings — the runtime's answer to execution. OpenAI-hosted tools include `WebSearchTool`, `FileSearchTool`, `CodeInterpreterTool`, `ImageGenerationTool`, `ComputerTool`, and `HostedMCPTool`. Local coding tools include `ShellTool` and `ApplyPatchTool`, alongside MCP servers wired through `mcp_servers`. Agents can be exposed as callable tools via `agent.as_tool()`, and a `SandboxAgent` with Unix/Docker sandboxes supports long-horizon coding tasks.

### Governance and observability

Guardrails validate input and output through `@input_guardrail` and `@output_guardrail`; a tripwire raises an exception to halt the run, and tool-level guardrails also exist. Human-in-the-loop is native: tools set `needs_approval=True`, pending calls surface as interruptions, and you approve, reject, and resume — with `RunState` serializable for durable approvals. Tracing is built in and on by default: every run is wrapped in a trace of nested spans covering LLM generations, tool calls, guardrails, and handoffs, exported to OpenAI's Traces dashboard. You can disable it via an environment variable or config and suppress sensitive payloads. External processors integrate with Logfire, Langfuse, Braintrust, Arize-Phoenix, MLflow, LangSmith, and Datadog. Together, guardrails, approvals, and tracing are the framework's answer to governance and observability.

## Enterprise perspective

The SDK fits enterprises already standardized on OpenAI models and tooling. Built-in tracing, hosted tools, guardrails, and approval gates arrive with minimal setup, and durable memory is a matter of choosing a Session backend. The small primitive set means fewer framework concepts for a team to learn and audit, which shortens review cycles.

The candid gap is vendor orientation. The SDK is OpenAI-first by design. Other models run through LiteLLM and any-llm adapters, and default tracing exports to OpenAI's dashboard. That is a fit signal, not a defect — but it should shape your decision.

{% hint style="warning" %}
If you need an explicit state machine with durable checkpointing and time-travel as first-class primitives, this SDK does not provide them. Its control flow is a model-driven loop, so deterministic, non-LLM business workflows inherit unnecessary nondeterminism and cost. For those cases, code-driven orchestration or a different framework is the honest choice.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Expecting a graph/DSL | Coming from graph-based frameworks | Accept that orchestration is plain Python; use code-driven `Runner` chaining for determinism. |
| Confusing Sessions with per-run state | Both hold data during a run | Use Sessions for persisted conversation; use `RunContextWrapper` for ephemeral state. |
| Leaving `max_turns` unbounded | The model decides when it is done | Set `max_turns` to cap the loop and control cost. |
| Assuming full vendor neutrality | The SDK runs non-OpenAI models via adapters | Treat it as OpenAI-first; validate adapter coverage for your target models. |
| Shipping sensitive data to Traces | Tracing is on by default | Suppress sensitive payloads or disable tracing via env var/config. |

## Key takeaways

- The SDK builds agents from a small primitive set: Agents, handoffs, guardrails, sessions, and tools.
- A Runner executes a deterministic agent loop; the model plans by choosing tools and handoffs, bounded by `max_turns`.
- Sessions provide pluggable, durable conversation memory; `RunContextWrapper` carries ephemeral per-run state.
- Governance is native: input/output and tool-level guardrails, human-in-the-loop approvals, and tracing on by default.
- It is OpenAI-first but supports 100+ models through LiteLLM and any-llm adapters; it is not an explicit state-machine framework.

## What's next

Continue to [CrewAI](./crewai.md) to compare a role-and-crew orchestration model against this loop-and-primitive approach.

**Further reading:**

- https://openai.github.io/openai-agents-python/
- https://openai.github.io/openai-agents-python/handoffs/
- https://openai.github.io/openai-agents-python/guardrails/
- https://openai.github.io/openai-agents-python/tracing/
- https://github.com/openai/openai-agents-python
