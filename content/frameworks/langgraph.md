---
description: >-
  LangGraph models an agent as a developer-authored StateGraph executed under a Pregel super-step loop, with durable checkpointing and first-class human-in-the-loop interrupts.
---

# LangGraph

{% hint style="info" %}
LangGraph is a low-level, graph-based orchestration framework and runtime from LangChain Inc. for building durable, stateful, long-running agents. Instead of an implicit LLM loop, you author the control flow yourself as a directed graph (StateGraph) whose nodes read from and write updates to a shared state object. Execution runs on a Pregel-inspired super-step model, state is snapshotted by checkpointers at every step, and `interrupt()` lets a graph pause indefinitely and resume on human input. It ships as Python (`langgraph`) and JS/TS (`langgraphjs`) libraries under the MIT license, and runs in production at Klarna, Uber, and J.P. Morgan.
{% endhint %}

## Why this matters

Most agent frameworks hand you a single autonomous loop and ask you to trust it. That works for demos and fails in production, where you need to see the control flow, resume after a crash, and stop for a human before an irreversible action. LangGraph inverts the default: the developer writes the graph, and the runtime enforces durability and pausing around it.

In the shared mental model, the model is a stateless LLM and the runtime is everything around it. LangGraph is squarely a runtime. Its distinctive contribution to the shared concepts is that planning becomes an explicit, inspectable graph topology rather than an opaque loop, and reflection and governance become first-class primitives — durable checkpoints you can inspect and edit, and interrupts that persist exact state and wait. The intelligence stays in the model; LangGraph is where the employee's control flow, memory, and oversight live.

## Core concepts

LangGraph asks you to think in terms of a typed state schema and a graph of functions that transform it. Nodes are ordinary Python/JS functions; edges decide what runs next; reducers decide how concurrent writes to the same state key combine. Cyclic graphs are first-class, so ReAct-style loops are natural rather than bolted on.

| Term | Definition |
| --- | --- |
| StateGraph | Builder populated with nodes and edges, then `.compile()`d into an executable graph. |
| State schema | A typed schema (TypedDict with Annotated fields) shared across all nodes. |
| Reducer | Per-key function (e.g. `add_messages`) controlling how concurrent state updates merge. |
| Super-step | One Bulk Synchronous Parallel round in which all active nodes run and their updates merge. |
| Command | Return value combining a state update with routing (`goto`) from inside a node. |
| Send | Object enabling dynamic map-reduce fan-out to many node instances. |
| Checkpointer | Persistence layer that snapshots full graph state at every super-step, keyed by `thread_id`. |
| Store | Cross-thread persistence (`BaseStore`) for long-term memory outside graph state. |
| interrupt | Primitive that pauses a node, persists state, and surfaces a payload to the caller. |

## Architecture diagram

```mermaid
flowchart TD
    START([START]) --> Agent[LLM Node]
    Agent --> Cond{tools condition}
    Cond -->|tool calls| Tools[ToolNode]
    Cond -->|no tool calls| END([END])
    Tools --> Agent
    Agent -.->|snapshot each super step| CP[(Checkpointer)]
    Agent -.->|pause and wait| HITL[Human in the loop interrupt]
    HITL -.->|Command resume| Agent
    Agent -.->|read and write long term| Store[(Store)]
```

## Deep explanation

### What it is

LangGraph is an open-source orchestration framework and runtime for building, managing, and deploying long-running, stateful agents. It is built by LangChain Inc., the creators of LangChain, but is usable independently of LangChain. It models an agent as a directed graph whose nodes are functions that read from and write updates to a shared state object, with edges controlling flow. It targets reliability concerns that ad-hoc agent loops lack: durable execution across failures, human-in-the-loop oversight, checkpointed persistence, and streaming.

### Runtime model

The core abstraction is the StateGraph. You add nodes with `add_node` and edges with `add_edge` and `add_conditional_edges`, then `.compile()` into a Pregel-based graph. Execution follows a Bulk Synchronous Parallel super-step model inspired by Google's Pregel: in each super-step, all active nodes run — in parallel where possible — their state updates are merged via per-key reducers, and edges determine which nodes activate next. The graph halts when no nodes are active. State is a typed schema shared across nodes, where each key can carry a reducer such as `add_messages` that controls how concurrent updates combine. This is LangGraph's answer to a deterministic, observable execution substrate: the merge rules are explicit, not emergent.

### Planning and control flow

Planning is expressed by the developer as graph topology rather than an implicit LLM loop. Fixed sequencing uses `add_edge` with the `START` and `END` sentinels. Dynamic branching uses `add_conditional_edges(source, routing_fn, mapping)`, where a routing function inspects state and returns the next node name or names. A node can return `Command(update=..., goto=...)` to co-locate a state change with routing, and `Send` objects enable dynamic fan-out. For agentic loops, the prebuilt `create_react_agent` wires an LLM node to a `ToolNode` with `tools_condition`, so the model loops calling tools until it emits none. Mapped to the shared model, this is the framework's answer to planning: the plan is the graph, and it is inspectable before a single token is generated.

### Memory

Short-term, thread-scoped memory comes from checkpointers, which snapshot the full graph state at every super-step, keyed by a `thread_id` in config. Reusing a `thread_id` resumes that conversation; a new one starts fresh. You can inspect and edit history via `get_state`, `get_state_history`, and `update_state`. Long-term, cross-thread memory comes from a `Store` (`BaseStore`) that persists application-defined data outside graph state, organized into namespaces with string keys and dict values. The `add_messages` reducer handles append and ID-based updates for conversation history. This is the framework's answer to memory: two distinct tiers, both durable, both queryable.

### Execution and tools

Tools run through the prebuilt `ToolNode`, which reads `tool_calls` from the latest `AIMessage`, invokes the matching tool functions, and appends results as `ToolMessage` objects back into state. Routing to tools is gated by `tools_condition`, and `create_react_agent` assembles the LLM-node-to-`ToolNode` loop automatically. Compiled graphs expose `invoke`/`ainvoke`, `stream`/`astream`, and event streaming for per-step observability. This is the framework's answer to execution: tool calls are ordinary nodes on the graph, subject to the same checkpointing and routing as everything else.

### Governance and observability

Human-in-the-loop is a first-class primitive. Calling `interrupt(payload)` inside a node pauses execution, persists exact state via the checkpointer, and surfaces a payload to the caller; execution resumes with `Command(resume=value)`. This requires a checkpointer and a stable `thread_id`. Static breakpoints via `interrupt_before` and `interrupt_after` support approval gates. Durable checkpointing — Postgres in production — allows resuming from error states. The docs warn to keep pre-interrupt work idempotent, since a node may re-run on resume. Observability, tracing, and evaluation come through LangSmith, and production deployment through the LangGraph Platform. This is the framework's answer to reflection and governance: pausing, inspecting, editing, and resuming are built into the runtime rather than layered on.

## Enterprise perspective

LangGraph fits organizations that treat agent control flow as software to be reviewed, versioned, and audited. Explicit graphs make behavior legible to staff engineers and architects, durable checkpointing gives operations a resume path after failures, and interrupts give compliance and risk teams a real pause-and-approve gate. Adoption at Klarna, Uber, and J.P. Morgan reflects that fit. The trade-off is authoring cost: you wire the topology yourself, which is more work than a high-level autonomous abstraction.

{% hint style="warning" %}
Interrupts and durable resume are only as safe as your idempotency discipline. Because a node can re-run when a graph resumes, any side effect performed before an `interrupt` — a payment, an email, an external write — can fire twice unless you design it to be idempotent. LangGraph does not guarantee exactly-once execution of external side effects for you; that remains your responsibility.
{% endhint %}

Two other constraints matter for platform decisions. LangGraph ships only Python and JS/TS libraries, so non-Python/JS stacks are out. And full observability and hosting lean on LangSmith and the LangGraph Platform, which is worth weighing if you prefer to avoid a single-vendor operational path.

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Non-idempotent work before an interrupt | Assuming a node runs exactly once | Move side effects after resume or make them idempotent, per the docs' warning. |
| Reaching for LangGraph on a linear task | Treating it as a default chain library | Use it only when you need branching, cycles, or persistence; otherwise a simple chain suffices. |
| Losing conversation continuity | Passing a new `thread_id` each call | Reuse the `thread_id` to resume; use a new one only to start fresh. |
| Concurrent state clobbering | Parallel nodes writing the same key without a reducer | Annotate the key with a reducer such as `add_messages` so updates merge deterministically. |
| Expecting durable resume without persistence | Running interrupts without a checkpointer | Configure a checkpointer (Postgres in production) and a stable `thread_id`. |

## Key takeaways

- LangGraph is a runtime: the developer authors control flow as a StateGraph, and the framework enforces durability and pausing around it.
- Execution runs on a Pregel-inspired Bulk Synchronous Parallel super-step model, with per-key reducers merging concurrent state updates deterministically.
- Checkpointers give thread-scoped memory and durable resume; a Store gives cross-thread long-term memory outside graph state.
- Human-in-the-loop is first-class: `interrupt()` persists exact state and waits, resuming via `Command(resume=...)`.
- Cyclic graphs are first-class, so ReAct-style loops via `create_react_agent` and `ToolNode` are natural rather than bolted on.
- The cost is authoring effort and a Python/JS-only footprint, with observability and hosting leaning on LangSmith and the LangGraph Platform.

## What's next

Where LangGraph asks you to author the graph, the next page examines a framework that leans toward a lighter agent abstraction — see [OpenAI Agents SDK](./openai-agents-sdk.md).

**Further reading:**

- https://docs.langchain.com/oss/python/langgraph/overview
- https://docs.langchain.com/oss/python/langgraph/persistence
- https://docs.langchain.com/oss/python/langgraph/interrupts
- https://github.com/langchain-ai/langgraph
