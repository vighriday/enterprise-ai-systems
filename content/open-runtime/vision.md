---
description: >-
  Why enterprises want to own the agent runtime layer, and what an open, self-hostable runtime means in practice.
---

# Vision

{% hint style="info" %}
An open runtime is a self-hostable system that turns a stateless model into an AI employee: memory, tools, a control loop, governance, and observability that you run inside your own boundary. This page makes the case for owning that layer instead of renting it as a SaaS agent product, and states the design principles, goals, and non-goals that shape the rest of this section.
{% endhint %}

## Why this matters

The intelligence is in the model, but the employee is in the runtime. A model answers a prompt. A runtime remembers prior work, calls your systems, follows a plan, enforces policy, and leaves an audit trail. That runtime is where your business responsibility lives, so it is the layer you most need to control.

Most vendors sell you the runtime as a closed SaaS product. You send data to their cloud, use their tools, and trust their governance. For a demo this is fine. For an AI employee that touches customer records, moves money, or files tickets in your name, it is a problem. You inherit their data residency, their retention, their access model, and their outage window — and you cannot inspect or change any of it.

Four pressures push enterprises toward owning the runtime:

- **Data residency.** Regulated data (health, financial, EU personal data) often cannot leave a jurisdiction or a private network. A SaaS runtime that processes prompts in another region breaks that constraint by default.
- **No vendor lock-in.** If your agent's memory, tool wiring, and policies live in a vendor's proprietary format, you cannot move. Switching models or providers becomes a rewrite.
- **Auditability.** Compliance teams need to answer "what did the agent do, why, and on whose authority" for any action. That requires access to logs, traces, and decisions you can retain on your terms.
- **Custom governance.** Your approval rules, spending limits, and escalation paths are specific to your business. A generic policy engine rarely fits.

## Core concepts

An open runtime separates the parts that a SaaS product bundles together, so each part is inspectable and replaceable.

| Term | Definition |
| --- | --- |
| Model | The stateless LLM. It maps input tokens to output tokens and holds no memory between calls. |
| Runtime | The system around the model: memory, tools, control loop, governance, observability. |
| Open runtime | A runtime whose components are documented, swappable, and self-hostable inside your boundary. |
| SaaS agent product | A hosted runtime you configure but do not run or inspect. Data and control sit with the vendor. |
| Self-hostable | Deployable on your infrastructure — your VPC, your Kubernetes cluster, your secrets manager. |
| Model-agnostic | Able to run against any provider or model behind one interface, with no rewrite to switch. |
| Governance | The rules that constrain what an agent may do, and the enforcement that applies them. |

## Architecture diagram

```mermaid
flowchart LR
  subgraph Boundary [Your trust boundary]
    CL[Control loop]
    MEM[Pluggable memory]
    TOOLS[Tools as plugins]
    GOV[Governance layer]
    OBS[Observability]
  end
  USER[Business goal] --> CL
  CL --> MODEL[Model provider]
  MODEL --> CL
  CL --> MEM
  CL --> TOOLS
  CL --> GOV
  CL --> OBS
  TOOLS --> SYS[Your internal systems]
  GOV --> AUDIT[Audit store]
```

## Deep explanation

### What open runtime means versus SaaS

A SaaS agent product gives you a console and an API. You define an agent, pick tools from a catalog, and the vendor runs everything. You cannot see the control loop, cannot host the memory store, and cannot retain traces where your compliance team requires them.

An open runtime inverts this. The control loop, memory, tools, and policy engine are components you deploy and operate. The model provider is one dependency among several, reached over a documented interface. Open here means two things: the design is documented enough to reason about, and the components are swappable enough to replace. It does not require a particular license — it requires that no single piece traps your data or your workflow.

### The design principles

Six principles shape every later page in this section.

- **Model-agnostic.** The runtime talks to models through one interface. Switching from one provider to another, or routing different tasks to different models, is a config change, not a rewrite.
- **Tools-as-plugins.** Each capability the agent can invoke — a database query, an internal API, a payment call — is a plugin with a declared schema, its own permissions, and its own audit hook. You add tools without forking the core.
- **Memory pluggable.** Short-term context and long-term memory sit behind an interface. You choose the backing store — Postgres, a vector database, an object store — to match your residency and retention rules.
- **Governance first-class.** Policy is not an afterthought bolted on at the edge. Approval rules, rate limits, and allow/deny decisions are evaluated inside the control loop, before a tool runs.
- **Observable by default.** Every step emits structured traces and metrics using standard formats such as OpenTelemetry, so existing tooling (Prometheus, your tracing backend) sees agent behavior without custom glue.
- **Self-hostable.** The whole runtime runs on infrastructure you already operate — containers on Kubernetes, secrets in your secrets manager, identity through your OIDC provider.

### Why separation pays off

Bundling model, memory, tools, and policy into one closed product optimizes for a fast start and a slow exit. Separating them costs more up front and less over time. When a better model ships, you route to it. When a regulator changes retention rules, you reconfigure the memory store. When an auditor asks a question, you query traces you already own. Each concern changes independently, which is the property that keeps the system maintainable as it grows into real production use.

## Enterprise perspective

Owning the runtime is a build-and-operate commitment, not a purchase. You take on patching, scaling, and on-call for a system that now holds business responsibility. The trade is deliberate: in exchange you get residency you can prove, governance that matches your policies, and an audit trail your compliance team controls.

Scope the first deployment narrowly. One agent, a small set of tools, one memory backend, and one model provider is enough to validate the design before you widen it.

{% hint style="warning" %}
Self-hosting the runtime does not, by itself, keep data on your infrastructure. If the runtime still calls a hosted model API, prompts leave your boundary on every request. Decide model hosting (hosted API, private endpoint, or self-hosted weights) as a separate, explicit choice — do not assume a self-hosted runtime means a self-contained system.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Treating the model as the whole system | The model demos well, so it gets all the attention | Invest in the runtime; that is where the employee lives |
| Assuming self-hosting means no external calls | Runtime and model hosting are conflated | Decide model hosting separately from runtime hosting |
| Hard-coding one model provider | It is faster to skip the abstraction early | Put every model behind one interface from day one |
| Adding governance at the edge only | Perimeter checks feel sufficient | Enforce policy inside the control loop, before tools run |
| Logging plain text instead of structured traces | Print statements are easy | Emit OpenTelemetry spans so standard tooling can consume them |

## Key takeaways

- The runtime, not the model, is where business responsibility and control live.
- Enterprises want the runtime layer for data residency, no lock-in, auditability, and custom governance.
- Open runtime means components that are documented, swappable, and self-hostable — the opposite of a closed SaaS agent product.
- The six principles are: model-agnostic, tools-as-plugins, memory pluggable, governance first-class, observable by default, self-hostable.
- Self-hosting the runtime and self-hosting the model are separate decisions.

## What's next

Continue to [Architecture](../open-runtime/architecture.md) to see how these principles become concrete components — the control loop, memory interface, tool plugin system, governance layer, and observability pipeline.

**Further reading:** OpenTelemetry documentation, your internal data residency policy — _add link_.
