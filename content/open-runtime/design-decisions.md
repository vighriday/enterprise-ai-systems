---
description: >-
  The architectural decisions that shape the open runtime, recorded ADR-style with rationale, trade-offs, and the failure modes each choice avoids.
---

# Design Decisions

{% hint style="info" %}
This page records the load-bearing architectural decisions behind the open runtime. Each decision is written in the style of an Architecture Decision Record (ADR): the choice, why it was made, and what you give up. Read it when you need to understand *why* the runtime is shaped the way it is, or when you are proposing a change that touches one of these boundaries. The model supplies the intelligence; these decisions define the employee around it.
{% endhint %}

## Why this matters

An agent runtime is not one program. It is a set of services that turn a stateless model into an AI employee: memory, tools, a control loop, policy, and audit. Where you draw the lines between those services determines how the system scales, who can change it safely, and what breaks under load.

Decisions made implicitly become invisible constraints. A team that co-locates state with the orchestrator does not notice until the first horizontal scale-out corrupts a session. A team that hard-wires one model vendor does not notice until that vendor rate-limits them mid-incident. Recording decisions makes the constraints explicit, so you can trade them deliberately instead of discovering them in production.

## Core concepts

An ADR captures a single decision at a point in time. It states the context, the decision, and the consequences — including the ones you dislike. The value is honesty about trade-offs, not advocacy.

| Term | Definition |
|------|------------|
| Decision record | A short document capturing one architectural choice and its consequences. |
| Orchestrator | The service running the plan-execute-observe-reflect loop. Holds no durable state. |
| State store | The external system of record for session and task state. |
| Model gateway | An abstraction that routes model calls, hiding vendor and version behind one interface. |
| Tool interface | A standard contract for exposing capabilities to the agent, MCP-compatible. |
| Policy engine | The component that authorizes actions before they run, deployed as a sidecar or middleware. |
| Event-sourced log | An append-only record of every action from which state can be rebuilt. |

## Architecture diagram

```mermaid
flowchart LR
    Client --> Orchestrator
    Orchestrator --> Gateway[Model Gateway]
    Orchestrator --> StateStore[External State Store]
    Orchestrator --> Policy[Policy Engine Sidecar]
    Orchestrator --> Tools[Tool Interface MCP]
    Orchestrator --> Memory[Memory Service]
    Orchestrator --> Audit[Event Sourced Audit Log]
    Gateway --> Vendors[Model Vendors]
    Tools --> Systems[Business Systems]
```

## Deep explanation

### ADR-1: Stateless orchestrator, external state store

**Decision.** The orchestrator holds no durable state between requests. Session and task state live in an external store (a database or a durable workflow engine).

**Rationale.** A stateless orchestrator scales horizontally: any replica can pick up any request, and a crashed replica loses nothing. This mirrors how stateless web tiers have worked for two decades.

**Trade-off.** Every step pays a read and write to the store. You accept that latency and the operational cost of running a durable backend in exchange for clean scaling and crash recovery.

### ADR-2: Model gateway abstraction

**Decision.** All model calls go through a gateway that presents one interface. Vendor, model version, and region sit behind it.

**Rationale.** Vendors change pricing, deprecate versions, and rate-limit without much notice. A gateway lets you route around a degraded provider, run A/B evaluations, and enforce token budgets in one place. It is the single choke point for retries and cost accounting.

**Trade-off.** The gateway becomes a critical dependency and a potential bottleneck. You mitigate this by keeping it thin and stateless, but you have added a hop and a component to operate.

### ADR-3: Tools via a standard interface

**Decision.** Capabilities are exposed to the agent through one contract, MCP-compatible, rather than bespoke function wiring per integration.

**Rationale.** A standard interface means a tool written once works across agents, and third-party tools drop in without runtime changes. It separates the people who build integrations from the people who build the loop.

**Trade-off.** A general contract is less expressive than a hand-tuned one. Some integrations need adapters, and the abstraction adds indirection you must debug through.

### ADR-4: Memory as a separate service

**Decision.** Memory (retrieval, summaries, long-term facts) is its own service, not code inside the orchestrator.

**Rationale.** Memory has a different scaling profile and a different data lifecycle than the control loop. Isolating it lets you tune indexes, apply retention policy, and handle deletion requests without touching orchestration.

**Trade-off.** A network boundary sits between the loop and its context. You manage consistency and latency across that boundary, and a memory outage degrades reasoning quality.

### ADR-5: Policy engine as a sidecar or middleware

**Decision.** Authorization runs in a policy engine deployed beside the orchestrator, evaluating every action before it executes.

**Rationale.** Governance must not be optional or scattered through business logic. A sidecar or middleware gives you one enforcement point, testable in isolation, that stays consistent as the agent's toolset grows. Policy changes ship without redeploying the loop.

**Trade-off.** Every action pays an evaluation cost, and a misconfigured policy can block legitimate work. You accept a small latency tax for a guarantee that no action bypasses authorization.

### ADR-6: Event-sourced audit log

**Decision.** Every action is appended to an immutable log. Current state is a projection of that log, not the source of truth.

**Rationale.** Enterprises need to answer "what did the agent do and why" after the fact. An append-only log gives you a complete, tamper-evident record for audit, debugging, and replay.

**Trade-off.** Event sourcing adds design complexity: you manage projections, schema evolution, and storage growth. It is heavier than a mutable table, and you take that on for auditability you cannot retrofit.

### ADR-7: Language and runtime choice

**Decision.** Services target a widely supported runtime with strong async I/O and mature OpenTelemetry support, packaged as containers.

**Rationale.** The workload is I/O-bound: waiting on models, tools, and stores. A runtime with good concurrency and first-class observability matters more than raw compute. Containers keep deployment portable across Kubernetes and managed platforms.

**Trade-off.** You optimize for ecosystem and operability over peak performance. A lower-level language would be faster per call but slower to build and harder to instrument.

## Enterprise perspective

These boundaries map directly to ownership. A platform team can own the orchestrator and gateway while a security team owns the policy engine and a data team owns memory and audit. Because the boundaries are real service edges, teams change their side without coordinating a monolithic release.

{% hint style="warning" %}
Do not treat these decisions as permanent. An ADR is valid until superseded. When a decision no longer holds — a new regulation, a vendor change, a scale you did not anticipate — write a new record that supersedes the old one rather than editing history. The record of *why you changed your mind* is as valuable as the original.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
|---------|----------------|-----|
| State cached in the orchestrator "for speed" | Local memory feels cheaper than a store round-trip | Keep the orchestrator stateless; cache in the external store or a shared cache |
| Calling a vendor SDK directly, bypassing the gateway | The SDK is convenient during a prototype | Route all model calls through the gateway; ban direct SDK imports in review |
| Policy checks embedded in tool code | Feels simpler than wiring a separate engine | Centralize authorization in the policy engine so no path skips it |
| Audit log treated as debug logging | The distinction is not enforced | Make the event log append-only and the system of record, separate from app logs |
| Memory coupled into the loop's deployment | One repo is easier to start with | Split memory into its own service with its own retention and deletion controls |

## Key takeaways

- The orchestrator stays stateless; durable state lives in an external store so replicas scale and recover cleanly.
- A model gateway is the one place to route, retry, budget, and evaluate model calls across vendors.
- Tools use a standard, MCP-compatible interface so integrations and the control loop evolve independently.
- Memory, policy, and audit are separate services because they have distinct lifecycles and distinct owners.
- The event-sourced log is the system of record for what the agent did — auditability you cannot bolt on later.
- Every decision is a trade-off; record the ones you make so they stay deliberate.

## What's next

Continue to the [roadmap](../open-runtime/roadmap.md) to see how these decisions evolve and which boundaries are slated to change.

**Further reading:** your internal ADR repository — _add link_.
