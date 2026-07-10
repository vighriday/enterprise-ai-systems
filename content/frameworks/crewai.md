---
description: >-
  CrewAI orchestrates role-based agent Crews and event-driven Flows, with a unified memory system and an OSS-versus-commercial AMP split.
---

# CrewAI

{% hint style="info" %}
CrewAI is a lean, standalone Python framework for building multi-agent systems around two abstractions: role-based **Crews** (agents collaborating under a sequential or hierarchical process) and event-driven **Flows** (decorator-based state machines for deterministic control). It ships a unified memory system and 30+ prebuilt tools, and splits into an MIT-licensed open-source core plus a commercial **CrewAI AMP / Enterprise** control plane for managed hosting, tracing, SOC2, and SSO. In our mental model, CrewAI supplies the runtime; the model stays a stateless LLM the Crew calls.
{% endhint %}

## Why this matters

The intelligence is in the model, but the employee is in the runtime. A stateless LLM cannot remember prior tasks, coordinate specialists, call tools, or resume after a failure. CrewAI is one answer to what that surrounding runtime looks like. It is opinionated: it models work as a team of role-playing agents, and it gives you a second, more deterministic abstraction when open-ended collaboration is not what production needs.

For a CTO or staff engineer, the relevant question is not "is CrewAI capable" but "does its shape match my workload and my governance requirements." CrewAI answers that with a clear division: Crews for collaborative reasoning, Flows for control flow, and a commercial layer for the operational concerns that open source does not cover. Understanding where that line falls is the point of this page.

## Core concepts

CrewAI, created by Joao Moura and first released in October 2023, is built from scratch with no dependency on LangChain. It requires Python 3.10+ and is maintained by CrewAI, Inc. The framework centers on a small set of primitives that map cleanly onto the plan, execute, observe, reflect loop.

| Term | Definition |
| --- | --- |
| Agent | A role-playing LLM caller with a defined role, tools, and optional reasoning. It is model + local runtime state. |
| Task | A unit of work with a description, expected output, and optional guardrail and human input. |
| Crew | An orchestration container holding Agents and Tasks, executed under a Process. |
| Process | The execution strategy for a Crew: sequential (declared order) or hierarchical (manager-led). |
| Flow | An event-driven, decorator-based state machine coordinating Crews, agents, and tasks. |
| Tool | A callable an Agent invokes during a Task, built via BaseTool or the @tool decorator. |
| Memory | A unified store that infers scope on save and ranks recall by similarity, recency, and importance. |
| CrewAI AMP | The commercial control plane adding managed deployment, governance, SOC2, and SSO. |

## Architecture diagram

```mermaid
flowchart TD
    F[Flow state machine] -->|start listen router| C[Crew]
    C --> P{Process}
    P -->|sequential| S[Tasks in order]
    P -->|hierarchical| M[Manager delegates and reviews]
    S --> A[Agents]
    M --> A
    A --> T[Tools]
    A --> MEM[Unified memory]
    A --> LLM[Stateless model]
    T --> OBS[Tracing and metrics]
    F --> PERSIST[Persist state SQLite]
```

## Deep explanation

### What it is

CrewAI is an open-source, MIT-licensed Python framework for multi-agent AI systems. It centers on the metaphor of a crew: role-playing agents that collaborate to complete tasks, coordinated by a defined process. It aims to be lean and fast, with no LangChain underneath. A commercial layer, CrewAI AMP / Enterprise, sits on top of that core.

### Runtime model

CrewAI has two complementary top-level abstractions, and the distinction is the most important thing to internalize. A **Crew** is an orchestration container holding a list of Agents and Tasks, executed under a Process; this is the classic autonomous, role-based collaboration model. A **Flow** is an event-driven, decorator-based state machine using `@start`, `@listen`, and `@router` that gives deterministic, code-first control over branching, state, and the chaining of one or more Crews. In practice, Crews handle open-ended collaborative reasoning, and Flows wrap them for precise, production-grade control flow. This is CrewAI's answer to the runtime: the LLM stays stateless, and the Crew or Flow holds the state and the loop.

### Planning and control flow

Planning exists at two levels. At the Crew level, `Process.sequential` runs tasks in declared order, where each output becomes context for the next. `Process.hierarchical` introduces a manager (a `manager_llm` or a custom `manager_agent`) that plans, delegates tasks to the best-suited agents, reviews outputs, and validates completion. Setting `planning=True` on a Crew enables an automatic planning step that produces a per-task plan before execution, and an Agent can set `reasoning=True` to reflect and plan before acting. Flows take the opposite stance: control flow is developer-authored via `@router` and the `or_()` / `and_()` combinators rather than LLM-driven. This maps directly to planning in our model, with a deliberate spectrum from LLM autonomy (hierarchical Crews) to deterministic code (Flows).

### Memory

Recent versions document a unified memory system: a single `Memory` class replacing the previously separate short-term, long-term, entity, and external memory types. On save, it uses an LLM to analyze content, inferring scope, categories, and importance. On recall, it ranks via composite scoring over semantic similarity, recency, and importance, and memories organize into hierarchical scope trees. Default storage is LanceDB stored locally and configurable through `CREWAI_STORAGE_DIR`. Many embedders are supported, with OpenAI as the default alongside Ollama, Azure, Google, Cohere, Bedrock, and HuggingFace. Older CrewAI versions described distinct short-term (ChromaDB), long-term (SQLite), and entity memories plus external providers such as Mem0; the unified system supersedes that. This is CrewAI's answer to memory, the persistence a stateless model lacks.

### Execution and tools

Agents act by invoking Tools during task execution. Tools are created by subclassing `BaseTool` (defining `name`, `description`, an `args_schema` Pydantic model, and `_run()`) or via the `@tool` decorator, and both support async. The `crewai-tools` library ships 30+ prebuilt tools, including SerperDevTool, FileReadTool, WebsiteSearchTool, PDFSearchTool, CodeInterpreterTool, and RAG search tools. Tools are assigned to Agents via `tools=[...]` and can be scoped to a Task. The runtime provides intelligent caching, built-in error handling, and typed Pydantic outputs. Crews run via `kickoff()`, `kickoff_for_each()`, and async variants. This is execution in our model: the model decides, the runtime acts.

### Governance and observability

CrewAI provides native tracing via `tracing=True` or the `CREWAI_TRACING_ENABLED` env var; after login, traces covering agent decisions, task timelines, tool usage, prompts and responses, token usage, and errors are viewed in the CrewAI AMP dashboard. Human-in-the-loop is supported at the Task level via `human_input=True` and in Flows via `@human_feedback()`, which pauses execution. Guardrails are Task-level validation functions that check output before proceeding, with retries. Flows add `@persist` for state persistence (SQLite by default), enabling resumable and forkable runs, plus `plot()` visualization and `usage_metrics`. The commercial CrewAI AMP / Enterprise suite layers on governance, security, SOC2, and SSO, and third-party observability through AgentOps, Langtrace, OpenLIT, and MLflow also integrates. This is reflection and governance: guardrails and human feedback close the observe-reflect loop, and the commercial plane turns an agent into an AI employee.

## Enterprise perspective

CrewAI fits teams that want a Python-native, LangChain-independent framework and can express their work as either a collaborating team or a state machine. The two-abstraction design is genuinely useful: you can prototype with autonomous Crews, then wrap them in Flows once you need deterministic branching, persisted state, and resumable runs. For enterprise deployments needing managed hosting, tracing, SOC2, and SSO, the AMP / Enterprise control plane provides those without your building them.

Be candid about the split. The open-source core gives you tracing hooks, guardrails, and persistence, but the managed dashboard, governance, SOC2 attestation, and SSO live in the commercial layer. CrewAI is also Python-only, and hierarchical Crews introduce LLM-driven planning that is not fully auditable. Workflows demanding deterministic, auditable graph execution with no LLM autonomy, or ultra-low-latency single-prompt tasks, are a poor fit.

{% hint style="warning" %}
Do not treat the open-source core as an enterprise control plane. Governance, SOC2 compliance, SSO, and the managed observability dashboard are part of CrewAI AMP / Enterprise. If your requirements include those, budget for the commercial layer rather than assuming the MIT core covers them.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Using a Crew where a Flow belongs | Autonomous collaboration is the first thing you learn | Wrap production control flow in a Flow with @router and @persist for determinism and resumability |
| Assuming OSS includes governance | The core and AMP share a name and docs | Plan for CrewAI AMP / Enterprise when you need SOC2, SSO, and the managed dashboard |
| Configuring legacy memory types | Older docs describe separate short-term, long-term, and entity memory | Use the unified Memory class; the single system supersedes the split types |
| Skipping guardrails and human input | Autonomous agents feel self-sufficient | Add Task-level guardrails and human_input where output correctness matters |
| Expecting hierarchical planning to be auditable | A manager agent looks like a deterministic planner | Use Flows when you need developer-authored, inspectable control flow |

## Key takeaways

- CrewAI offers two abstractions: role-based Crews under sequential or hierarchical processes, and event-driven Flows for deterministic, code-first control.
- The hierarchical process adds a manager agent that plans, delegates, and validates; Flows instead use developer-authored routing via `@router` and `or_()` / `and_()`.
- A unified `Memory` class replaces the older separate memory types, inferring scope on save and ranking recall by similarity, recency, and importance, backed by LanceDB.
- Tools built via `BaseTool` or `@tool`, plus 30+ prebuilt tools in `crewai-tools`, cover execution, with typed Pydantic outputs and caching.
- Governance splits: native tracing, guardrails, and persistence are open source, while SOC2, SSO, and the managed dashboard are CrewAI AMP / Enterprise.
- It is Python-only, built with no LangChain dependency, and requires Python 3.10+.

## What's next

Continue to [OpenHands](./openhands.md) to see how a runtime built specifically for autonomous software engineering handles planning, execution, and governance differently.

**Further reading:**

- https://docs.crewai.com/concepts/crews
- https://docs.crewai.com/concepts/processes
- https://docs.crewai.com/concepts/flows
- https://docs.crewai.com/concepts/memory
- https://github.com/crewaiinc/crewai
