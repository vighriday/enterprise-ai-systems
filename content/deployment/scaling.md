---
description: >-
  How to scale agent workloads when the binding constraint is model rate limits and cost, not CPU.
---

# Scaling

{% hint style="info" %}
Scaling an AI employee is not the same as scaling a web service. Your workers spend most of their wall-clock time waiting on model APIs and tools, and your hard ceiling is usually a rate limit or a budget, not a core count. This page covers the real bottlenecks (model throughput, tool throughput, memory stores, cost) and the patterns that hold under load: queue-based distribution, stateless workers with external state, concurrency limits and backpressure, batching, caching, model routing, and spend caps.
{% endhint %}

## Why this matters

An agent request is expensive and slow in ways a normal HTTP handler is not. A single "task" can fan out into ten model calls, each taking seconds, each billed per token. When you go from ten users to ten thousand, you do not run out of CPU first. You hit the model provider's requests-per-minute limit, exhaust your tool integration's quota, saturate your vector store, or blow through the monthly budget by Tuesday.

That changes how you scale. Adding replicas does nothing if every replica competes for the same shared rate limit. The work is to shape demand, place it against the right model, and cap spend before it caps you. Get this wrong and the system does not fall over cleanly; it degrades into timeouts, partial task completions, and a surprise invoice.

## Core concepts

The runtime scales by decoupling arrival of work from execution of work, keeping workers stateless, and treating tokens and dollars as first-class capacity units.

| Term | Definition |
| --- | --- |
| Bottleneck | The first resource to saturate as load rises. For agents this is usually model rate limits or cost. |
| Queue | A durable buffer between request intake and worker execution, absorbing spikes so nothing is dropped. |
| Stateless worker | A process holding no task state between steps; all state lives in an external store, so any worker can resume any task. |
| Backpressure | A signal that slows or rejects intake when downstream capacity is full, instead of overloading it. |
| Concurrency limit | A cap on in-flight calls to a given dependency, protecting shared rate limits and quotas. |
| Model routing | Sending each request to the cheapest model that can do the job, escalating only when needed. |
| Spend cap | A hard budget ceiling per tenant, task, or time window that halts work before overspend. |

## Architecture diagram

```mermaid
flowchart LR
  I[Intake API] -->|enqueue| Q[Task Queue]
  Q --> WP[Worker Pool]
  WP --> RL[Model Rate Limiter]
  RL --> M[Model Providers]
  WP --> TG[Tool Gateway]
  TG --> EXT[External Tools and APIs]
  WP --> ST[External State Store]
  WP --> VS[Vector Store]
  WP --> CA[Response Cache]
  MB[Budget Controller] --> WP
  I -->|429 when full| BP[Backpressure Signal]
```

## Deep explanation

### Find the real bottleneck first

Before scaling anything, measure where time and money go. Instrument each step with latency, token counts, and call volume per dependency. In almost every agent system, three numbers dominate: model requests per minute, tool calls per minute, and cost per completed task. CPU and memory on the workers are usually idle capacity, because the workers are blocked on network calls. Scale against the number that is actually near its ceiling.

### Queue-based work distribution

Put a durable queue between intake and execution. The intake API accepts a task, writes it to the queue, and returns immediately. A pool of workers pulls tasks at whatever rate downstream capacity allows. This absorbs bursts, gives you retries with visibility timeouts, and lets you add or remove workers without touching the client. Use dead-letter queues for tasks that fail repeatedly so one poisoned input does not stall a partition.

### Stateless workers plus external state

Keep the full task state, conversation history, plan, and intermediate results in an external store such as Postgres, Redis, or an object store, not in worker memory. When a worker holds no state, you can kill it, autoscale it, or move a task to another worker mid-flight without losing progress. This is what makes horizontal scaling and clean rollouts possible; it is the same discipline that keeps twelve-factor web apps portable, applied to long-running agent tasks.

### Concurrency limits and backpressure

Every shared dependency needs a concurrency limit. Cap in-flight model calls below the provider's rate limit, cap tool calls below the integration's quota, and cap vector queries below what the store handles without latency spikes. When the queue depth or in-flight count crosses a threshold, apply backpressure: return HTTP 429 at intake, slow the pull rate, or shed low-priority work. Rejecting cleanly is better than accepting work you cannot finish.

### Batching and caching

Batch where the dependency supports it. Many embedding and model endpoints let you send multiple inputs per request, cutting per-call overhead and helping you stay under request-count limits. Cache aggressively: identical or near-identical prompts, tool results that do not change often, and embeddings for repeated documents. A cache hit is the cheapest and fastest call you can make, because it is no call at all.

### Model routing: cheap versus expensive

Do not send every request to your largest model. Route by difficulty. Classification, extraction, and short-form replies often run well on a small, cheap model; only escalate to a frontier model for hard reasoning or long-context work. A router that picks the smallest sufficient model, with a fallback to escalate on low confidence, typically cuts cost by a large fraction while keeping quality where it matters.

### Spend caps

Set hard budget ceilings per tenant, per task, and per time window, enforced in code, not in a spreadsheet. A budget controller tracks accumulated cost and halts or downgrades work when a cap is hit. This turns cost from an after-the-fact surprise into an enforced limit, and it contains blast radius when a bug puts an agent into a retry loop.

## Enterprise perspective

At enterprise scale, cost is a capacity resource you plan like any other. Forecast token spend per workload, negotiate provisioned throughput with your model provider where volume justifies it, and give each tenant its own quota so one heavy customer cannot starve the rest. Track cost per completed task as a core operational metric alongside latency and success rate.

{% hint style="warning" %}
The most common production incident is not a crash. It is a runaway agent, stuck in a plan-execute loop, quietly spending thousands of dollars in tokens before anyone notices. Enforce per-task step limits and per-tenant spend caps in the runtime, and alert on cost velocity, not just total spend.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Adding replicas to fix throughput | Habit from stateless web scaling | Find the real ceiling first; more replicas do nothing against a shared rate limit |
| Holding task state in worker memory | Feels simpler during a prototype | Move all state to an external store so any worker can resume any task |
| No concurrency limit on model calls | Rate limits are invisible until you hit them | Cap in-flight calls below the provider limit and apply backpressure at intake |
| Sending every task to the biggest model | One model is easier to reason about | Route by difficulty; escalate only when a small model is insufficient |
| Treating cost as a monthly report | Billing is decoupled from execution | Enforce per-task and per-tenant spend caps in code and alert on cost velocity |
| No batching or caching | Each call is written in isolation | Batch embeddings and cache repeated prompts, tool results, and embeddings |

## Key takeaways

- The binding constraint on agent workloads is usually model rate limits and cost, not CPU or memory.
- A durable queue plus a worker pool decouples intake from execution and absorbs spikes safely.
- Stateless workers with external state make horizontal scaling, autoscaling, and clean rollouts possible.
- Concurrency limits and backpressure protect shared rate limits and quotas; reject cleanly rather than overload.
- Batching, caching, and model routing cut both latency and spend without changing behavior where it matters.
- Enforce spend caps and step limits in the runtime so a runaway agent cannot spend without bound.

## What's next

Continue to the [Glossary](../resources/glossary.md) for precise definitions of the terms used across this site, from model and runtime to backpressure and spend cap.

**Further reading:** your provider's published rate limits and provisioned-throughput options (_add link_), and your own cost-per-task dashboard (_add link_).
