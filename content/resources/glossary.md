---
description: >-
  An alphabetical reference for every core term used across Enterprise AI Systems, from Agent to Vector store.
---

# Glossary

{% hint style="info" %}
This page defines every term the site relies on, in one place. Use it as a lookup while reading the other chapters. The definitions are deliberately short and operational: they describe what each term means inside a production AI employee, not the broadest possible academic sense. When a term appears in another page, it carries the meaning given here.
{% endhint %}

## Why this matters

Enterprise AI systems borrow vocabulary from machine learning, distributed systems, security, and observability. The same word often means different things to different teams. When a security architect says "policy" and an ML engineer says "policy," they rarely mean the same thing. A shared glossary removes that ambiguity so design reviews, incident postmortems, and vendor evaluations stay grounded.

You need one authoritative reference because the cost of a misunderstood term is real. If your team conflates a guardrail with a policy engine, or treats episodic memory as if it were semantic memory, you build the wrong controls and debug the wrong layer. Precise language is how staff engineers and enterprise architects keep large systems legible to each other.

## Core concepts

The site's mental model runs through every definition below. The model is a stateless LLM. The runtime is everything around it: memory, tools, the control loop, and governance. An agent is a model plus a runtime pursuing a goal. An AI employee is an agent deployed against real business responsibility, under governance and observability, in production.

| Term | Definition |
| --- | --- |
| Agent | A model plus a runtime pursuing a goal through plan, execute, observe, reflect. The unit of autonomy. |
| AI employee | An agent deployed against real business responsibility, under governance and observability, in production. |
| ABAC | Attribute-Based Access Control. Grants access from attributes of the user, resource, action, and context rather than fixed roles. |
| ATO | Account Takeover, or in a governance context Authority To Operate. Both concern who or what is allowed to act; disambiguate per page. |
| Checkpointing | Persisting an agent's state at a step boundary so a run can resume, retry, or be audited after a failure. |
| Control loop | The runtime cycle that drives an agent: decide next action, call a tool, observe the result, update state, repeat. |
| Embeddings | Numeric vectors that represent text or other data so similar meanings sit close together in vector space. |
| Episodic memory | A record of specific past events and interactions, tied to time and context. What happened, when, with whom. |
| Guardrail | A runtime check that constrains inputs or outputs, blocking unsafe or out-of-policy actions before they take effect. |
| Handoff | Transfer of a task from one agent or human to another, carrying enough context to continue the work. |
| HITL | Human-in-the-loop. A design where a person approves, edits, or rejects an agent action before it commits. |
| Idempotency | The property that repeating an operation produces the same result as running it once. Essential for safe retries. |
| LLM | Large Language Model. The stateless model that generates text from a prompt. The intelligence, not the employee. |
| MCP | Model Context Protocol. An open standard for connecting models to tools and data sources through a uniform interface. |
| Memory | The runtime's retained state. Split into working, short-term, long-term, semantic, episodic, and procedural. |
| Model gateway | A service that fronts one or more model providers, adding routing, auth, rate limiting, logging, and failover. |
| Observability | The ability to understand system behavior from its outputs: traces, metrics, and logs across every agent step. |
| Orchestrator | The runtime component that coordinates multiple agents, tools, or steps toward a shared goal. |
| Planner | The component that decomposes a goal into an ordered set of steps or subtasks for the agent to execute. |
| Policy engine | A service that evaluates rules to decide whether an action is permitted, given identity, resource, and context. |
| Procedural memory | Retained knowledge of how to perform tasks: reusable workflows, skills, and learned action sequences. |
| RAG | Retrieval-Augmented Generation. Fetching relevant documents at query time and adding them to the prompt as context. |
| ReAct | A pattern that interleaves reasoning steps with actions, so the model thinks, acts, observes, then thinks again. |
| Reflection | A step where the agent evaluates its own output or plan and revises before continuing. |
| Runtime | The system around the model: memory, tools, control loop, and governance. Where the employee actually lives. |
| RBAC | Role-Based Access Control. Grants access from roles assigned to users rather than per-user rules. |
| Sandbox | An isolated environment where an agent runs code or tools without reaching production systems or data. |
| Semantic memory | General facts and knowledge independent of when they were learned. What is true, not what happened. |
| Short-term memory | Context held for the current task or session, typically the recent conversation and intermediate results. |
| Span | A single timed unit of work within a trace, such as one tool call or one model invocation. |
| State store | The persistent backend that holds an agent's state, checkpoints, and memory between steps and sessions. |
| Tool | A function or API the agent can call to act on the world: query a database, send an email, run code. |
| Tool calling | The mechanism by which a model requests a tool invocation with structured arguments the runtime executes. |
| Trace | The end-to-end record of a single request across all spans, showing the full path of an agent run. |
| Vector store | A database that indexes embeddings for similarity search, powering retrieval in RAG and semantic memory. |
| Working memory | The active scratchpad the agent uses within a single reasoning step, holding the immediate context in play. |

## Architecture diagram

```mermaid
flowchart LR
    Model[LLM stateless model]
    subgraph Runtime
        Loop[Control loop]
        Mem[Memory and state store]
        Tools[Tools and MCP]
        Gov[Governance policy and guardrails]
    end
    Obs[Observability traces spans]
    Model --> Loop
    Loop --> Mem
    Loop --> Tools
    Loop --> Gov
    Loop --> Obs
    Gov --> Obs
```

## Deep explanation

### How the memory terms fit together

The memory terms are the ones most often confused. Working memory is the scratchpad inside one reasoning step. Short-term memory spans the current session. Long-term memory persists across sessions. Semantic, episodic, and procedural describe the kind of content, not the retention window: facts, events, and skills. A single agent uses several of these at once, backed by a state store and a vector store.

### How the access terms fit together

RBAC, ABAC, and the policy engine form a chain. RBAC and ABAC are models for deciding access. A policy engine is the runtime service that evaluates those models against a request. A guardrail is narrower still: an inline check on a specific input or output. You will often see all three in one system, each operating at a different granularity.

### How the observability terms fit together

A trace is the whole run. A span is one step inside it. Together they let you reconstruct what an agent did, in what order, and how long each part took. Checkpointing is related but distinct: it saves state for recovery, while tracing records behavior for analysis.

## Enterprise perspective

Treat this glossary as a living contract between teams. When you standardize on these terms in design docs, tickets, and dashboards, reviews move faster and incidents are easier to triage because everyone points at the same layer. Wire the terms into your telemetry: name your spans, traces, and checkpoints consistently so the words on this page match the fields in your logs.

{% hint style="warning" %}
Do not let vendor marketing redefine these terms for you. A product that calls a simple keyword filter a "policy engine," or labels a fixed prompt template as "memory," is stretching the vocabulary. Hold each claim against the definitions here before you build architecture around it.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Treating semantic and episodic memory as one thing | Both are called long-term memory | Separate by content type: facts versus timestamped events |
| Confusing a guardrail with a policy engine | Both block actions | Guardrails are inline checks; policy engines evaluate rules centrally |
| Using RBAC where ABAC is needed | Roles are simpler to start with | Move to attributes when access depends on context, not just role |
| Assuming tool calls are idempotent | Retries feel safe by default | Design tools to be idempotent or add dedup keys before retrying |
| Reading spans as separate runs | Traces and spans look similar in tools | A trace is the whole run; spans are its steps |

## Key takeaways

- The model is stateless; the runtime holds memory, tools, the control loop, and governance.
- Memory splits by window (working, short-term, long-term) and by content (semantic, episodic, procedural).
- RBAC and ABAC decide access; a policy engine evaluates it; a guardrail checks a single action.
- Traces record whole runs, spans record steps, and checkpoints save state for recovery.
- Keep these terms consistent across design docs, code, and telemetry so teams stay aligned.

## What's next

Continue to the curated reading list in [Books](../resources/books.md) to go deeper on the systems and patterns behind these terms.

**Further reading:** your internal architecture wiki and term registry — _add link_
