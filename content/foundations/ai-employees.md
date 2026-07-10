---
description: >-
  What separates an AI employee from a tool: a scoped role, durable goals, an
  identity, permissions, memory, and accountability inside a governed runtime.
---

# AI Employees

{% hint style="info" %}
An AI employee is an agent deployed against real business responsibility, under governance and observability, in production. It owns a role or workflow end to end: it holds goals across time, uses tools, remembers what happened, operates under policy, reports to someone, and can be onboarded and decommissioned. The intelligence comes from the model. The employee comes from the runtime around it.
{% endhint %}

## Why this matters

Most teams start by asking "which model should we use?" That is the wrong first question. A model answers one prompt and forgets it happened. It has no name, no inbox, no permissions, no record of yesterday's decision. You cannot hold it responsible for anything, because it does not persist long enough to be responsible.

An AI employee is a different unit of work. You do not prompt it; you assign it a job. It carries that job across days and thousands of interactions. It has an identity your systems can authenticate, a scope your security team can audit, and a manager who reviews its output. When it acts, the action is attributable. When it fails, the failure is investigable.

Getting this distinction right changes how you budget, staff, and govern. Treating an agent like a tool leads to under-scoped permissions, no audit trail, and no owner when something breaks. Treating it as an employee forces you to answer the questions you would ask before any hire: what is it responsible for, what can it touch, who signs off on its work, and how do you remove it cleanly.

## Core concepts

An employee is defined less by intelligence and more by the structure wrapped around that intelligence. The table below names the parts you design deliberately.

| Term | Definition |
| --- | --- |
| Role | The bounded set of responsibilities the employee owns end to end, such as tier-1 support triage or invoice reconciliation. |
| Identity | A stable, authenticatable principal (service account, credential, agent ID) that ties every action back to this employee. |
| Scope | The explicit boundary of what the employee may decide and do, encoded as permissions and policy, not left to the model's judgment. |
| Memory | Durable state that lets the employee recall prior context, decisions, and outcomes across sessions. |
| Accountability | A named human or team that owns the employee's results and answers for them. |
| Lifecycle | The managed path from deployment through evaluation to decommission, mirroring hire, review, and termination. |

The move from tool to employee is the move from a stateless function you call to a stateful principal you employ.

## Architecture diagram

```mermaid
flowchart TD
    Manager[Human manager] -->|assigns role and goals| Employee
    subgraph Employee[AI employee in runtime]
        Identity[Identity and credentials]
        Memory[Durable memory]
        Loop[Control loop plan execute observe reflect]
        Model[Stateless model]
        Loop --> Model
        Loop --> Memory
        Loop --> Identity
    end
    Policy[Governance and policy] -->|constrains| Employee
    Employee -->|scoped calls| Tools[Tools and systems]
    Employee -->|logs and metrics| Observability[Observability]
    Observability --> Manager
```

## Deep explanation

### What makes something an employee and not a tool

A tool is invoked. You call it, it returns, and the interaction is over. A calculator, a search function, a single model completion: each is stateless and reactive. It has no goal of its own and no memory of being used.

An employee is delegated to. You hand it a responsibility and step back. Four properties mark the difference:

- **Durable goals.** The employee holds an objective across many steps and sessions, not just the current turn.
- **Initiative within scope.** It decides which steps to take to reach the goal, rather than waiting to be told each one.
- **Persistent identity.** Its actions accumulate under one authenticatable principal, so history and reputation attach to it.
- **Accountability.** A human owns its outcomes, which means its work must be observable and reviewable.

A model gives you none of these on its own. The runtime supplies all four. This is the site's core thesis in practice: the intelligence is in the model, but the employee is in the runtime.

### Scope of responsibility

Scope is the job description written in a form the system can enforce. For a human, a job description is guidance; a person can exercise judgment at the edges. For an AI employee, scope is a hard boundary. You decide in advance which decisions it may make alone, which require a human check, and which are forbidden.

Narrow scope is a feature, not a limitation. An employee that owns "refund requests under fifty dollars for orders shipped in the last thirty days" is easy to reason about, easy to audit, and easy to trust. An employee asked to "handle customer issues" has no boundary, so every failure mode is in play and no reviewer can predict its behavior. Start narrow. Widen scope only as evaluation earns it.

### Identity and permissions

Every action an employee takes must trace to a distinct identity. Do not run an agent under a shared human account or a blanket service credential. Give it its own principal so that logs, rate limits, and access grants belong to it alone.

Permissions follow identity and should be least-privilege. If the employee reconciles invoices, it reads the ledger and writes reconciliation records; it does not get write access to payroll because it happens to share a database. Scope the credential to the role, not to the convenience of the engineer wiring it up. When permissions and identity are tight, an audit answers "what did this employee do, and was it allowed to?" in one query.

### Memory and continuity

A human employee remembers last week's incident and applies the lesson. An AI employee needs the same continuity, and the model cannot provide it, because the model is stateless. The runtime holds memory: prior decisions, customer context, outcomes, and corrections. Memory is what lets the employee improve within a role instead of restarting from zero every session. It is also a governance surface, because what an employee remembers shapes what it will do next.

### The employee lifecycle

The clearest way to design an AI employee is to map it onto the human employment lifecycle. The parallel is not a metaphor for marketing; it is a checklist for the stages you must build.

| Human stage | AI employee equivalent | What you build |
| --- | --- | --- |
| Hiring | Deployment | Provisioning the agent into production with an identity and credentials. |
| Onboarding | Context and memory setup | Loading domain knowledge, policies, and the memory it starts from. |
| Job description | Scope and permissions | Encoding responsibilities as enforced boundaries and least-privilege access. |
| Management | Reporting and escalation | Defining who it reports to and when it hands off to a human. |
| Performance review | Evaluation | Measuring output quality, cost, and error rates against targets. |
| Termination | Decommission | Revoking credentials, archiving records, and removing the identity cleanly. |

If any stage is missing, you have a fragile deployment. An employee with no onboarding acts on stale assumptions. One with no performance review drifts without anyone noticing. One with no clean termination leaves live credentials behind after you stop trusting it.

## Enterprise perspective

In an enterprise, the employee framing decides who is accountable. When an AI employee approves a refund or files a ticket, someone must own that outcome the same way a manager owns a report's work. That owner needs observability into what the employee did and why, and the authority to pause or decommission it. Without a named owner, an AI employee becomes an orphaned process making consequential decisions that no one is watching.

The lifecycle framing also protects you at offboarding, the stage teams most often skip. A human who leaves has their badge deactivated the same day. An AI employee should be no different: when you retire it, revoke its identity and credentials immediately and archive its records for audit.

{% hint style="warning" %}
An AI employee is only as safe as its scope and its off switch. If you cannot answer "who owns this, what can it touch, and how do I shut it down in one action," it is not ready for production, no matter how capable the underlying model is.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Treating the agent as a tool, not an employee | Teams start from the model and stop at "it answers prompts." | Design the full lifecycle: identity, scope, memory, review, decommission. |
| Running under a shared or human credential | Fastest way to get it working in a demo. | Give each employee a distinct least-privilege principal. |
| Scope defined as intent, not enforcement | The prompt says what it should do, but nothing stops it. | Encode scope as permissions and policy the runtime enforces. |
| No named human owner | Ownership feels implicit because "the team" built it. | Assign one accountable person or role before deployment. |
| No clean offboarding path | Decommission is an afterthought once it works. | Build credential revocation and record archival before go-live. |

## Key takeaways

- A model is stateless and reactive; an AI employee holds goals, memory, and identity over time inside a runtime.
- What makes an employee is not raw intelligence but durable goals, initiative within scope, persistent identity, and accountability.
- Scope is a hard, enforced boundary, not guidance. Start narrow and widen only as evaluation earns it.
- Identity and least-privilege permissions make every action attributable and auditable.
- Design the full lifecycle, from deployment through evaluation to a clean decommission, before you ship.

## What's next

Now that you can tell an employee from a tool, the next page separates the two layers that make an employee possible: the stateless model and the runtime that wraps it, in [LLMs vs Agent Runtimes](../foundations/llms-vs-agent-runtimes.md).

**Further reading:** [Glossary](../resources/glossary.md)
