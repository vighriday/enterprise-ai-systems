---
description: >-
  How to take an agent runtime from a laptop prototype to a governed production
  service, covering packaging, state, scaling, failover, and reliability.
---

# Guide 09 — Deployment

{% hint style="info" %}
An agent runtime that works on your laptop is not a deployed AI employee. Production adds packaging, state placement, horizontal scaling of the control loop, a model gateway with failover, promotion across environments, secret handling, cost limits, and reliability primitives like queues and idempotency. This guide previews the Deployment section, where each of those becomes a concrete engineering task on Docker, Azure, and Kubernetes.
{% endhint %}

## Why this matters

The intelligence is in the model, but the employee is in the runtime, and the runtime is code you have to ship, run, and keep alive. A prototype hides the hard parts. It runs once, on one machine, with your API keys in a `.env` file, holding conversation state in a Python dictionary. None of that survives contact with production.

In production the same runtime handles many concurrent goals, restarts without losing work, fails over when a model provider degrades, and stays inside a cost ceiling you can defend to finance. The gap between the two is deployment. Skip it and you get an agent that works in the demo and pages you at 2 a.m. when a single process dies mid-task and the customer's refund is stuck in an undefined state.

Treat the runtime as a distributed system, not a script. The model is a remote dependency with latency, rate limits, and outages. The agent's memory is shared state that outlives any one request. The control loop is a long-running workload that must be interruptible and resumable. Deployment is where you make those properties real.

## Core concepts

Deployment decisions cluster around one question: where does state live, and what happens when a process holding it disappears? A stateless service holds nothing between requests, so you can run many copies and kill any of them freely. A stateful service is bound to specific data, which constrains how you scale and recover it.

| Term | Definition |
| --- | --- |
| Packaging | Bundling the runtime and its dependencies into a container image that runs identically in every environment. |
| Stateless service | A process that keeps no data between requests, so any replica can serve any request and be replaced at will. |
| State backend | The external store (database, cache, queue, object store) that holds memory, task state, and results. |
| Control loop scaling | Running many workers that each drive plan / execute / observe / reflect for different tasks concurrently. |
| Model gateway | A service in front of model providers that handles routing, retries, failover, and cost accounting. |
| Environment | An isolated copy of the system such as dev, staging, or prod, each with its own config and secrets. |
| Rollout strategy | How a new version replaces the old one, for example rolling, blue green, or canary. |
| Idempotency | The property that repeating an operation produces the same result, so retries are safe. |

## Architecture diagram

```mermaid
flowchart TB
  Client[Client or Trigger] --> LB[Load Balancer]
  LB --> API[Stateless API Service]
  API --> Queue[Task Queue]
  Queue --> Workers[Control Loop Workers]
  Workers --> Gateway[Model Gateway]
  Gateway --> Primary[Primary Model Provider]
  Gateway --> Fallback[Fallback Model Provider]
  Workers --> Memory[Memory and State Backend]
  Workers --> Tools[Tool and Integration Layer]
  Workers --> Obs[Observability and Audit Log]
  Secrets[Secret Manager] --> API
  Secrets --> Workers
  Secrets --> Gateway
```

## Deep explanation

### Packaging the runtime

Package the runtime as a container image. The image pins the interpreter, the libraries, and the runtime code so the version you test is the version that runs. Keep the image small and single-purpose: one image for the API service, the same or a sibling image for the workers. Do not bake secrets or environment-specific config into the image. Configuration arrives at runtime through environment variables and mounted secrets, so one image promotes unchanged from dev to prod.

The Deployment section builds this out with Docker for the image, then Kubernetes to schedule replicas, restart failed containers, and roll new versions. Azure provides the managed surface around it: a container registry, a secret store, and managed databases.

### Stateless services and where state lives

Make the request-handling tier stateless. The API service accepts a goal, writes it to durable storage, and returns. It holds nothing in process memory that it cannot afford to lose. That single decision lets you run many replicas behind a load balancer and replace any of them during a deploy or a crash.

All state that must survive lives in a backend outside the process. Task state and step history live in a database. Working memory and short-lived context live in a cache. Large artifacts live in object storage. Pending work lives in a queue. When a worker dies mid-task, another worker picks up the same task from the queue and reads its state from the database. Nothing is lost because nothing important was ever only in memory.

### Scaling the control loop

The control loop is the long-running part: plan, execute a tool call, observe the result, reflect, repeat. Run it as a pool of workers separate from the API tier. Workers pull tasks from the queue, so you scale throughput by adding workers, and the queue absorbs bursts instead of dropping them.

Design each loop step to be checkpointed. After every step, persist the updated task state before starting the next one. A task then becomes a sequence of resumable steps rather than one unbreakable run. This is what makes a worker crash a non-event: the replacement resumes from the last checkpoint instead of restarting the goal or, worse, repeating a side effect.

### Model gateway and failover

Route every model call through a gateway rather than calling providers directly from worker code. The gateway centralizes the concerns that otherwise scatter across the codebase: authentication to providers, retries with backoff, timeouts, failover to a secondary provider or model when the primary is rate-limited or down, and per-request cost accounting.

This matters because the model is your least reliable dependency. Providers have outages, rate limits, and latency spikes. With a gateway you change routing and failover policy in one place, and you get a single point to measure spend. Without one, an outage means editing and redeploying every worker.

### Environments and rollout

Run at least three environments: dev for active development, staging as a production-shaped rehearsal, and prod for real business responsibility. Each has its own secrets, its own model keys or budget, and its own data. Never let a dev run touch production tools or customer data.

Promote a version by moving the same image forward and changing config, not by rebuilding. For the rollout itself, prefer a canary: send a small share of traffic to the new version, watch error rate, latency, and cost, then widen. Blue green keeps a full second environment ready for instant switch and rollback. Because workers are stateless and tasks are checkpointed, a rollback drains in-flight work cleanly instead of stranding it.

### Secrets, cost control, and reliability

Keep secrets in a managed secret store and inject them at runtime. Provider keys, database credentials, and tool tokens never live in the image or in source control. Rotate them without redeploying code.

Enforce cost control at the gateway with per-task and per-tenant budgets, plus a hard ceiling that stops a runaway loop. An agent that retries forever is a bill that grows forever, so give every loop a step limit and a spend limit.

Reliability rests on queues and idempotency. The queue decouples arrival from processing and gives you retries for free. Idempotency keeps those retries safe: tag each side-effecting operation with a key so that issuing the same refund twice does nothing the second time. Together they turn a partial failure into a resumable one.

## Enterprise perspective

For an enterprise, deployment is where governance stops being a document and becomes infrastructure. The audit log is only trustworthy if every worker writes to it and no path around it exists. Cost is only controllable if every model call passes the gateway. Access is only enforceable if secrets are scoped per environment and per tool. These are deployment decisions, made once in the topology, not features bolted on later.

The reliability primitives also carry compliance weight. Idempotency is not only an engineering nicety; it is the difference between "the system charged the customer once" and an incident report. Checkpointed state is what lets you answer "what had the employee done at 3:07 a.m. when it failed?" during a review.

{% hint style="warning" %}
The most expensive production incident with agents is a non-idempotent side effect inside a retried loop. A worker sends an email, crashes before recording it, and the replacement sends it again. Assign an idempotency key to every external action before you scale the worker pool, not after the duplicate hits a customer.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Holding task state in process memory | It is the fastest way to get a demo working | Move all durable state to a database, cache, or queue and keep services stateless |
| Calling model providers directly from workers | It is one fewer component to build | Route every call through a gateway that owns retries, failover, and cost accounting |
| Sharing one set of secrets across environments | Copying config is quicker than scoping it | Give each environment its own scoped secrets in a managed store |
| No step or spend limit on the loop | The happy path never hits the ceiling | Enforce hard step and budget limits per task at the gateway |
| Retrying side effects without idempotency | Retries look free until they duplicate an action | Tag every external action with an idempotency key before scaling workers |
| Rebuilding the image per environment | It feels safer to build fresh each time | Promote one image and change only injected config |

## Key takeaways

- Package the runtime as a container image with config and secrets injected at runtime, and promote the same image across environments.
- Keep request-handling services stateless; put memory, task state, artifacts, and pending work in external backends.
- Scale the control loop as a pool of queue-driven workers, and checkpoint every step so a crash resumes instead of restarts.
- Route all model calls through a gateway that owns retries, failover, and cost accounting.
- Enforce cost control with per-task and per-tenant budgets and hard step limits.
- Make every side-effecting action idempotent so queue-driven retries are safe.

## What's next

Continue to the [Framework Analysis Overview](../frameworks/README.md) to see how existing agent frameworks implement, or skip, the deployment properties described here.

**Further reading:** ../resources/glossary.md
