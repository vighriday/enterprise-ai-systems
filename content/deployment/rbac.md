---
description: >-
  How to model agents as principals with roles, scope their tools and data to least privilege, and enforce permission checks inside the execution loop.
---

# RBAC

{% hint style="info" %}
Role-based access control (RBAC) treats each agent as a first-class principal with an identity and an assigned role. The role defines which tools, data, and side-effecting actions the agent may reach. You enforce the check inside the execution path, before any tool call resolves, and you scope roles per tenant so one customer's agent never touches another's data. RBAC is the mechanism that turns "the model can call anything" into "this employee can do exactly its job and no more."
{% endhint %}

## Why this matters

A stateless model does not have permissions. It has a token stream. Left alone, it will happily emit a tool call to delete a production record if the prompt leads it there. The runtime is where authorization lives, and RBAC is the standard way to express it.

Enterprise AI employees act against real systems: they refund payments, update CRM records, send email, and read customer data. Each of those is a permission you would never grant a new hire on day one without scoping. The same discipline applies to agents, except an agent can attempt thousands of actions per minute, so the blast radius of an over-permissioned agent is larger and faster than a human's.

RBAC gives you three things at once: a way to reason about what an agent can do without reading its prompt, an enforcement point that does not depend on the model behaving well, and an audit trail that ties every action to a role. You want all three before you put an agent in front of a customer.

## Core concepts

You model the agent as a principal, assign it a role, and bind that role to a set of permissions. Permissions gate tools, data scopes, and specific actions. The runtime checks the permission before executing, not after.

| Term | Definition |
| --- | --- |
| Principal | The identity an action runs as. For an agent, a service identity distinct from the human who triggered it. |
| Role | A named bundle of permissions assigned to a principal, for example `support-agent` or `finance-agent`. |
| Permission | A grant to perform one action on one resource, for example `crm.contact.read`. |
| Tool scope | The subset of registered tools a role may invoke. |
| Data scope | The rows, tenants, or record types a role may read or write. |
| Least privilege | Granting only the permissions the agent needs for its goal, nothing spare. |
| Side-effecting action | A tool call that changes external state, as opposed to a read. |
| Tenant isolation | Binding a role instance to one tenant so its data scope cannot cross customer boundaries. |

## Architecture diagram

```mermaid
flowchart TD
    A[Model proposes tool call] --> B[Runtime intercepts call]
    B --> C[Resolve principal and role]
    C --> D{Permission check}
    D -->|Denied| E[Return authorization error to model]
    D -->|Allowed and read only| F[Execute tool]
    D -->|Allowed and side effecting| G{Approval required by role}
    G -->|No| F
    G -->|Yes| H[Pause for human approval]
    H --> F
    F --> I[Record action in audit log]
    I --> J[Observation returned to model]
```

## Deep explanation

### Agents as principals

Give the agent its own identity, separate from the user who started the session. If a human triggers the agent, you carry both identities: the agent principal for its baseline role, and the invoking user for delegated scope. This lets you answer two different questions in the audit log: what did this agent do, and on whose behalf. Reusing a human's credentials for an agent collapses those questions and makes incident response guesswork.

### Scoping tools, data, and actions

A role gates three surfaces. Tool scope limits which functions the runtime will resolve. Data scope limits which records those functions may touch, usually enforced as a filter passed into the tool, not left to the model. Action scope separates reads from writes on the same resource, so a role can hold `invoice.read` without `invoice.void`.

Enforce all three in the runtime. Do not rely on the system prompt telling the model to avoid a tool. Prompt-level restrictions are guidance, not control; a determined prompt injection or an ordinary hallucination will route around them. The permission check is a hard gate that runs regardless of what the model decided.

### Least privilege and separating read from write

Start every role with no permissions and add only what the agent's goal demands. Split read tools from write and side-effecting tools deliberately. A research or triage agent often needs broad reads and zero writes. An agent that mutates state should hold the narrowest write grant that still lets it finish the job.

This separation also shapes your approval policy. Reads can run unattended. Side-effecting actions above a threshold, a refund over a set amount, a bulk update, a message to an external party, can require human approval tied to the role. The role declares which actions are auto-approved and which pause for a person.

### RBAC versus ABAC

RBAC assigns permissions through roles: you are a `finance-agent`, so you get the finance bundle. Attribute-based access control (ABAC) evaluates a policy over attributes at request time: allow if `resource.tenant == principal.tenant` and `amount < principal.limit` and `time` is within business hours. RBAC is simpler to reason about and audit; ABAC expresses conditions RBAC cannot, like per-record ownership or dynamic limits. Most enterprise agent deployments start with RBAC for the coarse grants and add a few ABAC-style checks, tenant match being the most common, where a static role is not expressive enough.

### Per-tenant isolation

In a multi-tenant deployment, a role is not enough on its own, because two customers share the same `support-agent` role definition. You bind each running agent to one tenant and inject that tenant as a mandatory filter on every data scope. The permission check then verifies both the role grant and the tenant match. Treat any tool call whose target tenant differs from the agent's bound tenant as a hard denial and an alert, not a normal error.

## Enterprise perspective

Model roles as versioned configuration, reviewed like code. A change that adds `payment.refund` to a role is a change to what your AI workforce can do to money, and it deserves a pull request, an approver, and a changelog entry. Keep the role catalog small and named after job functions, not after individual agents, so you can reason about the whole fleet.

Wire the permission check into your observability from day one. Every allow and every deny should emit a structured event with principal, role, tool, resource, and tenant. Denials are a signal: a spike in denied refunds may mean a prompt injection attempt or a broken plan, and you want to see it in a dashboard, not discover it in a postmortem.

{% hint style="warning" %}
Do not grant an agent a broad role during development and plan to tighten it before launch. Scope creep in prompts and tools makes the broad role load-bearing, and the narrowing never happens cleanly. Start least-privilege and add grants as concrete needs appear.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Enforcing tool limits only in the system prompt | Prompt restrictions feel like enough and are quick to write | Enforce in the runtime; treat the prompt as guidance only |
| Agent runs as the invoking user | Reusing existing credentials is the path of least resistance | Give the agent its own principal; carry the user separately for delegated scope |
| One role for every agent | Avoids the work of designing a role catalog | Define roles per job function and assign least privilege |
| Data scope left to the model | The tool signature accepts a tenant or filter as a normal argument | Inject tenant and record filters in the runtime, not from model output |
| No approval gate on side-effecting actions | Reads and writes share the same execution path | Tie approval thresholds to the role for writes above a limit |
| Tenant match assumed, not checked | Single-tenant testing hides the gap | Verify tenant equality on every data access and alert on mismatch |

## Key takeaways

- The model has no permissions; RBAC in the runtime is where authorization lives.
- Give each agent its own principal and a role named after a job function.
- Scope tools, data, and actions separately, and enforce the check before the tool resolves.
- Split read from write, and tie approval requirements for side-effecting actions to the role.
- Bind roles to a tenant and treat any cross-tenant access as a hard denial.
- Use RBAC for coarse grants; add ABAC-style checks like tenant match where roles are not expressive enough.

### Example roles and permissions

| Role | Read grants | Write / side-effecting grants | Approval |
| --- | --- | --- | --- |
| `support-agent` | `ticket.read`, `customer.read` | `ticket.reply`, `ticket.tag` | Auto |
| `finance-agent` | `invoice.read`, `payment.read` | `payment.refund` up to a set limit | Human above limit |
| `research-agent` | `docs.read`, `crm.read` | none | N/A |
| `ops-agent` | `deploy.status.read` | `deploy.rollback` | Human always |

## What's next

Roles decide what an agent may do, but the tools behind those permissions still need credentials to reach real systems, and those credentials must never sit in a prompt or a role definition. Continue to [Secrets](../deployment/secrets.md) for how to store and inject them safely.

**Further reading:** your organization's role catalog and access-review policy — _add link_.
