---
description: >-
  How to see what an AI employee actually did — tracing, structured logs,
  metrics, replay, and production evals that make agents debuggable and auditable.
---

# Guide 08 — Observability

{% hint style="info" %}
An agent that runs unobserved is a liability, not an asset. Because the runtime makes many nondeterministic decisions per task — which tool to call, what to pass it, whether to retry — you cannot reason about behavior from code alone. You need a recorded, queryable account of every step. This guide covers the four signals of agent observability (traces, logs, metrics, and production evals), how to structure them, and why debuggability and auditability turn out to be the same capability built twice.
{% endhint %}

## Why this matters

When a traditional service misbehaves, you read the code path, reproduce the input, and step through it. Agents break that model. The same input can produce different steps on two runs, because the model samples its next action and because tool results change over time. "Reproduce the bug" is not a given; it is something you have to engineer.

So the question shifts from "what does the code do?" to "what did this run actually do?" That is an observability question. Without it, three things fail at once. You cannot debug — a customer says the agent gave a wrong refund and you have no record of why. You cannot control cost — tokens accrue across dozens of model calls and you have no idea which step is expensive. And you cannot satisfy audit — a regulator asks why a decision was made and you can only shrug.

The employee lives in the runtime, and the runtime is where all of this is visible or invisible. Observability is the instrumentation you bake into the control loop so that every plan, execute, observe, and reflect step leaves a durable trace. Get it right and debugging, cost management, and audit all draw from one substrate.

## Core concepts

Observability for agents borrows the vocabulary of distributed tracing, because an agent run *is* a distributed computation: one goal fans out into model calls and tool calls, often across services. The unit of work is the **span**, and spans nest into a **trace**.

| Term | Definition |
| --- | --- |
| Trace | The full record of one agent run, from goal received to final output, as a tree of spans sharing one trace ID. |
| Span | A single timed unit of work — one step, one model call, one tool call — with a start time, duration, status, and attributes. |
| Structured log | A machine-parseable log line (JSON) attached to a span, carrying the reasoning, inputs, and outputs of that moment. |
| Metric | An aggregated numeric signal over many runs — latency, tokens, cost, success rate, step count. |
| Replay | Reconstructing a past run from its trace, optionally re-executing it against recorded or live tools to debug. |
| Production eval | Automated scoring of live runs against quality criteria, as opposed to pre-deployment testing. |
| Cost attribution | Mapping token spend back to a step, tool, tenant, or business action. |
| OpenTelemetry | A vendor-neutral standard for emitting traces, logs, and metrics that most backends can ingest. |

The distinction that trips people up: **observability tells you what happened; evaluation tells you whether it was good.** A trace shows the agent called the refund tool with `amount=500`. An eval decides whether `500` was the correct amount. You need both, and they consume the same data, but they answer different questions.

## Architecture diagram

```mermaid
flowchart TD
    Goal[Goal received] --> Trace[Trace root span]
    Trace --> Plan[Span plan step 1]
    Trace --> Exec[Span execute step 2]
    Trace --> Reflect[Span reflect step 3]
    Plan --> ModelA[Span model call plan]
    Exec --> ModelB[Span model call choose tool]
    Exec --> Tool[Span tool call refund API]
    Reflect --> ModelC[Span model call verify]
    ModelA --> Sink[Telemetry sink]
    ModelB --> Sink
    Tool --> Sink
    ModelC --> Sink
    Sink --> Traces[Trace store]
    Sink --> Metrics[Metrics store]
    Sink --> Evals[Eval scorer]
```

## Deep explanation

### Tracing: a span per meaningful unit

The control loop from the [Runtime Lifecycle](../foundations/runtime-lifecycle.md) gives you natural span boundaries. Open a root span when the agent receives a goal. Open a child span for each iteration of the loop, and within it a span for every model call and every tool call. Each span records duration, status (ok, error, timeout), and attributes — the model name, token counts, the tool name, the arguments. Because spans share a trace ID and reference their parent, the backend reconstructs the tree.

Get the boundaries right and the trace reads like a narrative: goal in, three plan-execute-observe cycles, one tool retry, final answer. The most useful attribute to attach is the model's stated reasoning at each step, so a reviewer sees not just *what* the agent did but the intermediate text that led there. Keep spans coarse enough to stay readable — one span per model call, not one per token.

### Structured logging: reasoning you can query

Free-text logs are useless at agent scale; you will have thousands of runs. Emit JSON instead. Every log event carries the trace ID and span ID so it joins back to the trace, plus fields like `step`, `tool`, `input`, `output`, and `decision`. Now "show me every run where the agent called the refund tool with an amount over 1000" is a query, not a grep across gigabytes of prose.

Two rules matter. First, log the inputs and outputs of every tool call verbatim — this is your ground truth for both debugging and audit. Second, redact secrets and personal data at the logging boundary, not after, so sensitive values never land in the trace store. That redaction discipline is what makes the same logs safe to keep for years.

### Metrics: the aggregate health of the fleet

Traces explain one run; metrics describe millions. Derive them from spans and track at least these:

- **Latency** — end-to-end and per step. Agents are slow because they loop; a p95 spike usually means extra loop iterations, not a slow model.
- **Cost and tokens** — input and output tokens per run, converted to currency. This is your unit economics.
- **Success rate** — the fraction of runs reaching a valid terminal state, using the completion criteria from your loop design.
- **Step count** — steps per run. A rising average signals the agent is thrashing, and the [budget caps](../foundations/runtime-lifecycle.md) from your loop should be firing.

Slice every metric by agent version, tenant, and task type. A cost regression is invisible in the global average and obvious when sliced by version.

### Replay and debugging

Because the trace captures every input and output, you can reconstruct a run without re-running it. Read the trace top to bottom and you see exactly where reasoning went wrong. For deeper debugging, replay re-executes the recorded steps: feed the same prompts back to the model, or replay against recorded tool responses so external systems are not hit twice. This is how you turn a nondeterministic incident into something reproducible — you pin the recorded inputs and vary one thing at a time.

### Evals in production

Pre-deployment evals (related to reflection, in [Guide 06 — Reflection](../guides/06-reflection.md)) test against a fixed dataset. Production evals score live traffic, because real inputs drift away from your test set the moment you ship. Run a scorer over sampled traces — a rubric, a smaller model acting as judge, or a rule that checks the tool arguments — and emit the score as a metric. This catches quality regressions that success rate alone misses: the agent still "succeeds," but its answers are getting worse. Sample rather than score everything; scoring is itself a cost.

### OpenTelemetry for agents

Do not invent a telemetry format. OpenTelemetry already models traces, spans, logs, and metrics, and every major backend ingests it. Represent each model call and tool call as an OTel span, attach token counts and cost as span attributes, and emit your structured logs as span events. The emerging semantic conventions for generative AI give you standard attribute names for model, tokens, and tool calls, so your traces stay portable across vendors. Adopting the standard means your instrumentation outlives whichever backend you pick this year.

## Enterprise perspective

The reason observability earns its budget in the enterprise is that **debuggability and auditability are the same artifact viewed by two audiences.** An engineer opens a trace to find a bug. A compliance officer opens the same trace to prove a decision followed policy. Both need a complete, tamper-evident, per-decision record of what the agent did and why. Build it once for engineering and you have most of your audit trail for free.

This changes retention and access. Debug traces can be sampled and expire in weeks. Audit traces for a regulated decision — a loan denial, a clinical suggestion — must be complete, immutable, and retained for years, with the model version, prompt, and tool outputs frozen alongside the outcome. Decide per task type which regime applies, and tag traces accordingly at emission time.

{% hint style="warning" %}
Do not log raw personal data or secrets into your trace store and plan to scrub it later. Once a value lands in a trace it propagates into backups, indexes, and eval samples, and you will never fully delete it. Redact at the point of emission, before the span leaves the runtime.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Only logging the final answer | It is the visible output and the easy thing to capture | Trace every intermediate step, model call, and tool call — the failure is almost always mid-run. |
| Free-text logs | Copied from ordinary service logging habits | Emit structured JSON with trace and span IDs so runs are queryable. |
| Confusing observability with evaluation | Both consume traces, so they blur together | Keep them separate: traces record what happened, evals score whether it was good. |
| No cost attribution per step | Token cost is reported only as one global number | Record tokens on every model-call span and slice by step, version, and tenant. |
| Sampling audit-critical traces | One retention policy applied to everything | Tag regulated runs at emission and retain them complete and immutable. |
| Redacting after storage | Redaction treated as a cleanup job | Redact secrets and personal data at the emission boundary, before spans persist. |

## Key takeaways

- An agent run is a distributed computation; instrument it as a trace of nested spans, one span per step, model call, and tool call.
- Emit structured JSON logs joined to spans by trace ID so behavior across thousands of runs is queryable, not grep-able.
- Track latency, cost and tokens, success rate, and step count, and slice every metric by version, tenant, and task type.
- Replay turns nondeterministic incidents into reproducible ones by pinning recorded inputs.
- Observability records what happened; evaluation judges whether it was good — run production evals on sampled live traces to catch drift.
- Standardize on OpenTelemetry so instrumentation is portable and outlives any single backend.
- Debuggability and auditability are one artifact for two audiences; build the record once and set retention by task type.

## What's next

With runs fully observable, you are ready to ship the agent into production — see [Guide 09 — Deployment](../guides/09-deployment.md) for rollout strategy, versioning, and safe release.

**Further reading:** [Glossary](../resources/glossary.md) · [Research papers](../resources/research-papers.md)
