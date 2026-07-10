---
description: >-
  How an AI agent slots into an enterprise's identity, secrets, network, and
  integration fabric without becoming an ungoverned side door into production.
---

# Enterprise Architecture

{% hint style="info" %}
An AI employee is not a new application you bolt onto the edge of the org. It is a new principal inside your existing architecture: it authenticates, holds secrets, crosses data boundaries, and calls the same systems your humans call. This page shows the reference shape that fits an agent into identity, secrets, network, and integration layers, and where governance and observability cut across all of them. The short version: the agent must sit inside your control planes, not beside them.
{% endhint %}

## Why this matters

Most teams start an agent project by wiring a model to a few APIs on a laptop. That prototype ignores every question your security, platform, and compliance teams will ask before it touches a customer. Who is this thing authenticating as? Where do its credentials live? What data can it read, and what can it change? Which network can it reach?

If you defer those questions, you end up with a shadow system: an agent holding a long-lived admin token, running outside the VPC, writing to your CRM with no audit trail. That is not an employee. It is an unmonitored integration with a language model attached to the trigger.

The agents that survive an enterprise review are the ones designed as first-class principals from the start. They inherit the identity model, the secrets rotation, the network segmentation, and the approval workflows you already run for humans and services. The runtime is where that inheritance is enforced. This page describes the architecture that makes the inheritance real.

## Core concepts

You are placing the agent runtime into four existing planes at once: identity, secrets, network, and integration. Two more planes cut across everything: governance and observability. The definitions below fix the vocabulary the rest of the site uses.

| Term | Definition |
| --- | --- |
| Principal | The authenticated identity the agent acts as. Usually a dedicated service account or workload identity, never a shared human login. |
| SSO / SAML / OIDC | The single sign-on protocols your workforce already uses. The agent's console access and its human operators authenticate through them. |
| Secrets manager | The vault that issues and rotates the credentials the agent uses to call tools. The runtime fetches short-lived tokens; it never stores static keys. |
| Data boundary | A line across which data changes classification or ownership. Crossing one is an event you log and often gate. |
| System of record | The authoritative store for a fact: the CRM for account status, the ledger for balances. The agent reads truth from here. |
| System of action | Where the agent effects change: sending mail, issuing refunds, opening tickets. Writes here have consequences. |
| Connector / MCP | A standardized adapter exposing a tool to the runtime. MCP (Model Context Protocol) is one open standard for describing tools and resources. |
| Approval gate | A human-in-the-loop checkpoint that pauses the agent before a high-impact action until a person approves. |
| Data residency | The requirement that data stay within a legal or geographic region, constraining where the runtime and model may run. |

## Architecture diagram

```mermaid
flowchart TB
    User[Human or Trigger] --> Gateway[API Gateway and Auth]
    Gateway --> Runtime[Agent Runtime]
    Runtime --> Connectors[Tools and Connectors via MCP]
    Connectors --> Record[Systems of Record]
    Connectors --> Action[Systems of Action]
    Runtime --> Gate[Approval Gate]
    Gate --> Approver[Human Approver]

    subgraph CrossCutting[Cross cutting planes]
        Gov[Governance and Policy]
        Obs[Observability and Audit Log]
    end

    Gateway -.-> Gov
    Runtime -.-> Gov
    Connectors -.-> Gov
    Gateway -.-> Obs
    Runtime -.-> Obs
    Connectors -.-> Obs
    Gate -.-> Obs
```

## Deep explanation

### Identity and SSO

Give the agent its own principal. A dedicated service account or workload identity means every action it takes is attributable to the agent, not to a borrowed human. Human operators reach the agent's console through your existing SSO, so who can start, pause, or reconfigure the employee is governed by the same directory groups that govern everything else.

Prefer short-lived, scoped tokens over standing grants. The runtime exchanges the agent's workload identity for a narrow token per tool call, using OIDC or your cloud's workload identity federation. When the agent's role changes, you change one policy, not a dozen embedded keys.

### Secrets management

The agent needs credentials to call tools, and those credentials are the highest-value target in the whole design. Keep them out of the model context entirely. The model never sees a secret; the runtime holds a reference, fetches the live credential from the secrets manager at call time, and injects it into the outbound request. Rotation happens in the vault on your existing schedule, transparent to the agent.

This separation matters because model context is quotable. Anything you put in the prompt can, in principle, surface in a log, a trace, or an output. Secrets live below that line, in the runtime's request layer, never in text the model can read or repeat.

### Data boundaries and the two systems

Draw an explicit line between the **system of record** and the **system of action**. Reading account status from the CRM is low-risk and reversible. Issuing a refund against the ledger is neither. Treat these as different trust tiers with different controls: broad read access to records, tightly scoped and gated write access to actions.

Every boundary crossing is a place to classify data and decide policy. When the agent pulls a customer record into its working context, that is regulated data entering the runtime, and the runtime must know it. Tag data at the connector, carry the classification through, and let governance decide what may leave.

### Network and VPC placement

Run the runtime inside your network perimeter, not on the public internet with keys punched through a firewall. The agent lives in the same VPC or private subnet as the services it calls, reaching internal systems over private endpoints. Egress to the model provider goes through a controlled path you can inspect and rate-limit.

Segmentation limits blast radius. If the agent is compromised or misbehaves, network policy should confine what it can reach to exactly the systems its role requires, and nothing adjacent.

### Integration via APIs, connectors, and MCP

The agent touches enterprise systems through connectors, not bespoke glue. A connector is a described, versioned adapter: it declares what tool it exposes, what inputs it takes, what it returns, and what permissions it needs. MCP is an open standard for these descriptions, which lets one runtime discover and call many tools through a uniform interface.

Standardizing here pays off in governance. When every integration is a described connector, you can enumerate exactly what the agent can do, apply policy per tool, and revoke a capability by removing one connector rather than editing agent code.

### Event-driven versus request-response

Two invocation shapes coexist. In **request-response**, a user or upstream service calls the agent through the gateway and waits for a reply, the pattern for interactive work. In **event-driven**, the agent subscribes to a queue or event stream and wakes when something happens: a ticket is filed, an invoice arrives, a threshold is breached.

Most production employees use both. A support agent answers live chats (request-response) and also drains a queue of overnight emails (event-driven). The runtime must handle each without conflating them, because their latency, retry, and idempotency requirements differ. An event consumer must be safe to retry; a synchronous call must return promptly or degrade cleanly.

### Human-in-the-loop approval gates

For high-impact actions, the runtime pauses and asks a person. The **approval gate** captures the proposed action, its inputs, and the agent's stated reason, then routes it to a human through the channel that team already uses. The agent resumes only on approval, and the decision is recorded.

Gates are where you buy confidence early in a deployment. You start with tight gates on nearly every write, watch the approval stream, and loosen them as the agent earns trust on specific action types. This is a policy dial the runtime exposes, not a code change.

### Audit logging, residency, and compliance

Every step the agent takes, every tool it calls, every boundary it crosses, and every gate decision writes an immutable audit record. This is not optional telemetry; it is the evidence your compliance and incident-response processes depend on. The audit log answers "what did the employee do, on whose authority, with what data" for any point in time.

Data residency constrains placement. If customer data must stay in a region, the runtime and the model endpoint serving that data run in that region. Design for this early: retrofitting residency onto a single-region agent is far harder than provisioning per-region runtimes from the start.

## Enterprise perspective

The reason to fit the agent into existing planes rather than build parallel ones is not tidiness. It is that your security and compliance investment already lives in those planes. Your SSO, your vault, your VPC, your audit pipeline, and your approval workflows encode years of hard-won controls. An agent that inherits them arrives pre-governed. An agent that reimplements them arrives ungoverned and unreviewed.

Architects should treat the agent runtime as a new tier in the existing stack, subject to the same reviews as any service that holds credentials and writes to production. The novelty is the model's autonomy, not the integration shape.

{% hint style="warning" %}
The most common failure is a prototype that graduates to production with its prototype credentials intact: one long-lived admin token, no VPC, no audit trail. It works in the demo and passes no review. Design the identity, secrets, and network placement before the agent does anything real, because these are the parts you cannot bolt on afterward without rebuilding.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Agent shares a human's login | Fastest way to get the demo working | Issue a dedicated service account or workload identity so actions are attributable |
| Static admin token embedded in config | Simplest to code; rotation feels like later's problem | Fetch short-lived scoped tokens from the secrets manager at call time |
| Runtime runs outside the VPC | Prototype lived on a laptop and never moved | Place the runtime in the private network with controlled egress |
| Read and write access treated the same | No distinction drawn between record and action | Split into trust tiers; gate writes to systems of action |
| No audit trail of agent actions | Logging deferred behind features | Emit an immutable record per step, tool call, and gate decision from day one |
| Residency discovered at review time | Single-region build assumed global reach | Provision per-region runtimes and model endpoints up front |

## Key takeaways

- The agent is a new principal inside your architecture, not an app beside it; it inherits identity, secrets, network, and integration planes.
- Keep secrets below the model line: the runtime fetches short-lived credentials; the model never sees them.
- Separate the system of record (reads) from the system of action (writes) and gate the writes.
- Standardize integration through described connectors and MCP so capabilities are enumerable and revocable.
- Support both request-response and event-driven invocation, with retry and idempotency handled per shape.
- Governance and observability cut across every plane; the audit log is evidence, not telemetry.

## What's next

Now that the agent has a place in your architecture, the next question is what happens inside the runtime over the life of a single request. Continue to [Runtime Lifecycle](../foundations/runtime-lifecycle.md) to trace a step from trigger through plan, execute, observe, and reflect.

**Further reading:** ../resources/glossary.md
