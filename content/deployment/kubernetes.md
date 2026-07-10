---
description: >-
  Deploy the agent runtime on Kubernetes with stateless pods, external state, autoscaling on queue depth, and per-environment namespaces.
---

# Kubernetes

{% hint style="info" %}
Kubernetes gives the agent runtime what it needs to run as an AI employee: repeatable rollouts, health-based restarts, and autoscaling. The rule that makes it work is simple — keep the runtime pods stateless and push all agent state (memory, task queues, checkpoints) to external stores. Scale on the metrics that reflect real load: queue depth and end-to-end latency, not CPU.
{% endhint %}

## Why this matters

The runtime is the part of the system around the model — memory, tools, the control loop, governance. In production you run many copies of it, they crash, they get redeployed, and they must handle bursts of work without a human touching the cluster. Kubernetes is the standard way to get that behavior, and most enterprises already run it.

The mistake teams make is treating an agent pod like a stateful worker that "owns" a conversation. Agents are long-lived and hold context, so it feels natural to pin a session to a pod. That coupling breaks every operational property you want: you can't restart a pod without dropping work, you can't scale down, and a node failure loses in-flight tasks. The fix is to keep the pod stateless and store state where it survives a pod dying.

## Core concepts

You are packaging the runtime as a container, running N replicas of it, and letting the platform reschedule and scale them. State lives outside the pod so any replica can pick up any task.

| Term | Definition |
| --- | --- |
| Deployment | A controller that runs and maintains N identical, interchangeable pods. The default for a stateless runtime. |
| StatefulSet | A controller giving pods stable identity and per-pod storage. Use for the stores, not the runtime. |
| Horizontal Pod Autoscaler | Adjusts replica count based on a metric (CPU, or a custom one like queue depth). |
| ConfigMap | Non-secret configuration (model names, timeouts, feature flags) injected as env vars or files. |
| Secret | Sensitive values (API keys, DB credentials); prefer an external secrets manager synced in. |
| Liveness probe | Tells Kubernetes to restart a pod that is wedged. |
| Readiness probe | Tells Kubernetes when a pod can receive traffic. |
| Job | A run-to-completion workload for a long agent task that must finish, not serve requests. |
| Namespace | A logical partition; use one per environment (dev / staging / prod). |
| NetworkPolicy | Firewall rules between pods; default-deny, then allow only what the runtime needs. |

## Architecture diagram

```mermaid
flowchart TB
  subgraph cluster [Kubernetes cluster]
    subgraph prod [Namespace prod]
      ing[Ingress] --> svc[Runtime Service]
      svc --> d[Runtime Deployment pods]
      hpa[HPA] -.scales.-> d
      d --> job[Agent Job for long tasks]
    end
    subgraph data [Namespace data]
      mem[Memory store StatefulSet]
      q[Task queue]
    end
  end
  d --> mem
  d --> q
  d --> model[External model API]
  q -.queue depth.-> hpa
```

## Deep explanation

### Deployment, not StatefulSet, for the runtime

Run the runtime as a `Deployment`. Its pods are interchangeable: any replica can serve any request or process any queued task because it reads state from external stores on each turn. This lets Kubernetes roll out new versions, drain nodes, and scale freely.

Reserve `StatefulSet` for the stores that genuinely need stable identity and per-pod disks — a self-hosted vector database or message broker. Managed services (a hosted queue, a managed Postgres or vector store) are usually the better choice, and they take the hardest state problem off your cluster entirely.

### Where agent state lives

State belongs outside the pod, in three places: durable memory (conversation history, embeddings) in a database or vector store; the work backlog in a queue or broker; and checkpoints for in-progress plans so a task can resume on another pod after a crash. With this split, killing a pod costs one retry, not one lost task.

### Autoscaling on the right signal

CPU is a poor proxy for agent load, because pods spend most of their time waiting on model and tool calls. Scale on what reflects backlog and user experience: queue depth per pod, or request latency. You expose these as custom metrics (via the Prometheus Adapter or `external.metrics.k8s.io`) and point the HPA at them. Set sensible `minReplicas` to absorb the next burst without a cold start, and a `maxReplicas` ceiling so a runaway loop or a flood of tasks cannot exhaust your model-provider quota or budget.

### Long-running tasks as Jobs

A request-serving Deployment is the wrong home for an agent task that runs for twenty minutes. Model those as `Job` objects: one pod, run to completion, retried on failure with `backoffLimit`, and cleaned up with `ttlSecondsAfterFinished`. The serving tier enqueues the task; a Job (often created by a controller consuming the queue) executes it. This keeps long work from blocking request handlers or being killed by a rollout.

### Sample Deployment and HPA

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: agent-runtime
  namespace: prod
spec:
  replicas: 3
  selector:
    matchLabels: { app: agent-runtime }
  template:
    metadata:
      labels: { app: agent-runtime }
    spec:
      containers:
        - name: runtime
          image: registry.example.com/agent-runtime:1.8.0
          ports:
            - containerPort: 8080
          envFrom:
            - configMapRef: { name: runtime-config }
            - secretRef: { name: runtime-secrets }
          resources:
            requests: { cpu: "250m", memory: "512Mi" }
            limits: { cpu: "1", memory: "1Gi" }
          readinessProbe:
            httpGet: { path: /readyz, port: 8080 }
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet: { path: /healthz, port: 8080 }
            initialDelaySeconds: 15
            periodSeconds: 20
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: agent-runtime
  namespace: prod
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: agent-runtime
  minReplicas: 3
  maxReplicas: 30
  metrics:
    - type: Pods
      pods:
        metric: { name: queue_depth_per_pod }
        target:
          type: AverageValue
          averageValue: "20"
```

### Config, secrets, probes

Put non-secret settings in a `ConfigMap` and mount them with `envFrom`. Keep credentials in a `Secret`, and in production sync those from a real secrets manager (External Secrets Operator, or a CSI driver) rather than committing them. Wire probes carefully: `/readyz` should fail while the pod is still loading configuration or its model client, so it never receives traffic early; `/healthz` should reflect a wedged process so Kubernetes restarts it.

## Enterprise perspective

Give each environment its own namespace, apply `ResourceQuota` and `LimitRange` per namespace, and default to a deny-all `NetworkPolicy` so pods can reach only the stores, the model endpoint, and the tools they are authorized to call. This turns the network into an enforcement layer for least privilege, which auditors and security teams expect.

{% hint style="warning" %}
An unbounded `maxReplicas` combined with a per-call model API turns a bug in your control loop into a direct financial event: more pods make more calls, faster. Cap replica count, set per-pod rate limits, and alert on spend, not just pod count.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Pinning sessions to pods | Agents feel stateful, so affinity seems natural | Keep pods stateless; store memory and checkpoints externally |
| Autoscaling on CPU | It is the default HPA metric | Scale on queue depth or latency via custom metrics |
| Running long tasks in serving pods | Reuses the request path | Use Jobs with retries and TTL cleanup |
| Secrets baked into images or ConfigMaps | Fast to ship | Use Secrets synced from a secrets manager |
| No NetworkPolicy | Cluster allows all traffic by default | Default-deny, then allow only required egress |
| No maxReplicas ceiling | Optimizing for throughput | Cap replicas and add spend alerts |

## Key takeaways

- Run the runtime as a stateless `Deployment`; reserve `StatefulSet` for self-hosted stores.
- Keep memory, queues, and checkpoints external so any pod can resume any task.
- Autoscale on queue depth or latency, not CPU, and always set a `maxReplicas` ceiling.
- Execute long agent tasks as `Job` objects with retries and TTL cleanup.
- Isolate environments with namespaces, quotas, and default-deny `NetworkPolicy`.

## What's next

Now that the runtime runs and scales on the cluster, secure how it proves identity to your services and model providers in [Authentication](../deployment/authentication.md).

**Further reading:** Kubernetes documentation on Deployments, HPA, and NetworkPolicy; your platform team's cluster and namespace conventions — _add link_.
