---
description: >-
  A curated reading list of books that ground the design of enterprise AI systems in distributed systems, reliability, architecture, and security.
---

# Books

{% hint style="info" %}
This page lists books that shape how you build the runtime around a model: distributed systems, reliability engineering, software architecture, security, and ML/LLM practice. Each entry names the author and states, in one line, why it matters to enterprise AI work. Titles are included only where they exist and are widely used in production engineering practice.
{% endhint %}

## Why this matters

The model is the easy part to reason about. It is a stateless function: text in, tokens out. Everything that makes an AI employee dependable lives in the runtime around it — how you store state, call tools, retry failures, enforce access, and observe behavior in production. Those are not new problems. They are the same problems distributed systems, SRE, and security engineers have solved for decades.

If you treat an AI employee as a novel discipline with no prior art, you rebuild known solutions badly. If you treat it as a distributed system that happens to call an LLM, you inherit forty years of hard-won engineering judgment. This reading list points you at that judgment. Read these before you invent your own answers to consistency, retries, blast radius, and least privilege.

## Core concepts

You are not reading these books to memorize patterns. You are reading them to build the mental models you apply when the runtime misbehaves at 2 a.m. The table below groups the essential titles by the concern they inform.

| Concern | What it teaches you about AI systems |
| --- | --- |
| Distributed systems | Why memory, retries, and consistency are hard once state is shared |
| Reliability | How to define, measure, and defend service objectives in production |
| Architecture | How to draw boundaries so components stay testable and replaceable |
| Security | How to scope access and reason about trust and threats |
| ML / LLM practice | How to design, evaluate, and operate learning systems responsibly |

## Architecture diagram

```mermaid
flowchart TD
  A[Reading list] --> B[Distributed systems]
  A --> C[Reliability]
  A --> D[Software architecture]
  A --> E[Security]
  A --> F[ML and LLM practice]
  B --> G[Runtime memory and state]
  C --> H[SLOs and incident response]
  D --> I[Component boundaries]
  E --> J[Least privilege and threat models]
  F --> K[Evaluation and operation]
  G --> L[Dependable AI employee]
  H --> L
  I --> L
  J --> L
  K --> L
```

## Deep explanation

### Distributed systems

| Title | Author | Why it matters |
| --- | --- | --- |
| Designing Data-Intensive Applications | Martin Kleppmann | The single best grounding in storage, replication, consistency, and stream processing; every stateful runtime decision traces back to it. |
| Database Internals | Alex Petrov | Explains how storage engines and distributed databases actually work, which sharpens choices about vector stores and memory backends. |
| Understanding Distributed Systems | Roberto Vitillo | A practical, current tour of the failure modes you meet once an agent spans multiple services. |

An AI employee holds state: conversation history, task memory, tool results. The moment that state is shared or persisted, you face replication, ordering, and consistency questions. Kleppmann gives you the vocabulary and the trade-offs so you choose deliberately instead of by accident.

### Reliability

| Title | Author | Why it matters |
| --- | --- | --- |
| Site Reliability Engineering | Betcy Beyer, Chris Jones, Jennifer Petoff, Niall Richard Murphy (eds.) | The foundational text on SLOs, error budgets, and running services at scale; the model for how you operate an AI employee. |
| The Site Reliability Workbook | Betsy Beyer, Niall Richard Murphy, David K. Rensin, Kent Kawahara, Stephen Thorne (eds.) | The hands-on companion, with worked examples of applying SLOs and monitoring to real systems. |

An AI employee under real business responsibility needs objectives you can measure and defend. These books teach you to define what "working" means, budget for failure, and structure on-call and incident response — the operational spine of any production agent.

### Software architecture

| Title | Author | Why it matters |
| --- | --- | --- |
| Fundamentals of Software Architecture | Mark Richards, Neal Ford | A clear framework for architectural decisions and trade-off analysis, useful when you decide where the control loop and tools live. |
| Building Microservices | Sam Newman | Explains service boundaries, decomposition, and integration; directly relevant to how you split a runtime into deployable parts. |
| Release It! | Michael T. Nygard | Catalogs stability patterns — circuit breakers, bulkheads, timeouts — that keep a tool-calling agent from cascading into failure. |

### Security

| Title | Author | Why it matters |
| --- | --- | --- |
| Threat Modeling | Adam Shostack | A structured method for finding what can go wrong before it does, essential when an agent can act on real systems. |
| Security Engineering | Ross Anderson | A broad, rigorous reference on building systems that stay dependable under attack, including access control and trust. |

An AI employee that calls tools is an actor with permissions. You scope those permissions, model the threats, and reason about trust boundaries. These books give you the discipline to do that instead of granting broad access and hoping.

### ML and LLM practice

| Title | Author | Why it matters |
| --- | --- | --- |
| Designing Machine Learning Systems | Chip Huyen | A practical, end-to-end view of building and operating ML systems, including data, evaluation, and deployment. |
| AI Engineering | Chip Huyen | Focused on building applications on top of foundation models: evaluation, prompting, retrieval, and operations. |
| Machine Learning Design Patterns | Valliappa Lakshmanan, Sara Robinson, Michael Munn | Names recurring patterns for building and serving ML, useful when you standardize your own runtime components. |

## Enterprise perspective

Reading lists rot. A book that was current when you bought it can lag the tooling by the time you apply it. Treat these titles as sources of durable principles — consistency, error budgets, least privilege — not as step-by-step instructions for this quarter's stack. The principles outlast any framework.

Circulate a short shared list inside your team and keep it in version control next to your architecture docs, so new engineers inherit the same mental models rather than reinventing them.

{% hint style="success" %}
The highest-return move for a growing AI platform team is a shared vocabulary. When everyone has read Kleppmann and the SRE book, design reviews get shorter because you argue about trade-offs, not definitions.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Treating AI systems as having no prior art | The field feels new, so teams assume the engineering is new too | Read the distributed systems and SRE canon first; most runtime problems are already solved |
| Reading only LLM-specific books | Recency bias makes the newest titles feel most relevant | Balance model-focused reading with reliability, architecture, and security fundamentals |
| Buying books nobody reads | A purchased list feels like progress without the work | Run a small internal book club or reading rotation with shared notes |
| Chasing every new title | Fear of missing out drives constant acquisition | Prefer a few deep, durable texts over many shallow, dated ones |

## Key takeaways

- The runtime, not the model, is where dependability is engineered — so read the distributed systems and reliability canon.
- Kleppmann's Designing Data-Intensive Applications and the Google SRE book are the two highest-return starting points.
- Security and architecture books give you the discipline to scope access and draw clean component boundaries.
- ML and LLM titles are valuable, but they complement fundamentals rather than replace them.
- Treat any list as a source of durable principles; keep it in version control and share it across the team.

## What's next

Continue to [Research Papers](../resources/research-papers.md) for the primary-source literature behind these systems, including the model and agent architectures the books summarize.

**Further reading:** your team's internal engineering handbook and onboarding reading list — _add link_.
