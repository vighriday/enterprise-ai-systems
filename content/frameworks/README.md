---
description: >-
  How to read the framework analyses through one lens: each framework is an implementation of planning, memory, execution, and governance.
---

# Framework Analysis

{% hint style="info" %}
This section compares five agent frameworks — Hermes Agent, LangGraph, OpenAI Agents SDK, CrewAI, and OpenHands — against a single set of axes. A framework is not a new idea about what an agent is. It is an opinionated implementation of the same four jobs every runtime must do: plan, remember, execute, and stay governed. Read each page as one team's answer to those four jobs, then decide which set of trade-offs matches your workload.
{% endhint %}

## Why this matters

The Foundations and Guides sections define the concepts: a stateless model wrapped in a runtime that runs plan, execute, observe, reflect, under governance and observability. Frameworks are where those concepts become code. The mistake most teams make is treating a framework as if it were the concept — evaluating LangGraph or CrewAI on features and stars instead of on how each one implements control flow, memory, tool execution, and human oversight.

When you compare frameworks on their own marketing terms, every one looks like the right choice. When you compare them on the same axes, the differences become decisions you can defend to a board. A graph engine with durable checkpoints and a role-based multi-agent orchestrator are not competing on quality; they are competing on which failure modes they make cheap and which they make expensive. This page gives you the axes so that every framework page reads as a variation on one structure, not five unrelated product tours.

Keep the shared mental model in view. The intelligence is in the model; the employee is in the runtime. A framework is a runtime toolkit. Its value is measured by how well it turns a stateless model into an agent you can supervise in production, which is exactly the definition developed in [the enterprise agent runtime guide](../guides/02-enterprise-agent-runtime.md).

## Core concepts

Every framework page in this section answers the same seven questions. Read the pages in parallel, one axis at a time, rather than one framework end to end.

| Axis | Definition |
| --- | --- |
| Control model | How the framework decides what runs next: a developer-authored graph, an LLM-driven loop, an event stream, or a mix. This is the framework's answer to planning and the control loop. |
| Planning | Where plans come from and how much the model versus the developer shapes them. Static graphs encode plans up front; agent loops let the model plan step by step. |
| Memory | What state persists across steps and sessions: scratchpad, checkpoints, unified stores, or typed event history. This is the framework's answer to memory and reflection. |
| Execution / Tools | How the model calls tools and code, and how results return to the loop. Function calls, handoffs, code-as-action, or sandboxed runtimes. |
| Human-in-the-loop | How a person pauses, inspects, approves, or edits a run. First-class interrupts, confirmation policies, or manual wiring. This is a governance surface. |
| Observability | What the framework emits so you can trace and audit a run: built-in tracing, checkpoints, security analyzers, or bring-your-own. |
| Best-fit workload | The class of work where the framework's defaults reduce the most effort and risk. |

## Architecture diagram

```mermaid
flowchart TD
    R[Enterprise Agent Runtime] --> P[Planning and Control]
    R --> M[Memory and State]
    R --> E[Execution and Tools]
    R --> G[Governance and Observability]

    P --> LG[LangGraph explicit graph]
    P --> OA[OpenAI Agents SDK agent loop]
    P --> HA[Hermes learning loop]

    M --> LG2[LangGraph durable checkpoints]
    M --> CR[CrewAI unified memory]
    M --> OH[OpenHands event stream]

    E --> OH2[OpenHands code as actions]
    E --> CR2[CrewAI roles and flows]
    E --> HA2[Hermes skills and tools]

    G --> OA2[OpenAI Agents SDK tracing and guardrails]
    G --> OH3[OpenHands security analyzers]
    G --> LG3[LangGraph human interrupts]
```

## Deep explanation

### The five frameworks on one table

Each cell below is deliberately short. The framework pages expand every claim. Use this table to pick which pages to read first.

| Framework | Control model | Primary strength | Best-fit workload |
| --- | --- | --- | --- |
| Hermes Agent | Persistent LLM-driven learning loop | Model-agnostic, self-hosted agent with memory, skills, cron, and many tools | Always-on autonomous assistants where you control the host and want lighter governance |
| LangGraph | Developer-authored graph via StateGraph and Pregel super-steps | Explicit control flow with durable checkpointing and first-class human-in-the-loop interrupts | Long-running, auditable workflows that need precise, reproducible control |
| OpenAI Agents SDK | Lightweight deterministic agent loop with Agents, handoffs, guardrails, sessions | Small, predictable primitives with built-in tracing | Multi-agent handoff systems, OpenAI-first but multi-provider via adapters |
| CrewAI | Role-based multi-agent Crews plus event-driven Flows | Sequential or hierarchical teams with unified memory and a commercial enterprise layer | Structured multi-role collaboration and business process automation |
| OpenHands | Event stream of typed Actions and Observations | Sandboxed runtimes with CodeAct, security analyzers, and confirmation policies | Software-engineering agents that write and run code under review |

### Reading each axis across the set

**Control model.** This is where the frameworks disagree most. LangGraph puts the plan in the developer's hands as a graph the model walks through; the model chooses within nodes, but the topology is fixed and inspectable. OpenAI Agents SDK keeps a deterministic loop and lets the model drive within it, using handoffs to move work between specialized agents. Hermes runs a persistent learning loop where the model itself decides the next action across a long-lived session. CrewAI combines role-assigned agents in sequential or hierarchical Crews with event-driven Flows for orchestration. OpenHands treats everything as an event stream of typed Actions and Observations, so control emerges from what the model emits and what the environment returns.

**Planning.** Explicit-graph frameworks like LangGraph front-load planning into code, which is the answer for workflows you must reproduce and audit. LLM-driven loops like Hermes and the agent-loop SDKs push planning to run time, which suits open-ended tasks but demands stronger guardrails. This maps directly to the plan step of the shared model: some frameworks make the plan a static artifact, others make it a runtime decision.

**Memory.** LangGraph persists state through durable checkpoints, so a run can pause and resume exactly where it stopped. CrewAI offers a unified memory layer across its agents. OpenHands keeps a typed event history that doubles as an audit trail. Hermes carries memory plus skills across a persistent session. Each is an answer to the memory and reflection steps: what the agent can recall and revise.

**Execution and tools.** The execution surface ranges from ordinary function-calling tools to code-as-action. OpenHands uses CodeAct, where the model writes code that runs in a sandboxed runtime, which is well matched to software engineering. Hermes exposes skills, cron scheduling, and many tools for general automation. CrewAI executes through roles and flows. The Agents SDK executes through tools and handoffs between agents.

**Governance and observability.** This axis decides enterprise fit. OpenAI Agents SDK ships built-in tracing and guardrails. OpenHands adds security analyzers and confirmation policies before risky actions run. LangGraph exposes first-class human-in-the-loop interrupts so a person can inspect and edit state mid-run. CrewAI offers a commercial AMP and Enterprise layer. Hermes is self-hosted with lighter built-in enterprise governance, which shifts more of that responsibility onto the operator. This is the difference between an agent and an AI employee: an employee runs under governance and observability, and not every framework provides those out of the box.

## Enterprise perspective

No framework on this list is the correct default for every team. The honest way to choose is to match the axis you cannot compromise on to the framework that treats it as a first-class concern. If auditable, resumable control flow is non-negotiable, LangGraph's checkpoints and interrupts earn their weight. If you are building a software-engineering agent, OpenHands' sandboxing and confirmation policies are the point. If you want small, traceable primitives, the Agents SDK fits. If you need role-based teams with a supported enterprise tier, CrewAI applies. If you want a self-hosted, model-agnostic assistant and accept owning more of the governance yourself, Hermes fits.

{% hint style="warning" %}
Governance is the axis most likely to be underestimated. A framework that makes planning and execution easy but leaves observability, human approval, and access control to you has not made you production-ready — it has moved that work downstream. Before committing, confirm that the framework's built-in governance matches your compliance requirements, or budget explicitly for the gap.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Comparing frameworks on features instead of axes | Feature lists are what vendors publish | Score each framework on the seven axes in Core concepts, side by side |
| Choosing an LLM-driven loop for an auditable workflow | Autonomy demos impress in prototypes | Prefer explicit-graph control when reproducibility and audit matter |
| Assuming a framework equals production governance | The word agent implies completeness | Verify tracing, human-in-the-loop, and access control before shipping |
| Treating the framework as the concept | The framework is what you touch daily | Return to Foundations and Guides for the model each framework implements |
| Picking a general framework for code-heavy work | General tools feel safer | Use a software-engineering platform with sandboxing for code execution |

## Key takeaways

- A framework is an implementation of planning, memory, execution, and governance, not a new definition of an agent.
- Compare all five on the same seven axes so differences become decisions, not impressions.
- Control models differ most: developer-authored graph, deterministic agent loop, persistent learning loop, crew plus flows, or event stream.
- Governance and observability decide enterprise fit and are the axis teams most often underestimate.
- The intelligence is in the model; the employee is in the runtime, and the framework is how you build that runtime.

## What's next

Start with the persistent, self-hosted learning loop in [Hermes Agent](./hermes.md), then read the other four pages against the same axes: [LangGraph](./langgraph.md), [OpenAI Agents SDK](./openai-agents-sdk.md), [CrewAI](./crewai.md), and [OpenHands](./openhands.md).

**Further reading:**

- [Hermes Agent](./hermes.md)
- [LangGraph](./langgraph.md)
- [OpenAI Agents SDK](./openai-agents-sdk.md)
- [CrewAI](./crewai.md)
- [OpenHands](./openhands.md)
- [The enterprise agent runtime](../guides/02-enterprise-agent-runtime.md)
