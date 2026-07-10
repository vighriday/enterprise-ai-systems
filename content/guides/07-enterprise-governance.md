---
description: >-
  How enterprises grant, constrain, and account for an AI employee's actions
  through a cross-cutting control plane of identity, policy, and audit.
---

# Guide 07 — Enterprise Governance

{% hint style="info" %}
Governance is the layer that decides what your AI employee is _allowed_ to do, proves what it _did_ do, and stops it when something goes wrong. It sits across every part of the runtime — memory, tools, and the control loop — as a control plane, not a single component. Without it, an agent is an unaccountable process with production credentials. With it, an agent is an employee with an identity, a permission set, a manager, and a paper trail.
{% endhint %}

## Why this matters

You already govern human employees. A new hire gets an identity, a role, a set of systems they can touch, an approval chain for risky actions, and a record of what they accessed. Nobody signs an offer letter that reads "do anything, to any system, with no log." Yet the first version of most agents ships exactly that way: one shared API key, full database access, and no record of intent.

The stakes are higher than with humans because agents act faster and at greater volume. A human who misreads a refund policy issues a few bad refunds before someone notices. An agent that misreads the same policy can issue ten thousand before the next dashboard refresh. Speed is the feature and the hazard. Governance is how you keep the feature without the incident becoming existential.

Governance is also what makes an agent _deployable_ under real constraints. Your security team, your auditors, and your regulators do not care that the model is capable. They care whether you can answer three questions: Who was allowed to do this? Who actually did it? Can you prove both after the fact? Everything in this guide exists to make those answers "yes."

## Core concepts

Governance is the sum of several distinct mechanisms. Treat them as separate systems that compose, not as one setting.

| Term | Definition |
| --- | --- |
| Principal | The identity that an action is attributed to. An agent is its own principal, distinct from the user who triggered it and the service that hosts it. |
| RBAC | Role-based access control. Permissions are attached to a role; the agent holds a role, so it inherits only that role's rights. |
| Policy engine | A service that evaluates a proposed action against rules and returns allow, deny, or require-approval, before the action runs. |
| Human-in-the-loop | A checkpoint where a person must approve an action before the runtime executes it. |
| Guardrail | An automated filter on inputs or outputs that blocks disallowed content or actions without a human. |
| Spend limit | A hard ceiling on money or tokens the agent can consume in a window, enforced by the runtime. |
| Audit trail | An append-only, tamper-evident record of every decision, action, and approval, keyed to a principal and a time. |
| Kill switch | A mechanism to halt one agent, one class of agents, or all agents immediately, independent of their control loop. |

The through-line: every mechanism binds an _action_ to a _principal_ under a _rule_, and records the result. That binding is what turns "the model did something" into "employee X took action Y, authorized by rule Z, at time T."

## Architecture diagram

```mermaid
flowchart TB
    subgraph Runtime
        Loop[Control loop]
        Tools[Tool layer]
    end
    subgraph ControlPlane[Governance control plane]
        ID[Identity and principal]
        RBAC[RBAC and permissions]
        Policy[Policy engine]
        Guard[Input output guardrails]
        Limits[Rate and spend limits]
        Approval[Human approval queue]
        Audit[Audit trail]
        Kill[Kill switch]
    end
    Loop -->|proposes action| Policy
    ID --> Policy
    RBAC --> Policy
    Policy -->|allow| Tools
    Policy -->|deny| Loop
    Policy -->|needs sign off| Approval
    Approval -->|approved| Tools
    Guard --> Tools
    Limits --> Tools
    Tools -->|logs| Audit
    Policy -->|logs| Audit
    Approval -->|logs| Audit
    Kill -.halts.-> Loop
    Kill -.halts.-> Tools
```

## Deep explanation

### Identity: the agent is a principal

The first governance decision is who the agent _is_. The wrong answer is to reuse a human's credentials or a shared service key. If the agent acts as a human, your logs blame the human, and RBAC gives the agent every right that person has — usually far more than the job needs. If it acts as a shared key, you cannot tell one agent's actions from another's.

Give each agent its own machine identity: a service account or workload identity with a stable principal ID. Every downstream call carries that ID. Now three separable facts exist in your logs — the human who initiated the task, the agent principal that acted, and the tool that executed — and you can reason about each independently. When the agent acts on a user's behalf, model this as delegation: the agent's own identity plus a scoped, expiring token representing the user's consent, never the user's raw credentials.

### RBAC and least privilege

Once the agent has an identity, attach a role. The role grants the minimum the job requires and nothing more. A support agent that reads orders and issues refunds under a threshold does not need write access to the user table, and certainly not to billing configuration.

Scope permissions along three axes: which tools the agent may call, which resources each tool may touch, and which operations it may perform on them. "Read orders for the current customer" is a permission. "Access the orders service" is a liability. Narrow scopes also shrink the blast radius of a compromised or confused agent — the damage is bounded by the role, not by the model's imagination.

### The policy engine: decisions before actions

RBAC answers "may this role touch this resource at all." A policy engine answers the situational question: given _this_ action, _these_ arguments, and _this_ context, allow, deny, or escalate? Policy is where dynamic rules live — refunds above a threshold need approval, data exports are blocked outside business hours, actions on flagged accounts always escalate.

Put the policy check _before_ execution, in the path between the control loop proposing a tool call and the tool layer running it. The engine sees the proposed action and its arguments, evaluates the rules, and returns a verdict. Keep policies as data, not code buried in the agent, so security owners can read and change them without a model deploy. Every verdict — allow, deny, escalate — is logged with the rule that produced it.

### Human-in-the-loop and approval workflows

Some actions are too consequential to run autonomously, at least early on. For those, the policy engine returns require-approval, and the runtime pauses the action, enqueues it for a human, and resumes only on sign-off. The human sees the proposed action, its arguments, and the agent's stated reason, then approves or rejects.

Two design rules keep this workable. First, the pause must be _durable_ — the agent's state persists while it waits, so an approval an hour later still resumes cleanly (see [Guide 04 — Memory](../guides/04-memory.md)). Second, tune the approval rate deliberately. Approve everything and the human is a rubber stamp who adds latency without judgment. Approve nothing and you have no brake. Start with a low autonomy threshold and raise it as the agent earns trust against its audit history.

### Guardrails: automated input and output filtering

Guardrails are the checks fast and clear enough to run without a human. On the input side, they screen for prompt injection, disallowed requests, and out-of-scope instructions before the model ever plans. On the output side, they scan the agent's proposed text and actions for leaked secrets, personal data, unsafe content, or malformed tool calls.

Guardrails and the policy engine are complementary. Guardrails handle content — is this text or payload acceptable. Policy handles authorization — is this principal permitted to take this action here. An output can pass the guardrail as clean text yet be denied by policy because the agent lacks the right, and vice versa. Run both.

### Rate and spend limits

An agent in a bad loop can burn money and quota at machine speed. Enforce hard ceilings in the runtime, not as guidance in the prompt: maximum tool calls per task, maximum model tokens per hour, maximum dollars per day, maximum actions against any single account. When a limit trips, the runtime halts the agent and raises an alert rather than degrading silently. These limits are also a cheap early-warning signal — an agent that suddenly hits its ceiling is usually stuck or under attack.

### Data governance and compliance

Governance decides not just which actions run but which _data_ the agent may read, retain, and emit. Classify data, and let policy gate access by classification — an agent cleared for order metadata should never see raw payment details. Constrain what enters long-term memory, because anything the agent remembers is data you now store, retain, and must be able to delete on request.

Compliance frameworks turn this into obligations. SOC 2 expects documented access controls, change management, and monitoring — your RBAC, policy-as-data, and audit trail are the evidence. GDPR expects a lawful basis for processing, data minimization, and the ability to honor deletion and access requests — which means you must know exactly what the agent read and stored, per subject. The audit trail is the spine of both: an append-only, tamper-evident, time-stamped record binding every action to a principal and a rule. Design it as a first-class store, not log lines you hope to grep later.

### Safety boundaries and kill switches

Finally, assume something will go wrong and build the stop before you need it. A kill switch halts an agent independent of its own control loop — you cannot ask a misbehaving agent to please stop. Build it at three granularities: one agent, one class of agents, and everything. The switch should revoke the agent's identity or credentials at the source, so in-flight tool calls fail closed rather than draining a queue of damage. Rehearse it. A kill switch nobody has ever pulled is a hypothesis, not a control.

## Enterprise perspective

Governance is where the AI employee stops being a demo and becomes something your security, legal, and compliance functions can sign off on. In practice, adoption stalls not because the agent is not capable but because no one can answer the auditor. Building identity, policy, and audit in from the start is far cheaper than retrofitting them after your first incident review.

Treat governance as an ownership boundary, not just a technical one. The engineering team owns the runtime, but security should own the policies and roles, and compliance should own the audit-retention and data-classification rules. Policy-as-data is what makes that split possible — the people accountable for the rules can change them without waiting on a model deploy.

{% hint style="warning" %}
Do not let the model police itself. A prompt that says "never issue refunds over 500 dollars" is a suggestion the model can be talked out of by a clever input. Enforce every consequential limit in the runtime, outside the model's reach. If bypassing a control only requires convincing the model, it is not a control.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Agent runs on a human's credentials | Fastest way to get it working in a demo | Give each agent its own machine identity and scoped delegation tokens |
| One shared key for all agents | Simpler to provision at first | Per-agent principals so logs and limits attribute actions correctly |
| Permissions set to "just make it work" | Broad access removes friction during development | Least-privilege roles scoped by tool, resource, and operation |
| Guardrails written into the prompt | Feels like the natural place to state rules | Enforce limits and policy in the runtime, outside the model |
| Approval on everything or nothing | No deliberate autonomy threshold was chosen | Escalate only high-consequence actions and raise the bar as trust grows |
| Audit trail is scattered log lines | Logging added late, for debugging not accountability | Append-only, tamper-evident audit store keyed to principal and time |
| Kill switch never tested | It exists on paper, so it feels handled | Rehearse halting one agent, a class, and all agents; verify fail-closed |

## Key takeaways

- The agent is its own principal — give it a distinct identity so actions are attributable and permissions are scoped to the job.
- RBAC bounds what the role _can_ touch; the policy engine decides what a specific action _may_ do, before it runs.
- Human-in-the-loop is a durable pause for high-consequence actions; tune the threshold, do not rubber-stamp or block everything.
- Guardrails filter content automatically; policy authorizes actions. Run both — they catch different failures.
- Enforce rate and spend limits in the runtime, never in the prompt.
- The audit trail is the spine of SOC 2 and GDPR compliance: append-only, tamper-evident, keyed to a principal and time.
- Build and rehearse a kill switch at three granularities before you need it, and make it fail closed.

## What's next

Governance decides and records what the agent is allowed to do; next you need to _see_ what it is actually doing in production, which is the subject of [Guide 08 — Observability](../guides/08-observability.md).

**Further reading:** [../resources/glossary.md](../resources/glossary.md), [../resources/research-papers.md](../resources/research-papers.md)
