---
description: >-
  Containerize an agent runtime as a stateless, non-root, secret-free image ready for orchestration.
---

# Docker

{% hint style="info" %}
**Executive summary.** Docker gives you a reproducible boundary around the runtime — the system that wraps a stateless model with memory, tools, and a control loop. A well-built image is small, runs as a non-root user, holds no secrets, and keeps no durable state. All memory, vector data, and traces live in external services. This page shows a multi-stage Dockerfile, a `docker-compose` stack for local development, and the container topology you deploy to Azure next.
{% endhint %}

## Why this matters

The model is stateless. The employee is the runtime, and the runtime is what you ship. If you ship it inconsistently — one behavior on a laptop, another in staging, a third in production — you cannot reason about the agent's behavior or debug incidents. A container image fixes the runtime, its dependencies, and its entry point into one artifact you promote unchanged from development through production.

Docker also draws the line between what is code and what is configuration. Model API keys, database URLs, and tool credentials belong outside the image. When you bake them in, every image tag becomes a secret you cannot rotate without a rebuild, and every registry becomes a leak surface. Keeping the image clean lets you rotate credentials, swap backends, and run the same image across tenants.

## Core concepts

An agent container should do one thing: run the control loop. State, memory, and telemetry belong to services around it. That separation is what makes the container replaceable — you can kill and reschedule it without losing work.

| Term | Definition |
| --- | --- |
| Base image | The starting filesystem for your build. Prefer slim or distroless variants to cut size and attack surface. |
| Multi-stage build | A Dockerfile with a build stage that compiles dependencies and a runtime stage that copies only the result. |
| Non-root user | A dedicated unprivileged user the process runs as, so a container escape does not grant host root. |
| Secret injection | Supplying credentials at runtime via environment or mounted files, never written into image layers. |
| Health check | A command or endpoint the orchestrator polls to decide if the container is alive and ready. |
| Stateless container | A container that stores no durable data locally; all state lives in external stores. |
| External state | Vector database, memory store, and message queue reached over the network. |

## Architecture diagram

```mermaid
flowchart LR
  Client[Client or API gateway] --> Runtime[Agent runtime container]
  Runtime --> Model[Model API]
  Runtime --> Vector[Vector database]
  Runtime --> Memory[Memory and session store]
  Runtime --> Collector[Trace collector]
  Secrets[Secrets manager] -. injected at start .-> Runtime
  subgraph Host or Node
    Runtime
  end
```

## Deep explanation

### Multi-stage builds and small base images

A single-stage build ships your compiler, package caches, and build tools into production. A multi-stage build separates concerns: the first stage installs and compiles dependencies; the final stage copies only the runtime artifacts onto a slim base. The result is a smaller image, a shorter dependency scan, and fewer packages to patch.

Pick the smallest base that runs your language. For Python, `python:3.12-slim` is a reasonable default; distroless images go further by removing the shell and package manager entirely. Smaller images pull faster during autoscaling and give a CVE scanner less to flag.

```dockerfile
# syntax=docker/dockerfile:1

# --- build stage ---
FROM python:3.12-slim AS build
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# --- runtime stage ---
FROM python:3.12-slim AS runtime
RUN groupadd --system agent && useradd --system --gid agent --home /app agent
WORKDIR /app
COPY --from=build /install /usr/local
COPY --chown=agent:agent . .
USER agent
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8080/healthz')"
CMD ["python", "-m", "runtime.serve"]
```

### Non-root and least privilege

Containers run as root by default, which means a process escape starts with host root. Create a dedicated user and group, copy files with the correct ownership, and switch to that user with `USER` before the entry point. Combined with a read-only root filesystem and dropped Linux capabilities at deploy time, this narrows what a compromised agent can reach.

### Secrets and configuration injection

Never write credentials into a layer — layers are cached, shared, and pushed to registries. Inject configuration at start time. Locally, use an env file that is git-ignored. In production, mount secrets from a manager such as Azure Key Vault, HashiCorp Vault, or Kubernetes secrets, so rotation is a control-plane action, not a rebuild. Read values once at startup and fail fast if a required variable is missing.

### Health checks and stateless design

Expose a `/healthz` endpoint that verifies the process is up and its critical dependencies — model API, vector store — are reachable. Orchestrators use this signal to route traffic and to restart stuck containers. Because the container is stateless, a restart is cheap: an in-flight task resumes from external memory, and no local file is lost. Keep session state, retrieved documents, and traces in the services around the container, not inside it.

### Local development with compose

`docker-compose` reproduces the production topology on one machine: the runtime, a vector database, and a trace collector, wired on a shared network. Developers get the same dependency graph they will run against later, without cloud access.

```yaml
services:
  runtime:
    build: .
    ports:
      - "8080:8080"
    env_file:
      - .env.local
    environment:
      VECTOR_DB_URL: http://vector:6333
      OTEL_EXPORTER_OTLP_ENDPOINT: http://collector:4317
    depends_on:
      - vector
      - collector
  vector:
    image: qdrant/qdrant:latest
    ports:
      - "6333:6333"
    volumes:
      - vectordata:/qdrant/storage
  collector:
    image: otel/opentelemetry-collector:latest
    ports:
      - "4317:4317"
volumes:
  vectordata:
```

## Enterprise perspective

Treat the image as a governed artifact. Pin base images by digest, scan every build in CI, sign images, and promote the exact digest that passed scanning — do not rebuild between staging and production. Store the mapping from image digest to git commit so any running agent traces back to reviewed source. This is what turns a container from a convenience into an auditable unit of an AI employee.

{% hint style="warning" %}
Do not bake API keys, database passwords, or tool tokens into image layers, and avoid `latest` tags in production. A baked secret leaks with every registry pull and cannot be rotated without a rebuild; a floating tag makes deployments unreproducible and incidents hard to trace.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Secrets baked into the image | Convenience during early prototyping | Inject at runtime from a secrets manager or env file |
| Running as root | Docker's default user is root | Create a non-root user and switch with USER |
| Single-stage bloated image | Build tools copied into production | Use a multi-stage build with a slim runtime base |
| Local state in the container | Writing files to the container filesystem | Store state in a vector DB, memory store, or queue |
| No health check | Container marked healthy while unresponsive | Add HEALTHCHECK and a /healthz endpoint |
| Floating latest tag in production | Faster to type than pinning | Deploy by immutable digest tied to a git commit |

## Key takeaways

- The image packages the runtime; keep it small, non-root, and stateless.
- Use a multi-stage build so production carries no build tooling.
- Inject secrets and configuration at start time, never in a layer.
- Add a health check and let external services hold all durable state.
- Use `docker-compose` to mirror the runtime, vector DB, and trace collector locally.
- Promote images by immutable digest, mapped back to reviewed source.

## What's next

With a clean, stateless image built and running locally, you're ready to run it on managed infrastructure — see [../deployment/azure.md](../deployment/azure.md) for deploying the container to Azure.

**Further reading:** Docker multi-stage build documentation, your organization's container image policy — _add link_.
