---
description: >-
  How to operate AI employees in production with metrics, tracing, logging, dashboards, alerting, and agent-specific SLOs.
---

# Monitoring

{% hint style="info" %}
Monitoring answers one question in production: is this agent doing its job right now, and can you prove it? You instrument four signals — metrics, traces, logs, and derived SLOs — so that latency, token cost, success rate, and failure modes are visible before a customer or an auditor tells you about them. Monitoring is a runtime concern, not a model concern: the model does not know it is slow, expensive, or looping. The runtime does.
{% endhint %}

## Why this matters

An AI employee holds real business responsibility. When it stalls, loops, or burns tokens, the cost is measured in dollars, missed SLAs, and lost trust — not in a stack trace. A model call that costs 4 cents in a demo can cost thousands per day at production volume, and a runaway control loop can multiply that in minutes.

You cannot manage what you cannot see. Traditional service monitoring assumes deterministic request/response paths. Agents break that assumption: one user request fans out into a variable number of model calls, tool invocations, and reflection steps. You need instrumentation that follows the plan-execute-observe-reflect loop, not just the HTTP boundary around it.

This page builds directly on [Guide 08: Observability](../guides/08-observability.md). There you defined what to instrument; here you operate it in production.

## Core concepts

Monitoring watches a live system and tells you its current health. It is continuous, aggregate, and time-sensitive. Evaluation, by contrast, judges output quality against a graded dataset — it is periodic, offline or shadow, and answers "is the agent good," not "is the agent up." You need both, but do not confuse them: a green dashboard does not mean correct answers, and a passing eval suite does not mean the agent is healthy right now.

| Term | Definition |
| --- | --- |
| Metric | A numeric measurement over time — latency, token cost, step count, error rate. Cheap to store, good for alerting. |
| Trace | A causally linked tree of spans covering one agent run, showing each step, tool call, and model call. |
| Span | A single timed unit of work inside a trace — one tool call or one model call — with attributes and status. |
| Log | A structured event record tied to a trace and span, carrying context for debugging. |
| SLI | Service Level Indicator: a measured signal, such as p95 task success rate over 5 minutes. |
| SLO | Service Level Objective: a target for an SLI, such as success rate at or above 98 percent. |
| Monitoring | Continuous observation of live health. Answers is it working now. |
| Evaluation | Graded assessment of output quality against a dataset. Answers is it good. |

## Architecture diagram

```mermaid
flowchart LR
  A[Agent runtime] -->|spans per step tool model| B[OpenTelemetry SDK]
  A -->|counters and histograms| B
  A -->|structured events| B
  B --> C[OTel Collector]
  C --> D[Trace backend]
  C --> E[Metrics store]
  C --> F[Log store]
  D --> G[Dashboards]
  E --> G
  F --> G
  E --> H[Alerting engine]
  H --> I[On call and paging]
  G --> J[SLO reports]
```

## Deep explanation

### Metrics that matter for agents

Standard latency and error-rate metrics still apply, but agents need extra dimensions. Track these per agent, per version, and per tenant:

- **End-to-end latency** and **per-step latency** — a slow run is often one slow tool, not a slow model.
- **Token cost** — input and output tokens per run, converted to currency. This is your primary cost control.
- **Task success rate** — the fraction of runs that reach the goal, as judged by an explicit completion signal, not just absence of exceptions.
- **Step count** — model calls per run. A rising distribution is an early warning of loop runaway.
- **Tool error rate** — failures per tool. One flaky tool degrades the whole agent.

Use histograms, not averages. The p50 hides the runs that hurt you; watch p95 and p99.

### Tracing the control loop

Emit one trace per agent run with a stable trace ID. Open a child span for each iteration of the loop, and nested spans for every tool call and model call. Attach attributes: model name, token counts, tool name, arguments hash, and step status. OpenTelemetry is the standard here — its GenAI semantic conventions define attribute names for model calls, so your traces stay portable across backends. When a run misbehaves, the trace tells you exactly which step and which tool caused it.

### Logging with correlation

Structured logs (JSON) carry the detail traces summarize. Every log line includes the trace ID and span ID, so you can pivot from a dashboard anomaly to the exact events. Redact prompts and outputs according to your data policy — logs are a common place sensitive content leaks.

### Dashboards and alerting

Dashboards make the signals legible: one row per agent showing latency, cost, success rate, and step-count distribution. Alerts fire on the conditions that cause real harm — a cost spike beyond a daily budget, a step-count distribution that indicates loop runaway, a failure rate breaching an SLO, or a tool error rate climbing. Alert on symptoms your users feel, and route to on-call with enough context to act.

### SLOs for agents

Define objectives in agent terms: task success rate at or above a target, p95 end-to-end latency under a bound, and cost per successful task under a ceiling. Track error budgets against them. When the budget burns fast, slow down releases and investigate before shipping more change.

## Enterprise perspective

At enterprise scale, monitoring is also a governance artifact. Auditors and risk teams ask you to demonstrate that an AI employee operated within limits — that it did not exceed cost budgets, that failures were detected and handled, that sensitive data was not logged in the clear. Multi-tenant deployments need per-tenant metric labels so one customer's spike does not hide inside an aggregate. Retention policies on traces and logs must match your compliance obligations, and access to them should follow the same RBAC as the rest of your platform.

{% hint style="warning" %}
Do not log full prompts and model outputs without redaction. Traces and logs are the most common leak path for customer PII and secrets, and they often flow to third-party observability vendors. Apply redaction at the SDK boundary, before data leaves your process.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Monitoring only HTTP boundaries | Teams reuse web-service dashboards | Instrument the agent loop with spans per step, tool, and model call. |
| Averaging latency and cost | Averages are the default aggregation | Use histograms and watch p95 and p99. |
| No alert on step count | Loop runaway is unfamiliar | Alert when step-count distribution or per-run cost exceeds a budget. |
| Confusing monitoring with evaluation | Both feel like quality | Keep monitoring for live health, evaluation for output quality on a dataset. |
| Logging raw prompts and outputs | Convenient for debugging | Redact at the SDK boundary before export. |

## Key takeaways

- Instrument four signals: metrics, traces, logs, and derived SLOs.
- Add agent-specific metrics — token cost, step count, tool error rate, task success rate — beyond standard latency and errors.
- Emit one OpenTelemetry trace per run, with spans per step, tool call, and model call.
- Alert on cost spikes, loop runaway, and SLO breaches — the failures your users and finance team feel.
- Monitoring proves the agent is up; evaluation proves it is good. You need both.

## What's next

Once you can see an agent's health and cost in production, the next problem is running many of them at once — continue to [Scaling](../deployment/scaling.md).

**Further reading:** OpenTelemetry GenAI semantic conventions; your observability backend's dashboard and alerting docs — _add link_.
