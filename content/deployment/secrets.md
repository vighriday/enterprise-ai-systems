---
description: >-
  How to store, inject, and rotate the credentials an agent runtime needs without exposing them to the model, logs, or images.
---

# Secrets

{% hint style="info" %}
An agent runtime holds credentials that a stateless model must never see: database passwords, tool API keys, signing keys, OAuth client secrets. Store them in a secrets manager, inject them at runtime as short-lived values, and keep them out of the prompt, the logs, and the model's memory. The model reasons; the runtime holds the keys.
{% endhint %}

## Why this matters

An AI employee acts on real systems. To send an email, charge a card, or query a warehouse, the runtime must present valid credentials to each tool. Those credentials are the blast radius. If one leaks, an attacker inherits every permission the agent has.

The failure modes here are specific to agents. A model that can read its own context can read a key you pasted into the system prompt. A trace exporter that captures tool inputs can ship a token to a third-party observability vendor. A memory store that persists conversation turns can write a password to disk forever. You are not just protecting a web server; you are protecting a system that logs, reflects on, and stores its own inputs by design.

The fix is separation. The model produces intent ("charge this customer"). The runtime resolves that intent into an authenticated call, fetching the credential at the moment of use and never surfacing it back to the model.

## Core concepts

You manage secrets across three layers: where they live, how they reach the process, and how the model is kept away from them.

| Term | Definition |
| --- | --- |
| Secrets manager | A dedicated service that stores, encrypts, and audits access to credentials (HashiCorp Vault, AWS Secrets Manager, Azure Key Vault, Google Secret Manager). |
| KMS | A key management service that holds encryption keys and performs encrypt/decrypt operations without exposing the key material. |
| Short-lived credential | A token that expires quickly (minutes to hours), issued on demand rather than stored as a long-lived static key. |
| Runtime injection | Providing a secret to the process at start or per request, via environment, mounted file, or API call, rather than baking it into the artifact. |
| Rotation | Replacing a credential on a schedule or after suspected exposure, with old and new valid briefly to avoid downtime. |
| Workload identity | A cluster-issued identity (Kubernetes service account, cloud IAM role) that lets a process authenticate to the secrets manager without a bootstrap password. |

## Architecture diagram

```mermaid
flowchart LR
  ID[Workload identity] --> RT[Agent runtime]
  RT -->|authenticate| SM[Secrets manager]
  SM -->|short lived credential| RT
  RT -->|inject at call time| TA[Tool adapter]
  TA -->|authenticated request| EXT[External system]
  RT -.redacted.-> OBS[Logs and traces]
  RT -.never.-> MODEL[Model context]
  SM -->|audit event| AUD[Audit log]
```

## Deep explanation

### Never bake secrets into images or prompts

A container image is a shared, cached, distributed artifact. Anything in it is readable by anyone who can pull it, including layers you thought you overwrote. Do not put keys in the image, in build args, or in a committed `.env` file. The same rule applies to the prompt: the system prompt is data the model can echo, summarize, or exfiltrate under adversarial input. Treat every string the model can read as public.

Instead, the image ships code only. The credential arrives at runtime.

### Fetch from a secrets manager using workload identity

The bootstrap problem is real: how does the process authenticate to the secrets manager without a stored password? Solve it with an identity the platform issues. On Kubernetes, a service account token is exchanged for a Vault or cloud role. On a managed cloud, an IAM role attached to the workload grants access to Secrets Manager or Key Vault directly. No static bootstrap secret exists to leak.

The manager returns the credential over a mutual-TLS channel, records who asked and when, and enforces its own access policy. That audit trail is where you answer "which agent read the payments key at 03:00."

### Prefer short-lived, dynamically issued credentials

Static keys are a liability because they persist. A better pattern is dynamic credentials: the runtime asks the manager for a database credential scoped to this agent, valid for one hour. Vault database secrets engines and cloud STS both do this. If the token leaks through a log, it is already expired or expires soon, and it is traceable to a single lease.

### Keep secrets out of logs, traces, and memory

This is the agent-specific trap. Structured logging, OpenTelemetry spans, and prompt/response capture will record whatever passes through them. Redact at the source: maintain a deny-list of secret field names, scrub headers like `Authorization`, and never log raw tool inputs that carry credentials. Configure your memory layer to exclude tool-call arguments from persisted turns. Assume anything written once is written forever.

### Inject at the boundary, not into the reasoning loop

The tool adapter, not the model, holds the key. The model emits `send_invoice(customer_id)`. The adapter looks up the credential, attaches it to the outbound request, and returns only the result. The secret never enters the context window, so it cannot appear in a reflection step, a summary, or a handoff to another agent.

## Enterprise perspective

Secrets management is where security review meets the agent's autonomy. Auditors will ask for the access log, the rotation schedule, and proof that no human-readable key exists in source control or images. Wire the secrets manager's audit stream into the same pipeline as your other governance signals so an unexpected read triggers an alert, not a post-incident discovery.

Rotation deserves rehearsal. A credential that cannot be rotated without downtime will not be rotated, which means it will be old when it leaks. Design tools to reload credentials without a restart, and run rotation regularly in staging so the runbook is proven before an incident forces it.

{% hint style="warning" %}
The most common leak is not a breach; it is your own observability. Verify that traces, prompt logs, and persisted memory are redacted before you connect a third-party monitoring vendor. Send one test request with a fake token and confirm it does not appear downstream.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Key pasted into the system prompt | Fastest way to give a tool access during a demo | Move it to the secrets manager; inject at the tool adapter |
| Secret baked into the container image | Build scripts read a local `.env` into the image | Ship code only; fetch credentials at runtime via workload identity |
| Long-lived static API keys | Dynamic issuance seems like extra setup | Use short-lived credentials with automatic expiry and lease tracking |
| Token captured in traces | Default tracing records tool inputs verbatim | Redact known secret fields and auth headers at the exporter |
| Credential persisted in memory | Memory stores whole conversation turns including tool args | Exclude tool-call arguments from the persisted memory schema |
| Rotation never tested | No downtime-free reload path exists | Support hot credential reload and rehearse rotation in staging |

## Key takeaways

- The model reasons about intent; the runtime holds the keys and presents them at the call boundary.
- Never place secrets in images, build args, committed files, or prompts.
- Authenticate to the secrets manager with a platform-issued workload identity, not a bootstrap password.
- Prefer short-lived, dynamically issued credentials so a leaked token expires quickly and is traceable.
- Redact secrets from logs, traces, and memory at the source, before they reach any external vendor.
- Make rotation routine and downtime-free, and prove the runbook in staging.

## What's next

Once credentials are stored, injected, and rotated safely, you need to see the runtime in operation, which is covered in [Monitoring](../deployment/monitoring.md).

**Further reading:** your secrets manager's audit and dynamic-credential documentation — _add link_.
