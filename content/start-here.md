# Start Here

{% hint style="info" %}
**Executive summary.** This page gives you a reading path based on your role and how much
time you have. It also states the mental model the rest of the documentation assumes, so
every later page builds on the same foundation.
{% endhint %}

## Why this matters

Documentation that scales to hundreds of pages fails in a predictable way: readers land in
the middle, miss the shared vocabulary, and draw conclusions the authors never intended.
This page prevents that. Read it once and the rest of the site reads as one argument rather
than a pile of articles.

## Core concepts

The whole site rests on four terms. Learn them here; every later page uses them precisely.

| Term | Definition |
| --- | --- |
| **Model** | A large language model. A stateless function: text in, text out. It has no memory, no goals, and takes no actions on its own. |
| **Runtime** | The system _around_ the model that gives it memory, tools, a control loop, and governance. The runtime is where an "employee" actually lives. |
| **Agent** | A model plus a runtime, pursuing a goal over multiple steps by planning, acting, observing, and adjusting. |
| **AI employee** | An agent deployed against real business responsibility — owning a workflow end to end, under governance and observability, in production. |

The single most important idea: **the intelligence is in the model, but the employee is in
the runtime.** Almost everything hard about enterprise AI is a runtime and operations
problem, not a modeling problem.

## Architecture diagram

```mermaid
flowchart LR
    U[Goal / task] --> R
    subgraph R[Agent runtime]
        P[Plan] --> E[Execute via tools]
        E --> O[Observe result]
        O --> Rf[Reflect]
        Rf --> P
    end
    R --> Out[Outcome + audit trail]
    M[(LLM)] -.reasoning.-> R
    Mem[(Memory)] -.state.-> R
    G[[Governance]] -.controls.-> R
```

The loop — plan, execute, observe, reflect — is the spine of this documentation. Foundations
explains it; the Guides take each stage in turn.

## Reading paths

Pick the row that matches you.

| You are | Read, in order |
| --- | --- |
| **New to agents** | Foundations (all 5) → Guides 01–06 → one framework → FAQ |
| **A founder / CTO deciding** | [What Is Enterprise AI?](foundations/what-is-enterprise-ai.md) → [AI Employees](foundations/ai-employees.md) → [Guide 07 — Governance](guides/07-enterprise-governance.md) → [Reference Architectures](resources/reference-architectures.md) |
| **An engineer building** | [LLMs vs Agent Runtimes](foundations/llms-vs-agent-runtimes.md) → [Runtime Lifecycle](foundations/runtime-lifecycle.md) → Guides 02–06 → [Framework Analysis](frameworks/README.md) → [Building an Open Runtime](open-runtime/vision.md) |
| **An enterprise architect** | [Enterprise Architecture](foundations/enterprise-architecture.md) → Guides 07–09 → all of [Deployment](deployment/docker.md) |
| **In a hurry (30 min)** | [What Is Enterprise AI?](foundations/what-is-enterprise-ai.md) → [Guide 01](guides/01-why-chatgpt-isnt-an-ai-employee.md) → [Runtime Lifecycle](foundations/runtime-lifecycle.md) |

## Enterprise perspective

{% hint style="warning" %}
Do not evaluate agent platforms before you can name the four terms above. Most failed pilots
start by choosing a framework, then discover they never defined what "the employee" is
responsible for, how it is governed, or how failure is detected. Concepts first, tools
second.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Treating a bigger model as the answer | Models are the visible part; the runtime is invisible | Invest in the runtime — memory, tools, control, governance |
| Reading pages out of order | The site is long; skimming feels efficient | Follow the reading path for your role |
| Conflating "agent" with "chatbot" | Both use an LLM behind a text box | Ask: does it hold a goal across steps and take actions? |

## Key takeaways

* The site assumes four terms: **model, runtime, agent, AI employee.** Learn them now.
* The **plan → execute → observe → reflect** loop is the backbone of everything that follows.
* Choose your reading path by role; the site is designed to be read in order within a path.

## What's next

Begin the foundations: [What Is Enterprise AI?](foundations/what-is-enterprise-ai.md)

**Further reading:** [Glossary](resources/glossary.md) for every term used across the site.
