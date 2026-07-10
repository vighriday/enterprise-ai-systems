---
description: >-
  How an agent acts on the world through tools, and how to bound that action with
  schemas, sandboxing, idempotency, approval gates, and least privilege.
---

# Guide 05 — Execution

{% hint style="info" %}
Planning produces intent. Execution turns intent into state changes: a row written, an email sent, a refund issued. This is where an agent stops being a chatbot and becomes an employee with the ability to help and to harm. This guide covers tool calling, tool registries, schemas, sandboxing, idempotency, retries, timeouts, parallel calls, the Model Context Protocol as a tool interface, approval gates, and dry-run. The goal is a runtime where every action is typed, bounded, retryable, and auditable.
{% endhint %}

## Why this matters

A model cannot do anything on its own. It emits text. Execution is the layer that reads a structured request from the model, validates it, runs real code, and returns the result. Without this layer you have a conversation; with it you have an operator that can move money, mutate databases, and message customers.

That capability is also the largest source of production risk. A planning error costs you a wasted step. An execution error costs you a duplicate charge, a deleted table, or a message sent to the wrong recipient. The difference between a demo and a deployed AI employee is almost entirely in how disciplined the execution layer is.

You design this layer the way you design any system that touches production state: assume the caller is untrusted, assume calls will be retried, assume failures are the common case, and make the blast radius of any single action small and recoverable.

## Core concepts

A **tool** is a typed function the runtime exposes to the model. The model does not run the tool; it requests the tool by name with arguments, the runtime executes it, and the result is fed back into the loop. The set of available tools, their schemas, and their permissions live in the **tool registry**.

| Term | Definition |
| --- | --- |
| Tool | A named function with a typed input schema that the runtime can execute on the model's behalf. |
| Function calling | The mechanism by which a model emits a structured request naming a tool and its arguments. |
| Tool registry | The catalog of tools available to an agent, with schemas, permissions, and metadata. |
| Schema | A machine-checkable contract for a tool's inputs and outputs, usually JSON Schema. |
| Read-only tool | A tool that observes state without changing it; safe to retry freely. |
| Side-effecting tool | A tool that mutates external state; requires idempotency and often approval. |
| Idempotency | The property that running the same operation twice yields the same end state as running it once. |
| Sandbox | An isolated execution environment that limits what a tool can reach. |
| Approval gate | A checkpoint that pauses execution until a human or policy authorizes a specific action. |
| Dry-run | Executing a tool in a mode that computes and returns its effect without committing it. |
| MCP | Model Context Protocol, an open standard for exposing tools and resources to any compliant runtime. |
| Blast radius | The maximum damage a single tool call can cause if it goes wrong. |

## Architecture diagram

```mermaid
flowchart TD
    A[Model emits tool request] --> B[Schema validation]
    B -->|invalid| R[Return error to model]
    B -->|valid| C[Permission check]
    C -->|denied| R
    C -->|allowed| D{Side effecting}
    D -->|read only| F[Execute in sandbox]
    D -->|write| E{Approval required}
    E -->|yes| G[Pause for approval]
    G -->|approved| F
    G -->|rejected| R
    E -->|no| F
    F --> H[Apply timeout and retries]
    H --> I[Return typed result]
    I --> J[Append observation to loop]
    R --> J
```

## Deep explanation

### Function calling and schemas

The interface between model and runtime is a schema. Each tool declares its name, a description the model reads to decide when to use it, and a typed parameter definition, almost always JSON Schema. The model emits a structured request naming a tool and supplying arguments. The runtime never trusts those arguments; it validates them against the schema before doing anything.

Schemas do double duty. They constrain what the model can express, which reduces malformed calls, and they give the runtime a validation boundary. Treat schema validation as the first line of the execution pipeline. A request that fails validation never reaches your code; you return a structured error, and the model gets a chance to correct itself on the next step.

Descriptions matter more than engineers expect. The model chooses tools from their names and descriptions alone. Vague descriptions cause the wrong tool to fire. Write them like API documentation: state what the tool does, when to use it, and what it returns.

### The tool registry

The registry is the catalog of what an agent can do. It maps tool names to implementations, schemas, permission requirements, and metadata such as whether a tool is read-only or side-effecting. The registry is also where you enforce scope: a given agent sees only the tools its role permits, not the full catalog.

Keep registration explicit. Every tool an agent can call is a line you can audit. Resist the temptation to expose a generic execute-anything tool; it collapses your permission model into a single unbounded capability and makes the blast radius the entire system.

### Read-only versus side-effecting tools

Classify every tool. Read-only tools observe: search a knowledge base, look up an order, list files. They change nothing, so you can retry them freely, run them in parallel, and cache their results.

Side-effecting tools mutate external state: issue a refund, send an email, update a record, delete an object. These demand more care at every stage. They need idempotency, they often need approval, and their failures need explicit handling because a partial or duplicated write is a real-world consequence, not a retryable inconvenience.

Make the classification a property in the registry, not a comment. The runtime uses it to decide retry behavior, parallelism, and whether an approval gate applies.

### Idempotency, retries, and timeouts

Networks fail, processes restart, and the same tool request can arrive twice. If your side-effecting tools are not idempotent, a retry becomes a second charge or a second email.

The standard technique is an idempotency key: the runtime attaches a stable identifier to each side-effecting call, and the downstream system deduplicates on it. Run the same key twice and you get the same result, not a second effect. This is exactly how well-designed payment and messaging APIs behave, and your tools should mirror it.

Every tool call runs under a timeout. A tool that hangs must not stall the whole agent. On timeout you fail the call, return a typed error, and let the loop decide whether to retry, choose another tool, or escalate. Retries apply cleanly to read-only tools; for side-effecting tools, retry only when idempotency guarantees safety.

### Parallel tool calls

When a model requests several independent tools at once, run the read-only ones in parallel to cut latency. Three lookups that each take 400 milliseconds cost 400 milliseconds together, not 1200.

Parallelism is safe only when calls are independent and free of side effects. Two writes that touch the same record must not race. The runtime decides parallel versus sequential from registry metadata, not from the model's optimism about ordering.

### The Model Context Protocol

The Model Context Protocol, MCP, is an open standard for how a runtime discovers and calls tools and resources exposed by an external server. Instead of hardcoding every integration, you connect to MCP servers that advertise their tools in a common format, and your runtime consumes them through one interface.

The value is decoupling. A team can ship an MCP server for its internal systems, and any compliant agent can use it without bespoke glue. The same discipline still applies: an MCP tool is still a typed, permissioned, possibly side-effecting capability. The protocol standardizes the wiring; it does not remove your responsibility to classify, sandbox, and gate what you connect.

### Sandboxing, approval gates, and dry-run

Run tools in a **sandbox** that limits reach: scoped credentials, network egress rules, filesystem boundaries, resource caps. A tool that only needs to read one bucket gets access to that one bucket. The sandbox is what keeps a buggy or manipulated tool call from touching systems it was never meant to see.

For dangerous actions, insert an **approval gate**. The runtime pauses, surfaces the exact proposed action and its arguments, and waits for a human or a policy engine to approve or reject. Gate on impact, not on tool identity: a refund of five dollars can auto-approve while a refund of five thousand dollars stops for review.

A **dry-run** computes an action's effect and returns it without committing. It lets both the model and a human reviewer see the consequence of a write before it lands. For irreversible operations, run a dry-run first, show the diff, then commit only on explicit approval.

## Enterprise perspective

Execution is where governance becomes concrete. Every principle from your security review applies here, because this is the layer that actually touches production.

Design for **least privilege**. An agent's registry should contain the smallest set of tools its role requires, each scoped to the narrowest credentials that let it do the job. An agent that answers billing questions does not need a tool that can delete customer accounts, and the presence of such a tool is itself a liability.

Design for **blast radius**. For every side-effecting tool, ask what the worst single call could do and whether it is recoverable. Cap amounts, scope targets, require approval above thresholds, and prefer reversible operations over irreversible ones. Log every tool call, its arguments, and its result, so any action can be reconstructed after the fact.

{% hint style="warning" %}
A generic shell, SQL, or code-execution tool handed to an agent has an unbounded blast radius: one call can touch anything the credentials allow. If you must expose such a tool, sandbox it hard, scope its credentials to the minimum, force dry-run plus approval for writes, and log everything. Treat it as the most dangerous line in your registry.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Trusting model arguments unchecked | The output looks well-formed | Validate every call against its schema before executing |
| Non-idempotent side-effecting tools | Idempotency is invisible in a demo | Attach idempotency keys and deduplicate downstream |
| Retrying writes blindly | Retry logic is copied from read-only tools | Retry side effects only when idempotency makes it safe |
| One tool that can do anything | It is faster to build than many scoped tools | Split into narrow, per-capability tools with distinct permissions |
| No approval gate on dangerous actions | Gates add friction and slow the demo | Gate by impact threshold, auto-approve only low-risk actions |
| Over-broad credentials in the sandbox | Reusing an existing service account is easy | Scope credentials per tool to least privilege |
| Parallelizing writes that share state | Parallelism looks like free speed | Run only independent read-only calls in parallel |
| Committing irreversible actions directly | Dry-run seems like extra work | Dry-run, show the diff, commit on approval |

## Key takeaways

- Execution is the layer that turns model text into real state changes; it is the highest-risk part of the runtime.
- Every tool is a typed, named, permissioned function; the model requests, the runtime validates and executes.
- Classify tools as read-only or side-effecting, and let that classification drive retries, parallelism, and gating.
- Side-effecting tools need idempotency keys so retries never double an effect.
- MCP standardizes how tools are discovered and called, but not your duty to scope, sandbox, and gate them.
- Least privilege and small blast radius are the two design goals that keep execution safe in production.

## What's next

Execution produces observations, but observations alone are not judgment. Continue to [Guide 06 — Reflection](../guides/06-reflection.md) to see how an agent evaluates results, detects failure, and decides whether to retry, replan, or stop.

**Further reading:** [Glossary](../resources/glossary.md) and [Research papers](../resources/research-papers.md).
