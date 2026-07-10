---
description: >-
  How an AI employee remembers - the four memory types, retrieval, compaction,
  forgetting, and why memory is your primary privacy and governance surface.
---

# Guide 04 — Memory

{% hint style="info" %}
The model is stateless. It forgets everything between calls. Memory is the runtime subsystem that gives an AI employee continuity - the ability to know who a customer is, what happened last week, and how your refund policy works. This guide covers the four memory types (short-term, episodic, semantic, procedural), how retrieval and compaction feed the context window, and why every write to memory is also a write to a governance and privacy ledger. Treat memory as durable state you own, not as a side effect of a conversation.
{% endhint %}

## Why this matters

A model does not remember. Each call is text in, text out, with no recollection of the call before it. If you send the same prompt twice, you get two independent answers with no awareness that a first exchange happened. That is the correct mental model, and it is easy to forget once a chat interface fakes continuity for you.

Continuity is an illusion the runtime constructs. When a customer says "cancel it like we discussed yesterday," the model has no idea what "it" or "yesterday" refers to. The runtime has to find yesterday's conversation, pull the relevant facts, and place them in front of the model as text before the model runs. Memory is the machinery that does this: it decides what to store, what to retrieve, what to compress, and what to forget.

This is where AI employees succeed or fail in production. An agent with no memory repeats questions, loses context mid-task, and contradicts itself across sessions. An agent that remembers too much leaks one customer's data into another's session, retains personal data past its legal window, and blows its context budget on irrelevant history. Memory is both the feature that makes an employee feel competent and the surface where your worst compliance incidents will originate.

## Core concepts

Memory in a runtime is not one thing. It is a set of stores with different lifetimes, access patterns, and governance rules. Short-term memory is the raw conversation held in the context window. Episodic memory records what happened. Semantic memory holds facts and knowledge. Procedural memory encodes how to do things. Retrieval is the read path; writes and compaction are the maintenance path; forgetting is the delete path.

| Term | Definition |
| --- | --- |
| Short-term memory | The working set inside the current context window - recent turns, tool outputs, and scratch state. Volatile; lost when the session ends unless persisted. |
| Episodic memory | A durable record of events: past conversations, actions taken, outcomes observed. Answers "what happened." |
| Semantic memory | Stored facts and knowledge: policies, product data, customer attributes. Answers "what is true." |
| Procedural memory | Reusable how-to knowledge: playbooks, learned workflows, tool-use patterns. Answers "how to do it." |
| Retrieval | The read path that selects relevant memory and injects it into the context window as text. Often vector search over embeddings (RAG). |
| Vector store | A database indexing text by embedding so you can query by semantic similarity rather than exact keywords. |
| Compaction | Summarizing older content into shorter form to reclaim context budget without dropping meaning. |
| Forgetting | Deliberate deletion or expiry of memory, driven by retention policy, correction, or a data subject request. |
| Per-user vs shared memory | Whether a memory record is scoped to one identity or readable across the tenant. Determines the blast radius of a leak. |

## Architecture diagram

```mermaid
flowchart TD
    User[User turn] --> Assembler[Context assembler]
    Assembler --> Window[Context window]
    Window --> Model[Stateless model]
    Model --> Writer[Memory writer]

    Writer --> Episodic[Episodic store]
    Writer --> Semantic[Semantic store]
    Writer --> Procedural[Procedural store]

    Retriever[Retriever] --> Assembler
    Episodic --> Retriever
    Semantic --> Retriever
    Procedural --> Retriever

    Compactor[Compactor] --> Episodic
    Governance[Retention and privacy policy] --> Writer
    Governance --> Retriever
    Governance --> Compactor
```

## Deep explanation

### Short-term memory and the context window

Short-term memory is whatever currently sits in the context window: the system prompt, the recent turns, tool results, and any scratch reasoning. It is fast because it needs no lookup - it is already in front of the model. It is also finite and expensive. Every token in the window costs money and latency on every single call, and the window has a hard ceiling.

This forces a budget. You do not get to keep the whole conversation forever. As a session grows, you decide what stays verbatim, what gets summarized, and what gets evicted to durable stores and retrieved on demand. Treat the context window as a cache, not as storage. If a fact must survive the session, it belongs in a durable store, not in the transcript you hope stays in scope.

### Episodic, semantic, and procedural memory

The three durable stores answer different questions. Episodic memory is the timeline: on July 3 the customer asked to change their plan, the agent applied the change, the change succeeded. You write episodic records as events happen, and you read them when the agent needs history - "have we talked before," "what did I promise last time."

Semantic memory is the fact base. It holds knowledge that is true independent of any single event: the refund window is 30 days, this customer is on the enterprise tier, this SKU ships from the Ohio warehouse. Some semantic memory is authored (your policy documents); some is distilled from episodes (this customer prefers email over phone). Semantic memory is what retrieval-augmented generation usually feeds on.

Procedural memory is how-to knowledge: the ordered steps to process a chargeback, the playbook for escalating a security incident, a workflow the agent learned works. It is closer to skills than to facts. Keeping procedures in a store rather than hard-coding them in the prompt lets you version and audit them, and lets an agent select the right procedure for the situation.

### Retrieval: getting the right memory into the window

Retrieval is the read path, and it is where most quality problems live. The dominant pattern is vector search: you embed stored text into vectors, embed the incoming query the same way, and return the nearest matches by similarity. This is what people mean by RAG. It lets an agent find relevant policy or history without you predicting the exact wording.

Retrieval quality is a ranking problem, not a storage problem. If the retriever returns the wrong five documents, the model answers confidently from wrong context, and you get a fluent, plausible, incorrect answer. Good retrieval combines semantic similarity with hard filters - tenant ID, user ID, recency, document type - so you never retrieve across a customer boundary and never surface a superseded policy. Retrieval is also a governance chokepoint: filter here and a whole class of leaks becomes impossible by construction.

### Writes, compaction, and forgetting

Writing memory is a decision, not a reflex. If you persist every token, your stores fill with noise, retrieval degrades, and cost climbs. Decide what is worth remembering: durable outcomes, stated preferences, commitments made, corrections. A write should capture the fact, the source, and a timestamp so you can later audit and expire it.

Compaction keeps the working set affordable. When a session or an episodic thread grows long, you summarize older material into a shorter representation - "resolved a billing dispute, credited 40 dollars, customer satisfied" - and drop the raw turns. Compaction trades fidelity for budget. Summarize too aggressively and you lose the detail an auditor needs; keep everything and you pay for tokens no one reads. Version your summaries and keep a pointer to the raw source where retention allows.

Forgetting is a first-class operation, not neglect. Retention policy expires records on a schedule. A correction overwrites a wrong fact. A data subject request under GDPR or CCPA demands deletion across every store the record touched. If you cannot delete a person from episodic, semantic, and procedural memory on request, you have a compliance defect, not a feature gap. Design deletion paths before you design writes.

### Per-user versus shared memory

Scope is a security boundary. Per-user memory is readable only within one identity's context; shared memory is readable across the tenant or the whole deployment. A product catalog is safely shared. A customer's address is not. The failure mode is cross-contamination: user A's data retrieved into user B's session because a record was written to a shared scope or a retrieval filter was missing. Every memory record needs an explicit scope at write time, and every retrieval needs the matching filter. Never rely on the model to keep identities apart - enforce it in the store.

## Enterprise perspective

Memory is where personal data accumulates, and accumulation is a liability. Every episodic record and every distilled semantic fact may contain names, emails, payment details, or health information. Once it is in a vector store, it is searchable, copyable, and easy to forget about. Your memory subsystem is in scope for GDPR, CCPA, HIPAA, and your own retention commitments whether or not your team modeled it that way.

Build the controls in at the schema level. Tag every record with tenant, user, data classification, source, and a retention clock. Minimize what you write - store the outcome, not the raw card number. Run deletion as a job that fans out across all stores, and test it. Keep an audit trail of what was retrieved into which decision, because "why did the agent know that" is a question a regulator will ask.

{% hint style="warning" %}
Treat every write to memory as a write to a system of record for personal data. If a field would trigger a breach notification when leaked, it needs classification, scoping, and a retention clock before it lands in any store. Retrofitting privacy onto a memory layer already full of unclassified PII is expensive and, in practice, rarely finished.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Stuffing the whole history into the context window | It is the easy default and feels safe | Cache recent turns; evict to durable stores; retrieve on demand |
| Trusting retrieval without filters | Vector similarity looks like it just works | Combine similarity with hard tenant, user, and recency filters |
| Writing everything to memory | No explicit write policy exists | Persist outcomes, preferences, and commitments; drop transient chatter |
| Over-summarizing during compaction | Token cost pressure pushes aggressive squashing | Keep pointers to raw source; retain detail audits require |
| Storing PII with no retention clock | Memory is treated as a feature, not a data store | Classify, scope, and expire every record at write time |
| No cross-store deletion path | Deletion is designed after writes, if at all | Build fan-out deletion first; test data subject requests |
| Shared scope by default | Scoping is left implicit | Require an explicit scope on every write; default to per-user |

## Key takeaways

- The model is stateless; memory is the runtime subsystem that manufactures continuity from durable state you own.
- There are four kinds of memory: short-term (the context window), episodic (what happened), semantic (what is true), and procedural (how to do it).
- The context window is a cache, not storage. Budget it, compact it, and evict to durable stores.
- Retrieval is a ranking problem and a governance chokepoint - filter by tenant, user, and recency, not similarity alone.
- Writing, compaction, and forgetting are deliberate operations; deletion across every store must work on request.
- Memory is your primary privacy surface. Classify, scope, and expire every record before you write it.

## What's next

With memory in place, the agent can carry state across steps - but state is only useful if the agent can act on it. Continue to [Guide 05 — Execution](../guides/05-execution.md) to see how the runtime turns a plan and its remembered context into tool calls and real-world effects.

**Further reading:** [Glossary](../resources/glossary.md) and [Research papers](../resources/research-papers.md).
