---
description: >-
  Direct answers to the questions engineering leaders ask most when they move an agent from prototype to a governed AI employee in production.
---

# FAQ

{% hint style="info" %}
This page answers the recurring questions from CTOs, founders, and staff engineers evaluating enterprise AI employees. Each answer is short and concrete, then points to the guide that covers the topic in depth. The recurring theme: the model rarely decides success or failure. The runtime around it does.
{% endhint %}

## Why this matters

You are making decisions under budget pressure and vendor noise. Most of those decisions are not really about which model you pick. They are about the runtime: how the agent holds state, calls tools, stays inside a cost ceiling, gets permissions, and produces evidence you can audit. The questions below are the ones that reliably surface in architecture review. Getting them right early saves you from rebuilds later.

## Core concepts

Use this table to map a question theme to the guide that treats it fully.

| Question theme | What it decides | Where it is covered |
| --- | --- | --- |
| Model choice vs runtime | Where you spend engineering effort | ../concepts/model-vs-runtime.md |
| Multi-agent design | Whether you split work across agents | ../architecture/multi-agent.md |
| Build vs buy | What you own vs what you rent | ../guides/09-deployment.md |
| Loop and cost control | How you cap spend and stop runaways | ../runtime/control-loop.md |
| Permissions and identity | How the agent acts as itself, safely | ../governance/permissions.md |
| Evaluation | How you know it works | ../guides/10-evaluation.md |
| Memory and data safety | Where state lives and who sees it | ../runtime/memory.md |
| Tooling and MCP | How the agent reaches systems | ../runtime/tools.md |

## Architecture diagram

```mermaid
flowchart TD
  Q[Your question] --> A{Is it about the model or the runtime}
  A -->|Model| M[Capability accuracy latency cost per token]
  A -->|Runtime| R[Memory tools control loop governance]
  R --> P[Permissions and identity]
  R --> C[Cost and loop limits]
  R --> E[Evaluation and observability]
  M --> D[Decision]
  P --> D
  C --> D
  E --> D
```

## Deep explanation

### Is a bigger model the answer?

Usually not. A larger model raises the ceiling on reasoning, but most production failures come from missing context, weak tool definitions, or an unbounded control loop, and a bigger model fixes none of those. Try a smaller model with better retrieval, clearer tool schemas, and tighter loop limits first. Reach for more capability only after you have measured that reasoning is the actual bottleneck.

### Do I need multi-agent?

Start with one agent. Multiple agents add coordination overhead, more failure modes, and harder debugging, so you want a specific reason before you split. Good reasons include genuinely parallel subtasks, isolation between untrusted steps, or distinct permission boundaries. If a single agent with good tools does the job, keep it single.

### Build vs buy a runtime?

Buy the parts that are commodity and build the parts that are your differentiator. Memory stores, observability, and secrets management are well served by existing platforms, so renting them is sensible. Your domain logic, tool contracts, and governance policy encode how your business works, so own those. A common shape is a bought platform for the control plane and custom tools and policy on top.

### How do I stop runaway loops and cost?

Put hard limits in the control loop, not in a prompt. Cap iterations per task, set a token and dollar budget per run, add per-tool timeouts, and stop when the agent repeats an action without progress. Emit cost as a metric to Prometheus or an OpenTelemetry pipeline so you can alert before a bill surprises you. Treat any run that hits a ceiling as an incident to review, not a silent retry.

### How do agents get permissions safely?

Give the agent its own identity, not a shared human account or a static key. Use OAuth or OIDC to obtain short-lived, scoped tokens, and apply RBAC so the agent can only touch what its role allows. Store credentials in a secrets manager, and put high-impact actions behind an approval step. The goal is least privilege that you can audit per action.

### How do I evaluate an agent?

Evaluate outcomes, not vibes. Build a dataset of representative tasks with known good results, then score correctness, tool-use accuracy, cost, and latency on every change. Combine offline evaluation before release with online monitoring in production, and gate deploys on the metrics that matter to your business. Re-run the suite whenever you change the model, prompt, or tools.

### Is my data safe in memory?

It is as safe as you make the memory layer. Encrypt data at rest and in transit, scope memory per tenant so one customer cannot read another, and apply retention limits so nothing lingers past its purpose. Redact secrets and personal data before they enter long-term memory, and log access so you can answer who read what. Memory is a data store and deserves the same controls as any production database.

### Can agents replace employees?

Today an agent takes over scoped, repetitive responsibilities and escalates the rest to a person. It works best as a teammate that handles the routine load under human oversight, not as a full replacement for judgment, accountability, or relationships. Expect the job to reshape rather than vanish. Design for handoff between agent and human, because you will need it.

### What is MCP?

The Model Context Protocol is an open standard for connecting agents to tools and data sources through a consistent interface. Instead of writing a bespoke integration for every system, you expose capabilities through an MCP server and any compatible runtime can call them. It reduces integration sprawl and makes tools portable across agents. Treat MCP servers as production services with their own auth, limits, and monitoring.

### How is this different from RPA?

RPA follows fixed scripts that break when a screen or field changes. An agent reasons about a goal, chooses tools at runtime, and adapts when conditions differ, which lets it handle variation that scripts cannot. The trade is determinism: RPA does the same thing every time, while an agent needs evaluation and guardrails to stay reliable. Many teams use both, with agents handling the ambiguous work and RPA handling the rigid steps.

## Enterprise perspective

The questions that stall a rollout in review are almost never about model quality. They are about identity, cost control, data handling, and evidence. If you can show a scoped identity per agent, a hard budget per run, tenant-isolated memory, and an evaluation suite that gates deploys, most governance concerns resolve quickly. If you cannot, no model choice will save the project.

{% hint style="warning" %}
Do not answer "is my data safe" with the model vendor's policy alone. Your memory layer, your tool integrations, and your logs are yours to secure. The vendor covers the model endpoint, not the runtime you built around it.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Upgrading the model to fix reliability | Capability feels like the obvious lever | Measure the real bottleneck; fix context, tools, and loop limits first |
| Splitting into many agents too early | Multi-agent looks more capable | Start single; split only for parallelism, isolation, or permission boundaries |
| Enforcing cost limits in the prompt | Prompts are easy to edit | Enforce iteration, token, and dollar caps in the control loop |
| Reusing a human account for the agent | It is the fastest path to access | Give the agent its own scoped identity with short-lived tokens |
| Shipping without an eval suite | Manual testing feels sufficient | Build a task dataset and gate deploys on scored metrics |

## Key takeaways

- Most production problems live in the runtime, not the model, so look there first.
- Prefer a single agent and a smaller model until measurement tells you otherwise.
- Enforce cost and loop limits in code, and emit them as metrics you can alert on.
- Give each agent its own scoped identity with short-lived, auditable credentials.
- Treat memory as a governed data store, and gate every deploy on outcome-based evaluation.

## What's next

Return to the [Introduction](../../README.md) to see how these answers fit the full picture of designing, deploying, and operating an AI employee.

**Further reading:** your internal architecture decision records and runbook — _add link_.
