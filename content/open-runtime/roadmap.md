---
description: >-
  A proposed, phased plan for the open runtime, from a single-agent loop to a governed multi-agent platform with a tool marketplace.
---

# Roadmap

{% hint style="info" %}
This page describes a **proposed** roadmap for the open runtime: the system that turns a stateless model into an AI employee. It is organized into four phases (v0 to v3), each with a goal and explicit exit criteria. These are milestones to aim at, not shipped guarantees. Treat dates as deliberately absent; sequence and exit criteria are what matter. The intelligence lives in the model, but the employee lives in this runtime, so the roadmap describes runtime capabilities, not model capabilities.
{% endhint %}

## Why this matters

You cannot build a runtime in one step. If you try to ship memory, governance, multi-agent coordination, and a tool marketplace at once, you get a system nobody can operate and nobody can trust. A phased roadmap forces you to prove one layer works before you add the next.

The order is not arbitrary. Each phase depends on the observability and control primitives of the phase before it. You cannot add human-in-the-loop approvals until you can trace what an agent did. You cannot run multiple agents safely until a single agent is governed. Sequencing protects you from building capability faster than you can control it.

Being honest that these are proposed milestones matters too. A roadmap that promises certainty is marketing. A roadmap that states goals, exit criteria, and open risks is engineering. This page is the second kind.

## Core concepts

A phase is a coherent increment of runtime capability with a testable exit condition. You do not advance until the exit criteria pass in a real environment, not a demo.

| Term | Definition |
| --- | --- |
| Phase | A scoped increment of runtime capability with a single goal and measurable exit criteria. |
| Exit criteria | The conditions that must hold before work on the next phase begins. |
| Control loop | The plan, execute, observe, reflect cycle the runtime runs around the model. |
| Governance | Policy, approvals, and access control that bound what an agent may do. |
| HITL | Human-in-the-loop: a person approves or rejects a step before it executes. |
| RBAC | Role-based access control: permissions granted to roles, not individuals. |
| Marketplace | A registry where tools are published, versioned, and discovered by agents. |

## Architecture diagram

```mermaid
flowchart LR
  V0[v0 Single agent loop plus tools plus tracing] --> V1[v1 Memory plus governance plus multi model]
  V1 --> V2[v2 Multi agent plus HITL approvals plus RBAC]
  V2 --> V3[v3 Scale plus tool marketplace]
  V0 -.proves.-> G0[Exit gate observability]
  V1 -.proves.-> G1[Exit gate policy and recall]
  V2 -.proves.-> G2[Exit gate safe coordination]
  V3 -.proves.-> G3[Exit gate operability at scale]
```

## Deep explanation

### v0 — Single-agent loop, tools, tracing

The goal is a single agent that runs the plan, execute, observe, reflect loop against one model, calls a small set of tools, and emits a trace for every step. This is the smallest thing that is genuinely an agent rather than a chat wrapper.

You instrument first because you cannot improve or govern what you cannot see. Every model call, tool call, input, and output goes into a structured trace, ideally over OpenTelemetry so it lands in the observability stack you already run.

Exit criteria: a task runs end to end through the loop; every step produces a trace; a tool failure is caught and surfaced rather than crashing the run; and you can replay a run from its trace.

### v1 — Memory, governance, multi-model

The goal is to give the agent memory across turns and runs, a first governance layer, and the ability to route across more than one model.

Memory means short-term working context plus a durable store the agent reads and writes deliberately, not an unbounded log dumped into the prompt. Governance at this stage is policy on what tools and data an agent may touch, enforced in the runtime rather than trusted to the prompt. Multi-model routing lets you send cheap tasks to a small model and hard tasks to a large one, with a fallback when a provider degrades.

Exit criteria: an agent recalls a fact from a prior run; a policy blocks a disallowed tool call and logs the denial; and a task completes when the primary model is switched to a fallback.

### v2 — Multi-agent, HITL approvals, RBAC

The goal is coordinated agents, human approval gates on sensitive actions, and role-based access control over tools and data.

Multi-agent means a supervisor or planner that delegates to specialized agents, with a shared trace so you can follow work across agent boundaries. HITL approvals pause a run before a defined action, such as sending money or emailing a customer, and require a person to approve. RBAC binds tool and data permissions to roles, so an agent inherits exactly the access its role allows.

Exit criteria: two or more agents complete a task with a single correlated trace; a flagged action waits for and records an approval decision; and a role change immediately changes what an agent can do.

### v3 — Scale, tool marketplace

The goal is to run many agents reliably and to let tools be published, versioned, and discovered rather than hand-wired.

Scale here is operational: horizontal execution on Kubernetes, backpressure and rate limits per model provider, cost budgets per agent, and quotas that keep one runaway agent from starving the rest. The marketplace is a registry where teams publish tools with schemas, permissions, and versions, and agents discover them at runtime under governance.

Exit criteria: the runtime sustains a defined concurrent-agent target within cost and latency budgets; a tool is published, versioned, and consumed without code changes to the runtime; and a bad tool version is rolled back without downtime.

## Enterprise perspective

Treat each phase gate as a go or no-go review, not a formality. The exit criteria are how you keep capability and control in step. Skipping a gate to reach multi-agent faster is how you ship a system that acts on real business responsibility before you can trace, bound, or reverse what it does.

{% hint style="warning" %}
Do not build v2 multi-agent coordination on top of a v0-quality trace. If you cannot follow a single agent's actions cleanly, you will not be able to debug five agents talking to each other, and an incident will become unauditable exactly when you most need the record.
{% endhint %}

Budget for the unglamorous phases. Tracing, policy enforcement, and RBAC produce no demo moment, but they are what let a regulated organization put an agent into production at all.

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Shipping multi-agent before governance | Coordination demos well and impresses stakeholders | Enforce the phase order; v2 depends on v1 policy |
| Treating exit criteria as aspirational | Pressure to move the roadmap forward | Require criteria to pass in a real environment before advancing |
| Adding memory as an unbounded prompt dump | It looks like recall without building a store | Use a deliberate read/write memory store with retrieval |
| Trusting the prompt to enforce policy | Prompts are easier than runtime checks | Enforce tool and data access in the runtime, not the model |
| Promising dates the runtime cannot meet | Roadmaps get read as commitments | State goals and exit criteria; keep dates out of the plan |

## Key takeaways

- The roadmap moves in four phases: v0 single-agent loop, v1 memory and governance, v2 multi-agent and approvals, v3 scale and marketplace.
- Each phase has explicit exit criteria that must pass in a real environment before the next phase begins.
- Observability comes first because you cannot govern or coordinate what you cannot trace.
- Governance, RBAC, and approvals are prerequisites for multi-agent work, not later polish.
- These are proposed milestones stated as goals and criteria, not dated commitments.

## What's next

Continue to the [GitHub Repository](../open-runtime/github-repository.md) page to see how these phases map onto the actual code, issues, and milestones you can follow and contribute to.

**Further reading:** OpenTelemetry tracing concepts, Kubernetes horizontal scaling docs, and your own project milestone board — _add link_.
