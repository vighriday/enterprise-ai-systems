---
description: >-
  The concrete component architecture of an open AI-employee runtime: services, data flow, and deployment shape.
---

# Architecture

{% hint style="info" %}
This page specifies the component architecture of the open runtime: the services that turn a stateless model into a governed AI employee. You get a named set of components (intake, orchestrator, planner, tool registry and sandbox, memory, model gateway, policy engine, observability, state store, identity), how a request flows through them, and how they are deployed. Treat it as a reference topology you can map onto your own stack, not a fixed product.
{% endhint %}

## Why this matters

Most teams start with a single process that calls a model, appends tool results, and loops. That works for a demo. It fails in production because there is no seam to insert governance, no place to store durable state, and no way to trace what the agent did. When an incident happens, you cannot answer "what did it see, decide, and call."

An explicit component architecture gives you those seams. Each responsibility lives in a service with a clear boundary, so you can secure it, scale it, observe it, and replace it. The model stays stateless; the runtime holds everything that makes the behavior accountable.

## Core concepts

The runtime is a set of cooperating services. The model is a dependency called through one gateway, never embedded in business logic.

| Component | Responsibility | Typical backing tech |
| --- | --- | --- |
| Intake / API | Accepts requests and events, authenticates callers, normalizes input | HTTP/gRPC service, API gateway |
| Orchestrator | Runs the control loop: plan, execute, observe, reflect | Stateful service or workflow engine |
| Planner | Turns a goal into ordered steps and tool selections | Model-driven, prompted through the gateway |
| Tool registry | Declares available tools, schemas, and scopes | Service with a schema catalog |
| Sandbox | Executes tool calls under isolation and limits | Container / microVM per call |
| Memory service | Stores and retrieves durable context | Pluggable: vector DB, SQL, object store |
| Model gateway | Single egress to model providers | Proxy with routing and rate limits |
| Policy engine | Evaluates guardrails before and after actions | OPA / rules service |
| Observability | Traces, metrics, logs, audit records | OpenTelemetry, Prometheus |
| State store | Holds run state and step history | Durable database |
| Identity | Issues and verifies agent and caller identity | OAuth/OIDC, secrets manager |

## Architecture diagram

```mermaid
flowchart TD
  Caller[Caller or Event Source] --> Intake[Intake API]
  Intake --> Identity[Identity and Auth]
  Intake --> Orchestrator[Orchestrator Control Loop]
  Orchestrator --> Planner[Planner]
  Planner --> Gateway[Model Gateway]
  Orchestrator --> Policy[Policy and Guardrail Engine]
  Orchestrator --> Registry[Tool Registry]
  Registry --> Sandbox[Tool Sandbox]
  Orchestrator --> Memory[Memory Service]
  Memory --> Stores[Vector SQL Object Stores]
  Orchestrator --> State[State Store]
  Gateway --> Provider[Model Provider]
  Orchestrator --> Obs[Observability and Tracing]
  Sandbox --> Obs
  Policy --> Obs
  Gateway --> Obs
```

## Deep explanation

### Intake and identity

The intake service is the only public surface. It accepts synchronous requests and asynchronous events, authenticates the caller through the identity component, and rejects anything that fails schema validation. Identity issues short-lived credentials for the agent itself, so downstream calls carry the agent's identity and the originating caller's context. Secrets for tools and providers live in a secrets manager, never in the intake payload.

### Orchestrator and planner

The orchestrator owns the control loop. On each turn it reads current run state, asks the planner for the next step, checks that step against policy, executes it, records the observation, and decides whether to continue. The planner is model-driven: it prompts through the gateway and returns a proposed plan or tool call. Keeping the planner separate from the orchestrator means you can change planning strategy without touching the loop that enforces limits and writes state.

### Tools, registry, and sandbox

Tools are declared in the registry with a name, an input/output schema, and the scopes they require. The orchestrator never calls a tool directly. It resolves the tool through the registry, confirms the agent holds the required scope, and dispatches execution to the sandbox. The sandbox runs each call in an isolated container or microVM with CPU, memory, network, and time limits. Isolation contains a tool that misbehaves and gives you a clean boundary for egress control.

### Memory and state

Two stores serve different needs. The state store holds run state: the current step, the step history, and the status of the run. It is transactional and authoritative, so a crashed orchestrator can resume. The memory service holds durable knowledge the agent recalls across runs, and it is pluggable: a vector database for semantic recall, SQL for structured facts, object storage for artifacts. Separating volatile run state from durable memory keeps recovery simple and retrieval flexible.

### Model gateway and policy

Every model call goes through the gateway. It centralizes provider routing, rate limiting, cost accounting, retries, and prompt/response logging. Because it is the single egress, you can swap providers or apply per-tenant limits in one place. The policy engine runs at two points: before an action, to decide whether the agent may take it, and after an action, to check the output before it is returned or persisted. Policies cover data handling, allowed tools, spend caps, and content rules.

### Observability

Observability is not a sidecar you add later. The orchestrator emits a trace per run, with a span per step, correlated by run ID. Tool calls, model calls, and policy decisions attach to that trace. Metrics track latency, cost, error rates, and policy denials. Audit records capture who asked, what the agent decided, and which tools it invoked, which is what an incident review and a compliance auditor both need.

## Enterprise perspective

Map these components onto services you already run. The model gateway can sit behind your existing API gateway. The policy engine can be an Open Policy Agent deployment. Identity should reuse your OIDC provider and RBAC rather than a bespoke scheme. The state store and memory stores are ordinary databases with ordinary backup and access controls.

{% hint style="warning" %}
Do not collapse the state store and the memory service into one database because it looks simpler. Run state needs transactional recovery; durable memory needs flexible retrieval and often a different engine. Merging them couples your recovery path to your retrieval path, and you will regret it during an outage.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Calling the model provider directly from the loop | Fewer moving parts early on | Route all model calls through the gateway |
| Executing tools in the orchestrator process | Sandboxing feels like overhead | Dispatch every tool call to an isolated sandbox |
| Storing run state only in memory | The demo never crashed | Persist run state to a durable, transactional store |
| Adding tracing after launch | Observability treated as optional | Emit traces and audit records from the first run |
| One giant service for everything | Boundaries take design effort | Split by responsibility so each seam is governable |

## Key takeaways

- The runtime is a set of services around one stateless model, not a single loop.
- Intake and identity are the only trusted entry; every model call exits through the gateway.
- The orchestrator runs the loop; the planner proposes; the policy engine decides.
- Tools run in a sandbox, resolved through a registry that carries scopes.
- Keep volatile run state and durable memory in separate stores.
- Trace and audit every run from day one, not after an incident.

## What's next

Continue to [Design Decisions](../open-runtime/design-decisions.md) to see the trade-offs behind this topology and the alternatives considered for each component.

**Further reading:** OpenTelemetry tracing model, Open Policy Agent policy design, and your own runtime service catalog — _add link_.
