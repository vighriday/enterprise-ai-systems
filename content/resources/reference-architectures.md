---
description: >-
  Four production-tested reference architectures for enterprise agents, each with goal, components, governance notes, and a diagram.
---

# Reference Architectures

{% hint style="info" %}
This page gives you four concrete blueprints for common enterprise agent use cases: a customer-support agent, an internal operations agent, a coding agent, and a research and analyst agent. Each blueprint names the goal, the runtime components, the governance controls, and a small diagram. Use them as starting points, not fixed prescriptions. Every architecture assumes the same mental model: the model is a stateless LLM, and the runtime around it — memory, tools, control loop, governance, observability — is what turns it into an AI employee.
{% endhint %}

## Why this matters

Most agent projects fail not because the model is weak but because the runtime is improvised. Teams wire a model to a few tools, ship it, and discover in production that they have no audit trail, no human checkpoint, and no way to roll back a bad action. A reference architecture front-loads those decisions. It tells you which components you need, where the human sits, and what you log — before you write code.

These four blueprints cover the majority of enterprise agent work you will encounter. They share a spine: an ingress that authenticates the request, a control loop that plans and acts, a tool layer with scoped credentials, a memory layer, and an observability plane that records every step. What changes between them is the tool surface, the risk profile, and where governance intervenes.

## Core concepts

You will see the same building blocks in each architecture. Learn them once and the diagrams read quickly.

| Term | Definition |
| --- | --- |
| Control loop | The plan, execute, observe, reflect cycle that drives the agent toward its goal. |
| Tool layer | The set of functions the agent can call, each behind a scoped credential and an allow list. |
| HITL checkpoint | A human-in-the-loop gate where a person approves, edits, or rejects an action before it commits. |
| Retrieval / RAG | Fetching relevant documents at query time and passing them to the model as context. |
| Sandbox | An isolated, disposable environment where code or shell commands run without touching production. |
| Policy engine | The component that decides whether a proposed action is allowed, given role, scope, and context. |
| Observability plane | Traces, metrics, and logs that record every model call, tool call, and decision. |

## Architecture diagram

The shared spine, before you specialize it per use case:

```mermaid
flowchart LR
  U[User or Trigger] --> IN[Ingress and Auth]
  IN --> CL[Control Loop]
  CL --> POL[Policy Engine]
  POL --> TL[Tool Layer]
  TL --> EXT[External Systems]
  CL --> MEM[Memory and Retrieval]
  CL --> OBS[Observability Plane]
  POL --> HITL[Human Checkpoint]
```

## Deep explanation

Each architecture below fixes the spine and fills in the specifics. Treat the diagrams as the contract and the prose as the rationale.

### 1. Customer-support agent

**Goal.** Resolve inbound customer tickets end to end where possible, and hand off cleanly to a human when not. Reduce time to first response and deflect repetitive questions without inventing answers.

**Components.** A ticketing connector reads and writes the case system. A retrieval layer indexes the knowledge base and past resolved tickets. The control loop drafts a reply grounded in retrieved articles. A HITL checkpoint routes low-confidence or high-value cases to an agent for review before send. An escalation tool creates a handoff with full context.

**Governance notes.** Ground every answer in retrieved sources and log the citations. Gate refunds, account changes, and anything touching money behind human approval. Record a confidence signal per reply and set the auto-send threshold conservatively at launch, then relax it as accuracy data accumulates.

```mermaid
flowchart LR
  T[Ticket In] --> A[Support Agent Loop]
  A --> KB[Knowledge Base RAG]
  A --> D[Draft Reply]
  D --> G[Confidence Gate]
  G -->|high| S[Send Reply]
  G -->|low| H[Human Review]
  H --> S
  A --> E[Escalation Handoff]
```

### 2. Internal operations agent

**Goal.** Automate repetitive back-office workflows that span several systems — onboarding a new hire, provisioning access, reconciling records — the kind of work an RPA script does today but with judgment about edge cases.

**Components.** A set of integration tools, each a thin adapter over an internal API with its own scoped service credential. An approvals service that pauses the run for a named approver on any state-changing step. A durable workflow store so a multi-step job survives a restart and resumes where it stopped. An audit log keyed to the run.

**Governance notes.** Scope every credential to the minimum action set and rotate through a secrets manager. Make approvals non-optional for writes to systems of record. Because these agents act on internal infrastructure, treat idempotency as a requirement: every write tool must be safe to retry so a resumed run does not double-provision.

```mermaid
flowchart LR
  R[Request] --> O[Ops Agent Loop]
  O --> P[Plan Steps]
  P --> AP[Approval Gate]
  AP -->|approved| I[Integration Tools]
  I --> SYS[Internal Systems]
  O --> W[Durable Workflow Store]
  I --> AU[Audit Log]
```

### 3. Coding and SWE agent

**Goal.** Take a well-specified engineering task — a bug fix, a small feature, a dependency bump — and produce a reviewed pull request with passing tests, without direct write access to production.

**Components.** A repository tool layer for read, branch, commit, and pull-request operations. A disposable sandbox where the agent runs builds, tests, and linters. The control loop edits, runs the test suite, reads failures, and iterates. Output is always a pull request, never a direct push to a protected branch.

**Governance notes.** The sandbox has no production credentials and no outbound network beyond an allow list. Branch protection and required human review stay in force; the agent is a contributor, not an approver. Cap iterations and wall-clock time so a stuck run stops instead of burning tokens. Every command the agent runs in the sandbox is logged.

```mermaid
flowchart LR
  TASK[Task] --> C[Coding Agent Loop]
  C --> REPO[Repo Tools]
  C --> SB[Sandbox Build and Test]
  SB -->|fail| C
  SB -->|pass| PR[Open Pull Request]
  PR --> REV[Human Review]
  REV --> MERGE[Merge]
```

### 4. Research and analyst agent

**Goal.** Answer a research question or produce a recurring analytical report by gathering evidence across many sources, synthesizing it, and citing where each claim came from.

**Components.** A retrieval layer over internal document stores and, where permitted, approved external sources. The control loop decomposes the question, fetches evidence in rounds, and drafts a structured report. A citation tracker binds every claim to its source. An export step renders the report to the destination format.

**Governance notes.** Require citations; an uncited claim is a defect, not a stylistic choice. Respect source access controls at retrieval time so the report never surfaces documents the requester cannot see. Keep the raw evidence set alongside the report so a reviewer can check the synthesis against what the agent actually read.

```mermaid
flowchart LR
  Q[Question] --> RA[Analyst Agent Loop]
  RA --> DEC[Decompose]
  DEC --> RET[Retrieval RAG]
  RET --> SYN[Synthesize]
  SYN --> CIT[Citation Tracker]
  CIT --> REP[Report]
  REP --> EX[Export]
```

## Enterprise perspective

Pick one architecture and ship it narrowly before you generalize. A support agent scoped to a single ticket queue teaches you more about your governance gaps than a platform ambition ever will. The shared spine means the second architecture reuses most of the first: the same ingress, policy engine, and observability plane serve every use case, and only the tool layer and risk profile change.

Match the checkpoint to the blast radius. Read-only research can run unattended; a coding agent stops at pull-request review; an operations agent that provisions access pauses for a named approver. The question is never whether to add a human, but where the human adds the most safety for the least friction.

{% hint style="warning" %}
Do not let a coding or operations agent hold production write credentials directly. Route every state-changing action through a pull request, an approval gate, or a scoped service account. An agent with standing production access is an incident waiting for a trigger.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Copying a diagram without the governance layer | The boxes look complete without policy or audit | Treat the policy engine and observability plane as required, not optional |
| One giant agent for every use case | Feels efficient to build once | Scope agents per use case with tool layers matched to risk |
| Auto-sending or auto-committing from day one | Confidence in the demo | Start behind a human checkpoint, relax thresholds using real accuracy data |
| Broad credentials shared across tools | Faster to wire up | Scope one credential per tool to the minimum action set |
| No durable state in multi-step runs | Happy path works in testing | Add a workflow store and make every write idempotent |

## Key takeaways

- Every enterprise agent shares one spine: ingress, control loop, policy engine, tool layer, memory, and observability.
- The four common shapes are support, internal operations, coding, and research — differing mainly in tool surface and risk.
- Place the human checkpoint where the blast radius is largest, not everywhere.
- Never give an agent standing production write access; route changes through PRs, approvals, or scoped service accounts.
- Ground outputs in retrieval and require citations wherever a wrong claim causes harm.

## What's next

Continue to the [FAQ](../resources/faq.md) for answers to the questions teams ask most often when they take one of these architectures into production.

**Further reading:** your internal platform runbook and threat model for agent deployments — _add link_.
