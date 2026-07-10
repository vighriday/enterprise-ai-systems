---
description: >-
  Why the model is a stateless function and the runtime is the durable
  engineering that turns it into an AI employee.
---

# LLMs vs Agent Runtimes

{% hint style="info" %}
The model is a stateless function: text in, text out. Everything that makes an AI employee useful — memory, tools, the control loop, retries, guardrails, identity, and observability — lives outside the model, in the runtime. Swapping the model is a config change you can do in an afternoon. Building and operating the runtime is the work that takes quarters and defines whether your system survives production. This page draws the boundary precisely so you know which side your engineering effort belongs on.
{% endhint %}

## Why this matters

Most teams starting with agents spend their first month arguing about which model to use. That is the wrong first argument. Model choice is real, but it is a reversible, low-cost decision. The runtime — the system that decides when to call the model, what to feed it, how to act on its output, and what to do when it fails — is where nearly all of your durable engineering, your operational risk, and your competitive difference will accumulate.

If you conflate the two, you make predictable mistakes. You attribute a failure to "the model" when the real cause was a missing retry or a stale memory read. You rewrite prompts when you should have fixed a tool schema. You lock your architecture to one vendor because you buried tool-calling logic inside model-specific code. Drawing a clean line between model and runtime is the difference between a system you can reason about and a black box you keep poking.

This distinction is the foundation for every later page in this site. Governance, observability, memory design, and multi-agent orchestration are all runtime concerns. Get the boundary right here, and the rest of the architecture has somewhere to stand.

## Core concepts

A language model is a pure function in the mathematical sense: given the same input tokens and the same sampling settings, it produces output tokens with no side effects and no recollection of prior calls. It does not remember your last request, cannot call an API, and holds no goal. Any apparent memory or agency you have seen is an illusion produced by the runtime feeding prior context back into each call.

The runtime is the stateful system wrapped around that function. It owns the conversation history, the tool registry, the permission model, and the loop that turns a single goal into many model calls. When people say "the agent decided to email the customer," they are describing runtime behavior. The model only produced a token sequence; the runtime parsed it, checked permissions, and executed the action.

| Term | Definition |
| --- | --- |
| Model | A stateless function mapping input text to output text. No memory, tools, goals, or actions. |
| Runtime | The stateful system around the model: control loop, tools, memory, state machine, guardrails, identity, observability. |
| Control loop | The code that repeatedly calls the model, executes chosen actions, feeds results back, and decides when to stop. |
| Tool call | A structured request the model emits and the runtime executes against a real system, returning the result as new context. |
| Context window | The bounded set of tokens the runtime assembles and sends on each model call. The model sees only this. |
| Framework | A pre-built runtime. It supplies the loop, tool plumbing, and state handling so you do not write them from scratch. |

## Architecture diagram

```mermaid
flowchart LR
    Goal[Business goal] --> RT

    subgraph RT[Runtime - the employee lives here]
        direction TB
        Loop[Control loop] --> Ctx[Context assembly]
        Ctx --> Call[Model call]
        Call --> Parse[Parse output]
        Parse --> Guard[Guardrails and permissions]
        Guard --> Exec[Tool execution]
        Exec --> Mem[Memory store]
        Mem --> Loop
        Obs[Observability] --- Loop
        Retry[Retries and error handling] --- Loop
    end

    Call --> Model[Stateless model]
    Model --> Parse
    Exec --> World[External systems]
```

The model sits at the far edge of the diagram, touched only through a single call-and-return. Everything else — assembly, parsing, permission checks, execution, memory, retries, observability — is runtime code you own.

## Deep explanation

### What people think the model does versus what the runtime actually does

The clearest way to internalize the boundary is to compare the intuition with the mechanism. Users experience one coherent "assistant." Underneath, the model does a narrow slice and the runtime does the rest.

| What people think the model does | What the runtime actually does |
| --- | --- |
| Remembers the conversation | Stores history and replays it into each call's context |
| Looks things up in a database | Detects a tool call, runs the query, returns the result as text |
| Decides to take an action | Parses the proposed action, checks permissions, then executes or blocks it |
| Stays on task across steps | Runs a loop, tracks state, and decides when the goal is met |
| Knows who the user is | Attaches identity and enforces per-user scopes on every action |
| Recovers from an error | Catches failures, retries with backoff, and reshapes context to try again |
| Refuses unsafe requests reliably | Adds input and output guardrails around the model's own filtering |

Read the right column again: that is a distributed-systems checklist, not a machine-learning one. The hard parts of an AI employee are stateful, involve external side effects, and must survive partial failure. None of that is the model.

### Why swapping models is cheap

Because the model is a stateless function behind a call boundary, replacing it is mostly a matter of changing an endpoint, a set of credentials, and a tool-schema format. Teams routinely move between providers or model versions in hours. The behavioral differences you notice — a different tone, better tool selection, fewer hallucinations — are real, and they matter for quality, but they do not force an architectural change. Your loop, memory, and guardrails stay put.

This is why treating the model as a replaceable dependency is sound engineering. Put it behind an interface. Keep provider-specific formatting in a thin adapter. Then a model upgrade becomes a routine evaluation-and-rollout task rather than a rewrite. If a model change forces you to rewrite your loop, that is a signal your runtime leaked model-specific assumptions into places they should not be.

### Why the runtime is the hard, durable engineering

The runtime is hard for the same reasons any production distributed system is hard. It holds state that can go stale or corrupt. It calls external systems that time out, rate-limit, and return errors. It grants an autonomous process permission to take real actions, which means every action needs an identity, a scope, and an audit trail. It runs a loop that can get stuck, thrash, or loop forever, so it needs step budgets and termination logic. And it must be observable, because when an AI employee makes a wrong decision at 2 a.m., you need to reconstruct exactly what context it saw and why it chose what it did.

None of these problems are solved by a better model. A more capable model can reduce how often the loop makes a poor choice, but it cannot give itself memory, cannot enforce its own permissions, and cannot retry itself against a failed API. Those guarantees come from code you write and operate. That code changes slowly, accretes institutional knowledge, and becomes the part of your system competitors cannot copy by switching vendors. That is what "durable" means here.

### Why frameworks exist: they are runtimes

When you reach for a framework to build agents, understand what you are actually buying: a pre-built runtime. It gives you a control loop, a way to register tools, a mechanism to route model output into function calls, and some state handling. It exists precisely because the runtime is the hard part, and nobody wants to rewrite a loop, a tool dispatcher, and a retry policy for every project.

This reframes framework selection. You are not choosing a way to "talk to the model" — that part is a simple HTTP call. You are choosing a runtime's opinions about memory, control flow, error handling, and observability. If those opinions match your needs, the framework saves you months. If they do not, you will fight the framework exactly where your requirements are most specific, which is usually governance and state. Evaluate frameworks as runtimes: inspect how they handle failure, permissions, and long-running state, not how elegantly they format a prompt.

### The boundary in practice

A useful test: for any capability your agent has, ask "is this a property of the function, or of the system around it?" Reasoning quality, language fluency, and instruction-following are function properties — improve them by changing the model. Persistence, action-taking, safety enforcement, recovery, and auditability are system properties — improve them by changing the runtime. Keeping this question in front of your team prevents the most common category error in agent engineering: reaching for a prompt change to fix a systems problem.

## Enterprise perspective

For an enterprise, the model-runtime boundary is a budgeting and risk decision as much as a technical one. Your defensible investment, your compliance surface, and your operational maturity all live in the runtime. Vendors will compete hard to sell you the model, because that is the commoditizing layer; the runtime is where you accumulate the assets that make your AI employees yours.

Organize your teams and your spend accordingly. Model evaluation is a recurring, bounded activity. Runtime engineering — memory architecture, permission models, observability, incident response for agent actions — is the standing capability you build and staff. Treat the model as a supplier you can second-source and the runtime as the product you own.

{% hint style="warning" %}
If your agent's tool-calling, retry logic, or permission checks are entangled with a single provider's API format, you do not have a clean model boundary — you have vendor lock-in disguised as an integration. Isolate provider-specific code in a thin adapter now, while the codebase is small, so a future model change stays a config change instead of becoming a migration project.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Blaming the model for a runtime failure | The model is visible; the loop and memory are not | Trace the full step in observability before attributing cause; check context, tools, and retries first |
| Over-investing in model selection early | Model choice feels like the important decision | Pick a reasonable model, put it behind an adapter, and move effort to the runtime |
| Building tool-calling into model-specific code | The provider SDK makes it convenient | Define tools in a provider-neutral registry; keep formatting in one adapter |
| Expecting the model to remember | Conversations feel continuous to users | Own history in a memory store and replay it into each call explicitly |
| Trusting the model to enforce safety alone | The model refuses some unsafe requests | Add runtime input and output guardrails and permission checks around every action |
| Treating a framework as a model client | Framework and model calls look similar in code | Evaluate the framework as a runtime: judge its failure, state, and permission handling |

## Key takeaways

- The model is a stateless function: text in, text out, no memory, tools, goals, or actions.
- The runtime is everything else — control loop, memory, tools, guardrails, identity, observability — and it is where the employee lives.
- Swapping models is cheap and reversible; runtime engineering is the hard, durable, defensible work.
- Nearly every "the agent did X" behavior is runtime behavior, not model behavior.
- Frameworks exist because the runtime is the hard part — they are pre-built runtimes with opinions you must evaluate.
- Isolate provider-specific code in a thin adapter so model changes stay config changes, not migrations.

## What's next

Now that the model-runtime boundary is clear, the next page assembles these runtime components into a complete production system in [Enterprise Architecture](../foundations/enterprise-architecture.md), showing how memory, tools, governance, and the control loop fit together at scale.

**Further reading:** [Glossary](../resources/glossary.md) for precise definitions of model, runtime, and control loop, and [Research papers](../resources/research-papers.md) for foundational work on agent loops and tool use.
