---
description: >-
  A component-level map of a production agent runtime and how intake, control
  loop, tools, memory, models, policy, and observability fit together.
---

# Guide 02 — Enterprise Agent Runtime

{% hint style="info" %}
The model is a stateless function: text in, text out. Everything that makes an agent behave like an employee — memory, tools, a control loop, governance — lives outside the model in the runtime. This guide gives you the whole runtime as a set of connected subsystems, then hands each subsystem to a later guide. Read it as a systems diagram, not a tutorial. By the end you should be able to point at any production incident and name the component responsible.
{% endhint %}

## Why this matters

When teams first ship an agent, they wire a model to a few tools inside a single function and call it an architecture. It demos well. It fails in production for reasons that have nothing to do with the model: a tool times out and the loop spins forever, two tasks write to the same memory key, a prompt injection triggers a refund with no approval step, and nobody can reconstruct what happened because there are no traces.

Every one of those failures maps to a missing or weak runtime component. The model was fine. The system around it was not.

Treating the runtime as an explicit set of subsystems changes how you build and how you debug. You get named boundaries with owners, contracts, and failure modes. You can test the planner without a live model. You can swap the model gateway without touching memory. You can answer an auditor's question by reading a trace instead of guessing. This is the same discipline you already apply to any distributed system — you are just applying it to one where a language model sits at the center of the control loop.

## Core concepts

The runtime is the set of long-lived components that turn a stateless model into a goal-pursuing employee. Each component has one job. The value is in how they connect.

| Term | Definition |
| --- | --- |
| Task intake | The entry point that accepts a goal from a trigger and enqueues it as a durable unit of work. |
| Orchestrator | The control loop that drives plan, execute, observe, reflect until the task is done or stopped. |
| Planner | The component that turns a goal into an ordered set of steps and revises them as evidence arrives. |
| Tool registry | The catalog of actions the agent may take, each with a typed schema and permissions. |
| Execution sandbox | The isolated environment where tool calls actually run, bounded in time, network, and credentials. |
| Memory subsystem | The store that gives the agent context across steps and across tasks, short-term and long-term. |
| Model gateway | The single path to every model call, handling routing, retries, caching, and cost accounting. |
| Policy layer | The guardrails that inspect and can block inputs, plans, tool calls, and outputs. |
| Observability | The tracing and metrics that make every run reconstructable after the fact. |
| State store | The durable record of each task's status, step history, and results. |

## Architecture diagram

```mermaid
flowchart TB
  trigger[Trigger event] --> intake[Task intake and queue]
  intake --> orch[Orchestrator control loop]
  orch --> planner[Planner]
  planner --> orch
  orch --> policy[Policy and guardrail layer]
  policy --> gateway[Model gateway]
  policy --> registry[Tool registry]
  gateway --> models[Model providers]
  registry --> sandbox[Execution sandbox]
  sandbox --> systems[External systems and APIs]
  orch --> memory[Memory subsystem]
  orch --> state[State store]
  orch --> obs[Observability and tracing]
  memory --> orch
  state --> orch
```

## Deep explanation

Work enters at the top and flows down through the control loop. Read each subsystem as a station the work passes through, and note that the orchestrator is the hub every other component connects back to.

### Task intake and queue

A trigger — a webhook, a schedule, a human request, another agent — produces a goal. Intake validates it, attaches identity and tenant context, and writes it to a durable queue as a task. The queue matters more than it looks. It decouples arrival rate from processing rate, survives a crash without losing work, and gives you one place to apply rate limits and priorities. An agent without a queue drops work the moment it restarts.

### Orchestrator and control loop

The orchestrator is the heart of the runtime. It pulls a task, then runs the loop: ask the planner for the next step, pass that step through policy, call the model gateway or a tool, observe the result, update memory and state, and decide whether to continue. It owns the step budget, the stopping conditions, and error handling. Everything else in the diagram is something the orchestrator calls. If the loop has no ceiling on steps or cost, a single confused task can run until someone notices the bill. Guide 04 covers the control loop in full.

### Planner

The planner answers one question at each turn: given the goal and what you know so far, what is the next step? Some planners produce a full plan up front and follow it; most production designs re-plan after every observation, because the first plan is written before any evidence exists. The planner is where the model does its reasoning, but the planner is a runtime component, not the model itself — it decides how the model is prompted, what context it sees, and how its output becomes a concrete step. Guide 03 is entirely about planning.

### Tool registry and execution sandbox

Tools are how the agent affects the world. The registry is the typed catalog: each tool has a name, an input schema, a description the planner reads, and a permission set. The sandbox is where a chosen tool actually executes, isolated from the rest of the runtime. Keep these two separate in your head. The registry decides what is allowed to exist; the sandbox decides what a running call can touch. The sandbox enforces timeouts, scopes credentials to the task, and limits network egress, so a tool that misbehaves fails inside a box instead of across your infrastructure. Guides 05 and 06 cover tool design and safe execution.

### Memory subsystem

The model forgets everything between calls, so the runtime remembers on its behalf. Short-term (working) memory holds the current task's context — the goal, recent steps, and observations — and is assembled into the prompt each turn. Long-term memory persists facts, past outcomes, and learned preferences across tasks, usually behind a retrieval layer. The hard problems are what to keep, what to retrieve, and how to keep two concurrent tasks from corrupting shared state. Guide 07 covers memory in depth.

### Model gateway

Every model call goes through one gateway. Centralizing this gives you routing across providers and model sizes, retries and fallbacks when a provider degrades, response caching, token and cost accounting per task and per tenant, and a single place to enforce timeouts. Scatter model calls across your codebase and you lose all of it — you cannot cap spend, cannot fail over, and cannot answer how much a given task cost. The gateway is dull infrastructure, and that is the point.

### Policy and guardrail layer

Policy sits in the path, not to the side. It inspects inputs before they reach the model, plans before they execute, tool calls before they run, and outputs before they return. It can rewrite, require human approval, or block outright. This is where you stop a prompt injection from calling a destructive tool, where you keep regulated data out of a prompt, and where high-impact actions get a human in the loop. Because it is inline, a blocked action never reaches the sandbox. Guide 08 covers governance and guardrails.

### Observability and state store

The state store is the durable record of each task: its status, every step, every tool result, the final output. Observability is the cross-cutting trace and metric layer that records the same activity for humans — latency, cost, error rates, and a step-by-step replay of any run. State keeps the agent correct across restarts; observability keeps you able to explain and improve it. Neither is optional in production, because "what did the agent do and why" is a question you will be asked, often by someone who can halt the deployment.

### How the subsystems compose

The pattern is a hub and spokes. Intake feeds the orchestrator; the orchestrator drives planner, policy, gateway, registry, memory, state, and observability; policy gates the two paths that reach the outside world. Each subsystem has a narrow contract, so you can develop, test, and replace it in isolation — mock the gateway to test planning, mock the registry to test the loop. That separation is what lets a runtime grow without turning into one tangled function.

## Enterprise perspective

The runtime, not the model, is where your engineering investment compounds. Model quality is bought from a provider and improves on their schedule; the runtime is yours to own, and it determines whether the same model behaves like a reliable colleague or a liability. Boring, well-bounded components — a durable queue, a single gateway, inline policy, complete traces — are what let you put a model in front of real business responsibility.

{% hint style="warning" %}
Do not collapse these subsystems into one function to ship faster. The merge is invisible in a demo and expensive in production: you lose the seams where you enforce budgets, isolate tool execution, and insert approvals. Every boundary you skip now becomes an incident you cannot cleanly contain later.
{% endhint %}

Owning the runtime also means owning its operations: capacity for the queue, isolation for the sandbox, retention for state and traces, and a policy set that legal and security have signed off on. Treat these as first-class services with owners and SLAs, the same way you treat any system carrying business load.

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| No task queue; work runs inline on the trigger | Faster to call the loop directly in a demo | Put a durable queue at intake so restarts and spikes never lose work |
| Model calls scattered across the codebase | Each feature adds its own call where convenient | Route every call through one model gateway for cost, retries, and routing |
| Policy checks bolted on as an afterthought | Guardrails feel like they slow delivery | Place policy inline so it can block inputs, plans, tool calls, and outputs |
| Tools execute in the main process | Skipping isolation is less setup | Run tool calls in a sandbox with timeouts, scoped credentials, and egress limits |
| No trace of a completed run | Logging deferred until something breaks | Emit structured traces and persist step history from day one |
| Treating the planner as the model | The reasoning happens there, so the line blurs | Keep planner as a runtime component that controls how the model is used |

## Key takeaways

- The runtime is a set of connected subsystems that turn a stateless model into a goal-pursuing employee.
- The orchestrator is the hub; every other component is something it calls in the control loop.
- A durable queue at intake decouples arrival from processing and survives restarts.
- One model gateway gives you cost accounting, retries, and provider routing in a single place.
- Registry decides what tools exist; the sandbox bounds what a running call can touch.
- Policy is inline, so blocked actions never reach the outside world.
- State and observability make every run correct across restarts and reconstructable after the fact.
- Guides 03 through 08 each take one of these subsystems and go deep.

## What's next

Now that you have the whole runtime in view, start with the component that decides what the agent does next: continue to [Guide 03 — Planning](../guides/03-planning.md) to see how a goal becomes an ordered, revisable set of steps.

**Further reading:** [Glossary](../resources/glossary.md) for precise definitions of runtime, agent, and AI employee.
