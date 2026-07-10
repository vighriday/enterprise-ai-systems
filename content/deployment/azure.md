---
description: >-
  How to run an AI employee runtime on Azure, mapping memory, tools, control loop, and governance onto managed Azure services.
---

# Azure

{% hint style="info" %}
This page shows how to host the runtime around your model on Microsoft Azure. You map runtime components — the control loop, memory, tools, secrets, identity, and observability — onto Azure services: Azure Container Apps, AKS, or App Service for compute; Azure OpenAI as a model gateway backend; Key Vault for secrets; Managed Identity for auth; Azure Monitor and Application Insights for telemetry; and a VNet for private networking. The model stays stateless. The runtime is what you deploy, scale, and govern here.
{% endhint %}

## Why this matters

The intelligence is in the model, but the employee is in the runtime — and the runtime has to run somewhere. If your organization already standardizes on Azure for identity, networking, and compliance, hosting the runtime there lets the agent inherit controls you already operate: Entra ID for identity, Key Vault for secrets, Private Link for network isolation, and Azure Policy for guardrails.

The decision that shapes everything else is where the control loop executes and how it reaches the model. Get the compute tier, the identity model, and the network path right, and the rest of the platform composes cleanly. Get them wrong, and you retrofit secrets handling and network isolation under audit pressure.

## Core concepts

You place each runtime concern on a service designed for it, rather than building one large process that does everything. The compute tier runs your plan-execute-observe-reflect loop. Azure OpenAI (or an external provider reached through a gateway) serves the stateless model. Key Vault holds credentials. Managed Identity removes long-lived secrets from the auth path. Azure Monitor collects traces and metrics.

| Term | Definition |
| --- | --- |
| Azure Container Apps | Serverless container platform with built-in scaling, ingress, and revisions; good default for a single agent service. |
| AKS | Managed Kubernetes for teams needing pod-level control, custom operators, or a multi-service mesh. |
| App Service | Managed platform for web apps and APIs; a fit when the runtime is a conventional stateful HTTP service. |
| Azure OpenAI | Azure-hosted deployment of OpenAI models with regional data handling and Entra ID auth. |
| Key Vault | Managed store for secrets, keys, and certificates, accessed over Private Link. |
| Managed Identity | An Entra ID identity assigned to a workload so it authenticates without stored credentials. |
| Application Insights | The application-monitoring surface of Azure Monitor for traces, dependencies, and metrics. |

## Architecture diagram

```mermaid
flowchart TB
    User[User or upstream service] --> Ingress[Azure ingress]
    Ingress --> Runtime[Runtime compute ACA or AKS or App Service]
    Runtime -->|Managed Identity| KV[Key Vault]
    Runtime -->|Managed Identity| AOAI[Azure OpenAI]
    Runtime --> Memory[Managed database and cache]
    Runtime --> Tools[Internal tools via Private Link]
    Runtime --> AI[Application Insights]
    AOAI --> AI
    subgraph VNet[Private virtual network]
        Runtime
        KV
        Memory
        Tools
    end
```

## Deep explanation

### Choosing the compute tier

Start with Azure Container Apps. It runs your container, scales on HTTP concurrency or queue depth, and supports scale-to-zero for spiky agent workloads. Revisions give you controlled rollout and rollback. For most single-service runtimes, this is the least operational overhead.

Move to AKS when you need what Kubernetes provides: custom controllers, DaemonSets for node-level agents, a service mesh across many runtime services, or GPU node pools you schedule yourself. AKS gives you control at the cost of running a cluster. The [Kubernetes](../deployment/kubernetes.md) page covers those primitives in detail.

Choose App Service when the runtime is a conventional web API and your team already operates App Service. It handles TLS, autoscale, and deployment slots well, but gives you less say over the container runtime than the other two.

### Reaching the model

Treat Azure OpenAI as the backend behind your model gateway rather than calling it directly from business logic. You create a model deployment, then route requests through a thin gateway that handles retries, rate limits, cost attribution, and failover to a second region or provider. The gateway is part of the runtime; the model deployment is infrastructure it consumes.

Authenticate to Azure OpenAI with Managed Identity and Entra ID role assignments instead of an API key where possible. That removes a shared secret from the path and lets you audit access per workload identity.

### Secrets and identity

Assign the runtime a Managed Identity, then grant that identity read access to specific Key Vault secrets and to Azure OpenAI. Your code requests tokens from the platform at runtime; no key is baked into an image or environment file. Reference Key Vault secrets from Container Apps or App Service configuration so rotation happens in one place. This is the same principle as any secrets manager: the workload proves who it is, and the platform hands it a short-lived token.

### Networking

Put the runtime, Key Vault, your database, and internal tools inside a VNet, and reach Azure OpenAI and Key Vault over Private Link so traffic does not traverse the public internet. Restrict egress with network security groups and, where required, route outbound traffic through Azure Firewall so tool calls to external systems are logged and filtered.

### Observability

Instrument the runtime with OpenTelemetry and export to Application Insights. Capture each loop iteration as a span: the plan, the tool calls as dependencies, model latency and token counts, and the reflection step. Azure Monitor holds metrics and logs; alerts fire on error rate, latency, and cost per task. This is the audit trail an AI employee needs to be observable in production.

## Enterprise perspective

Azure is often chosen because the runtime can inherit an existing compliance boundary. Entra ID conditional access, Azure Policy, and Private Link are controls your security team may already run, so the agent enters production inside a governed perimeter rather than beside one.

Keep the runtime portable. Depend on standard interfaces — OpenTelemetry, OIDC, container images, the OpenAI-compatible API surface — so a move to another cloud or a second region is a configuration change, not a rewrite.

{% hint style="warning" %}
Do not scope Managed Identity or Key Vault access broadly for convenience. One identity with wide permissions across every secret and every model deployment becomes the blast radius when an agent is compromised. Grant least privilege per workload, and review the assignments as part of change control.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| API keys in environment variables | Fastest way to get a call working in a demo | Use Managed Identity and Key Vault references; remove static keys |
| Calling Azure OpenAI directly from business logic | No gateway exists yet, so code calls the SDK inline | Route through a model gateway for retries, quotas, cost attribution, failover |
| Public endpoints on Key Vault and the model | Private Link setup is skipped under deadline | Place resources in a VNet and enable Private Link before go-live |
| One shared Managed Identity for everything | Simpler to assign a single identity | Assign per-workload identities with least-privilege role assignments |
| Logs without per-iteration traces | Default logging captures requests, not agent reasoning | Emit OpenTelemetry spans per loop step to Application Insights |
| Picking AKS by default | Assumption that production requires Kubernetes | Start on Container Apps; adopt AKS only when you need cluster control |

## Key takeaways

- The model is stateless; on Azure you deploy, scale, and govern the runtime around it.
- Default to Azure Container Apps; choose AKS for cluster control, App Service for conventional web APIs.
- Reach Azure OpenAI through a model gateway, not from inline business logic.
- Use Managed Identity plus Key Vault so no long-lived secrets sit in images or config.
- Isolate the runtime, secrets, and model access inside a VNet over Private Link.
- Trace every loop iteration to Application Insights for observability and audit.

## What's next

If you need pod-level control, custom operators, or a multi-service mesh, continue to [Kubernetes](../deployment/kubernetes.md), which covers the primitives AKS exposes and how to structure the runtime as workloads.

**Further reading:** Azure Container Apps, Azure OpenAI, Key Vault, Managed Identity, and Azure Monitor product documentation — _add link_ for your organization's landing-zone and networking standards.
