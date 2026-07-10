---
description: >-
  How agents evaluate their own output, retry with feedback, and turn critique
  into quality gates and durable memory in production runtimes.
---

# Guide 06 — Reflection

{% hint style="info" %}
Reflection is the step where an agent checks its own work against the goal before it commits. A model produces an answer; a runtime decides whether that answer is good enough, feeds back what is wrong, and lets the agent try again. This is where output quality stops depending on a single lucky generation and starts depending on a repeatable loop. Done well, reflection is a quality gate with a confidence threshold and an escalation path. Done badly, it burns tokens re-deriving answers that were already correct.
{% endhint %}

## Why this matters

A model returns whatever text its next-token distribution favors. It does not know if that text is right, complete, or safe. In a one-shot system, you ship the first generation and hope. That is fine for a demo and unacceptable for an AI employee that files refunds, edits production config, or answers a customer under your brand.

Reflection is the runtime's answer to "hope." Instead of trusting the first output, the runtime evaluates it — against the original goal, against a rubric, against a schema, against policy — and decides: accept, retry, or escalate. The intelligence to write the answer lives in the model. The discipline to reject a bad answer lives in the runtime. That discipline is what turns a clever text generator into something you can put on a service-level agreement.

The cost is real, though. Every reflection pass is more tokens, more latency, and more chances to talk yourself out of a correct answer. The engineering question is not "should I add reflection" but "where does reflection pay for itself, and where is it waste."

## Core concepts

Reflection is a family of techniques, not a single mechanism. The table separates them so you can reason about each independently.

| Term | Definition |
| --- | --- |
| Reflection | The agent inspects its own output and reasoning, then produces a critique used to improve the next attempt. |
| Self-verification | A cheap deterministic check the runtime runs on output: schema valid, tests pass, numbers add up. No model needed. |
| Critique loop | Generate, critique, revise — repeated until the output passes or a retry budget is exhausted. |
| Retry with feedback | Re-running generation with the previous failure and its critique injected into the prompt, so the model does not repeat the error. |
| LLM as judge | Using a separate model call to score an output against a rubric, returning a verdict and rationale. |
| Guardrail | A hard policy check that can block output regardless of the agent's confidence. A special case of reflection with veto power. |
| Confidence threshold | The score below which the runtime refuses to auto-accept and routes to retry or a human. |
| Escalation | Handing the task to a human or a stronger model when reflection cannot reach the threshold. |

## Architecture diagram

```mermaid
flowchart TD
    Plan[Plan] --> Execute[Execute]
    Execute --> Observe[Observe]
    Observe --> Reflect[Reflect and critique]
    Reflect --> Gate{Meets quality gate}
    Gate -->|Yes| Commit[Commit output]
    Gate -->|No and budget left| Feedback[Attach critique as feedback]
    Feedback --> Plan
    Gate -->|No and budget spent| Escalate[Escalate to human or stronger model]
    Commit --> Memory[Write lesson to memory]
    Escalate --> Memory
```

## Deep explanation

### The reflect step feeds the plan

Reflection is not a bolt-on at the end. It is the closing edge of the control loop. The agent plans, executes a step, observes the result, then reflects on whether the result moves it toward the goal. If not, the critique becomes input to the next plan. This is why reflection and planning are two ends of the same wire: a critique that does not change the next plan is decoration.

The practical form is a feedback object. When output fails a check, you do not just retry — you retry with the failure attached: "Your previous answer returned invalid JSON at field `amount`; it must be a number, not a string." A model given a specific, local critique corrects far more reliably than one told only "try again."

### Self-verification before self-critique

Not every check needs a model. The cheapest, most reliable reflection is deterministic self-verification: does the JSON parse, does the SQL run, do the unit tests pass, does the total match the line items. Run these first. They cost microseconds, never hallucinate, and catch the majority of concrete failures. Reserve model-based critique for the judgments code cannot make — tone, completeness, whether the answer actually addressed the question.

A good runtime layers checks cheapest-first: schema validation, then rule checks, then LLM-as-judge, then human. Each layer only runs if the previous one passed, so you spend expensive judgment only on output that already cleared the cheap gates.

### LLM as judge

When correctness is subjective, use a separate model call to score the output. Give the judge the original goal, the output, and an explicit rubric with a bounded scale. Ask for a score and a rationale — the rationale is what you log and what feeds the retry. Keep the judge's prompt separate from the generator's; a model grading its own reasoning in the same context tends to rate itself generously.

Two failure modes to design against. First, judges drift: the same output scored twice can get different verdicts, so calibrate the judge against a labeled set before trusting it as a gate. Second, judges are gameable: a generator that learns the rubric can produce output that scores well and reads badly. Spot-check judge decisions against human labels on a sample, always.

### Guardrails as reflection with veto power

A guardrail is reflection where the answer is binary and the stakes are policy. Does this output leak a secret, contain disallowed content, exceed a spend limit, touch a system outside scope. Unlike a quality critique, a guardrail does not negotiate — it blocks. Model guardrails as their own gate in the loop, evaluated independently of the quality score, because an output can be high quality and still non-compliant. The employee that writes a beautiful, confident, unauthorized wire transfer passed quality and failed governance.

### When reflection helps and when it wastes tokens

Reflection pays off when verification is cheaper than generation and errors are expensive: code that must compile, extractions that must match a schema, answers that carry legal or financial weight. It also pays when the task decomposes into checkable sub-claims.

Reflection wastes tokens when the first output is almost always right, when there is no objective signal to critique against, or when the critique is as unreliable as the generation. Running three critique passes on a greeting message is pure cost. A useful heuristic: measure the accept rate of your first generation. If it is already above your threshold, reflection is buying little; spend the budget elsewhere. Cap retries hard — two or three passes — because critique loops can oscillate, "fixing" a correct answer into a wrong one.

### Evaluation harnesses

Reflection inside a single run improves one output. An evaluation harness improves the whole system. It is an offline suite: a set of tasks with known-good outcomes, run against your agent on every change, scoring pass rate, cost, and latency. The judge you use in production for online reflection is often the same scorer you use offline in the harness. Without a harness you cannot tell whether a prompt change made the agent better or just different, and you cannot set a confidence threshold with evidence behind it.

### Converting reflection into memory

The most valuable output of a reflection is not the corrected answer — it is the lesson. When an agent discovers that an API rejects dates without a timezone, that fact should not evaporate at the end of the run. Write it to memory so the next run starts already knowing it. This is how an AI employee accrues competence over time rather than relearning the same mistake daily. Reflection is where memory earns its entries: a critique that recurs across runs is a candidate for a durable note, and eventually for a change to the system prompt or a new deterministic guardrail.

## Enterprise perspective

For a production AI employee, reflection is your quality control department. It is where you set the standard the output must meet, measure each output against it, and route the failures. Three levers matter: the quality gate (what passes), the confidence threshold (how sure you must be to auto-accept), and the escalation path (where uncertain work goes).

Set thresholds per action, not per agent. Drafting an internal summary can auto-accept at a low bar. Issuing a refund or modifying infrastructure should demand a high score and, below it, a human. The confidence threshold is a business decision about acceptable error rates, and it belongs in configuration you can audit and change without redeploying.

Log every reflection: the output, the score, the rationale, the decision. That log is your evidence when someone asks why the agent did what it did, and your dataset when you want to raise the bar.

{% hint style="warning" %}
An LLM-as-judge is not a safety control. It is a probabilistic scorer that can be wrong, biased toward its own style, and manipulated by the output it grades. Never let a judge be the only thing standing between an agent and an irreversible action. Back high-stakes gates with deterministic checks and a human escalation path.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Reflecting on everything | Teams add a critique pass globally for safety | Gate reflection by action stakes; skip it where first-pass accept rate is already high |
| Vague retry prompts | Runtime retries with "try again" and no specifics | Attach the exact failure and a local critique to the next attempt |
| Judge grades in generator's context | One prompt does both generation and scoring | Use a separate judge call with its own rubric and clean context |
| Unbounded critique loops | No retry cap, agent keeps revising | Cap retries at two or three, then escalate |
| Treating the judge as ground truth | Convenient single score to gate on | Calibrate against human labels and back it with deterministic checks |
| Losing the lesson | Critique fixes the run and is discarded | Write recurring critiques to memory so future runs start smarter |

## Key takeaways

- Reflection is the runtime deciding whether the model's output is good enough, then retrying with feedback or escalating.
- Layer checks cheapest-first: deterministic self-verification, then rules, then LLM-as-judge, then human.
- A critique that does not change the next plan is wasted; feed specific, local failures back into generation.
- LLM-as-judge is a scorer, not a safety control — calibrate it and never let it be the sole gate on irreversible actions.
- Set confidence thresholds and escalation per action, and log every decision for audit.
- Turn recurring critiques into durable memory so the employee stops repeating mistakes.

## What's next

With planning, execution, and reflection in place, the next question is who is allowed to do what, and how you prove it — continue to [Enterprise Governance](../guides/07-enterprise-governance.md).

**Further reading:** [Glossary](../resources/glossary.md), [Research papers](../resources/research-papers.md)
