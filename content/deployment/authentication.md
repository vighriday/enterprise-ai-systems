---
description: >-
  How agent systems authenticate humans, services, and the agent itself so every call to a tool or API carries a scoped, attributable identity.
---

# Authentication

{% hint style="info" %}
Authentication (AuthN) answers one question: who is making this request. In an agent system there are three distinct principals to answer for — the human who initiated the work, the services that carry the request, and the agent itself acting on real APIs. Most production incidents in agent deployments trace back to collapsing these three into one shared token. This page separates them and shows how to issue short-lived, scoped credentials to each.
{% endhint %}

## Why this matters

An AI employee acts. It reads a CRM record, opens a support ticket, moves money, or deletes a row. Every one of those actions hits an API that must decide whether to allow it. That decision starts with identity.

When you deploy an agent without a clear identity model, you fall back to the easiest thing: a single API key or a broad OAuth token that the agent uses for everything. That token becomes a god-token — it can do anything, on behalf of anyone, and its actions cannot be traced to a real actor. When it leaks, the blast radius is your entire integration surface. Authentication is the layer that makes attribution and least privilege possible; without it, authorization (the next page) has nothing to reason about.

## Core concepts

Authentication in an agent runtime spans three planes: human-to-system, service-to-service, and agent-to-tool. Each uses different mechanisms, but all converge on the same goal — a verifiable, scoped, short-lived credential attached to every request.

| Term | Definition |
| --- | --- |
| Principal | Any entity a request can be attributed to: a human user, a service, or the agent. |
| OIDC / SSO | Identity-layer protocol on top of OAuth2. Verifies who a human is via an identity provider and issues an ID token. |
| OAuth2 | Authorization framework that issues access tokens so a client can call an API without holding the user's password. |
| mTLS | Mutual TLS. Both client and server present certificates, so each service proves its identity at the transport layer. |
| Workload identity | A short-lived, platform-issued credential a running workload gets from its environment instead of a stored secret. |
| Agent-as-principal | The agent holds its own identity and requests scoped tokens per tool, rather than reusing a human's or a shared credential. |
| On-behalf-of (OBO) | A flow where the agent exchanges the user's token for a downstream token that carries the user's identity and constrained scope. |

## Architecture diagram

```mermaid
sequenceDiagram
    participant U as Human user
    participant IdP as Identity provider
    participant RT as Agent runtime
    participant TS as Token service
    participant API as Tool or API

    U->>IdP: Sign in via OIDC SSO
    IdP-->>U: ID token plus refresh token
    U->>RT: Start task with ID token
    RT->>TS: Request scoped token for this tool and user
    TS->>TS: Validate agent identity via mTLS
    TS-->>RT: Short-lived scoped access token
    RT->>API: Call tool with scoped token
    API-->>RT: Result under user scope
    RT-->>U: Observed outcome
```

## Deep explanation

### Human authentication

Humans authenticate once, at the edge, through your identity provider using OIDC on top of OAuth2. Single sign-on gives you a verified ID token that names the user and the groups they belong to. The runtime never sees a password; it sees a signed token it can validate against the provider's public keys. This is the anchor of attribution — every downstream action the agent takes on this user's behalf traces back to this login.

Keep human sessions and agent execution separate. A user starting a long-running agent task should not require the agent to hold the user's full session token for hours. Instead, capture consent at start and exchange it for something narrower.

### Service-to-service authentication

Inside the cluster, services authenticate to each other with mTLS or platform-issued service accounts. On Kubernetes, a workload gets a projected service account token; on cloud platforms, workload identity federation lets a pod assume a role without a stored secret. The rule is: no long-lived static keys checked into config or baked into images. Every credential is issued at runtime by the platform and rotates automatically. A secrets manager (for example, HashiCorp Vault or a cloud KMS-backed store) holds anything that genuinely must persist, and the runtime reads it at boot with its own workload identity.

### The agent-as-principal problem

Here is the part unique to agent systems. The agent is not a passive service — it decides which tools to call and composes multi-step plans. It needs an identity of its own so its calls are attributable to the agent, not smeared across a shared key.

You have two patterns, and you choose per tool:

- **On-behalf-of.** The agent exchanges the user's token for a downstream token that carries the user's identity plus a constrained scope. The API sees the user acting through the agent. Use this when the action must respect the user's own permissions — reading their calendar, their tickets, their records.
- **Agent identity.** The agent uses its own credential, independent of any user. The API sees the agent. Use this for system-level work with no single human owner — a nightly reconciliation, a shared knowledge index refresh.

Both patterns issue one scoped token per tool, minted just in time, valid for minutes, not days. The agent never holds a credential that can call every integration. If the support tool leaks its token, the attacker can touch the support API for a few minutes — not your billing system, not your data warehouse.

### Token lifetime

Short lifetimes are your primary containment control. Access tokens should live minutes; refresh happens through the token service, which re-checks the agent's identity via mTLS each time. Long-lived tokens are the thing that turns a minor leak into a breach, so treat any credential valid for more than an hour as a design smell to justify explicitly.

## Enterprise perspective

Enterprises already run an identity provider, a secrets manager, and RBAC for humans. The work is extending that fabric to non-human principals — giving the agent a registered identity in the same directory, subject to the same lifecycle (issue, rotate, revoke) as any employee. When you offboard the agent, you revoke its identity once and every downstream token stops resolving.

Auditors will ask you to prove that a specific action was taken by a specific principal under a specific scope. That proof only exists if you separated the three planes above from day one.

{% hint style="warning" %}
A single shared token used by the agent for all tools is the most common and most damaging anti-pattern. It defeats attribution, defeats least privilege, and cannot be revoked without breaking every integration at once. If your agent authenticates with one key to everything, treat that as a priority-one finding.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| One god-token for all tools | Fastest path to a working prototype | Mint one scoped token per tool, per invocation |
| Agent reuses the user's full session token | Seems simpler than a token exchange | Use on-behalf-of exchange for a constrained downstream token |
| Long-lived static API keys in config | No token service in place yet | Issue short-lived credentials via workload identity and a token service |
| No distinct agent identity | Agent treated as just another service | Register the agent as its own principal in the identity provider |
| Secrets baked into container images | Convenient for local dev | Read secrets at runtime from a secrets manager using workload identity |

## Key takeaways

- Authenticate three principals separately: the human, the services, and the agent itself.
- Humans sign in through OIDC / SSO; services use mTLS or workload identity; the agent holds its own registered identity.
- Choose on-behalf-of when actions must respect a user's permissions, and agent identity for ownerless system work.
- Issue one scoped, short-lived token per tool, just in time — never a shared god-token.
- Register the agent in your identity fabric so it can be rotated and revoked like any employee.

## What's next

Authentication establishes who is calling; next you decide what that principal is allowed to do in [../deployment/rbac.md](../deployment/rbac.md).

**Further reading:** your identity provider's OIDC and token-exchange documentation — _add link_.
