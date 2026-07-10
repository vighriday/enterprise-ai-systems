---
description: >-
  How an agent runtime turns a goal into work through a plan, execute, observe,
  reflect loop bounded by budgets, retries, and human escalation.
---

# Runtime Lifecycle

{% hint style="info" %}
An AI employee does not run once. It runs a loop. The model produces one step of thought at a time; the runtime decides what happens between steps: which tool fires, what gets written to memory, whether the goal is met, and when to stop. This page describes the two nested cycles that make up that loop, the inner **plan -> execute -> observe -> reflect** cycle and the outer **intake -> completion or replan -> termination** lifecycle, and the state, budgets, and termination rules that keep both bounded. Every Guide on this site expands one part of this backbone.
{% endhint %}

## Why this matters

A model call is a single transaction: text in, text out. That transaction has no notion of "the task is not done yet." It cannot retry, remember what it already tried, or decide to ask a human. Those behaviors belong to the runtime that wraps the model in a loop.

If you skip the loop, you get a chatbot: one prompt, one reply, done. If you build the loop badly, you get an agent that spins forever, burns your token budget on a task it will never finish, or silently returns a wrong answer with total confidence. The lifecycle is where reliability is won or lost. Getting it right is the difference between a demo and something you let touch a production database.

Treat this as a distributed-state problem, not a modeling problem. You are managing state transitions, budgets, timeouts, and failure handling around a component (the model) that is stateless and occasionally wrong.

## Core concepts

The lifecycle has an **inner loop** that advances one step and an **outer lifecycle** that governs the whole run. State carries across both. Budgets and termination conditions decide when either stops.

| Term | Definition |
| --- | --- |
| Step | One iteration of the inner loop: the runtime asks the model what to do next, then acts on the answer. |
| Run | One full lifecycle for a single task, from intake to termination. A run contains many steps. |
| Working state | The scratchpad for the current run: the goal, the plan, tool results, and errors so far. Discarded when the run ends. |
| Step budget | A hard cap on how many inner-loop iterations a run may take before it is forced to stop. |
| Termination condition | Any rule that ends a run: goal met, budget exhausted, fatal error, or human escalation. |
| Reflection | A step where the model evaluates progress instead of taking an external action, then decides to continue, replan, finish, or escalate. |
| Escalation | Handing an unfinished run to a human with enough context to take over. |

## Architecture diagram

```mermaid
stateDiagram-v2
    [*] --> Intake
    Intake --> Planning
    Planning --> Execute
    Execute --> Observe
    Observe --> Reflect
    Reflect --> Execute: continue
    Reflect --> Planning: replan
    Reflect --> Complete: goal met
    Reflect --> Escalate: blocked or over budget
    Execute --> Retry: tool failed
    Retry --> Execute: attempts left
    Retry --> Escalate: attempts exhausted
    Complete --> [*]
    Escalate --> [*]
```

## Deep explanation

### The inner loop: plan, execute, observe, reflect

The inner loop is the heartbeat of an agent. Each pass through it is one step.

**Plan.** The runtime gives the model the goal, the working state, and the list of available tools, then asks a narrow question: what is the single next action? The model answers with a structured intent, usually a tool call with arguments, or a claim that it is finished. The model is not choosing the whole route here; it is choosing the next move given what it knows now.

**Execute.** The runtime, not the model, performs the action. It validates the arguments, checks permissions, and calls the tool: a database query, an HTTP request, a file write. This separation matters. The model proposes; the runtime disposes. Governance lives on this boundary, because this is the only place where intent becomes a real-world effect.

**Observe.** The tool returns a result, an error, a timeout, or nothing. The runtime captures that outcome and writes it into working state so the next planning step can see it. Observation is where the loop closes the gap between what the model expected and what actually happened.

**Reflect.** Before looping again, the model reads the updated state and judges progress. Is the goal met? Did the last action move things forward or sideways? Should it continue on the current plan, throw out the plan and make a new one, finish, or give up and escalate? Reflection is what separates an agent from a script. A script always runs the next line; an agent can decide the next line is wrong.

Not every step includes an explicit reflect call, because reflection costs a model call. A common pattern is to reflect every N steps, or only after an error, or only when a plan step completes. The trade-off is cost versus drift: reflect too little and the agent chases a stale plan; reflect too much and you pay for deliberation that changes nothing.

### The outer lifecycle: intake to termination

The inner loop runs inside a larger arc that begins before the first step and ends after the last.

**Task intake.** A run starts when work arrives: a ticket, a webhook, a message, a scheduled trigger. The runtime normalizes it into a goal and initializes working state. Intake is also where you attach identity and scope, who this run acts on behalf of and what it is allowed to touch.

**Planning.** The first planning step converts the goal into an approach. Some runtimes produce an explicit multi-step plan up front; others plan one step at a time and let reflection reshape the route. Both are valid. Up-front plans read better in logs; step-by-step plans adapt better to surprises.

**Tool execution and observation.** These are the inner loop running repeatedly. Most of a run's wall-clock time and cost lives here, because tools are slower than model calls and results feed the next decision.

**Memory update.** Working state changes every step, but durable memory updates are deliberate. When a run learns something that outlives it, a customer preference, a resolved ticket, a corrected fact, the runtime writes it to long-term memory so future runs start smarter. Confusing working state with durable memory is a frequent design error; the former is scratch, the latter is a commitment.

**Reflection and the branch.** After enough progress, reflection reaches a decision point: complete the run, replan because the current approach stalled, or escalate because the agent is blocked. This branch is the whole point of the lifecycle. It is where the agent decides whether it is done.

**Completion or replan.** Completion means the goal is met and verified, and the runtime emits the result plus a trace of how it got there. Replan means looping back to planning with everything learned so far. A healthy runtime caps replans; a task that has been replanned five times is usually a task that needs a human.

**Termination.** Every run ends, and the reason is recorded. Clean termination emits results, releases resources, and flushes logs. Termination is not an afterthought. An agent with no forced ending is an agent that can run up an unbounded bill.

### State, budgets, and termination conditions

**State.** Working state is the run's memory of itself: goal, current plan, step history, tool outputs, and accumulated errors. It is what you feed the model each step so it does not repeat itself. Keep it bounded; state that grows without limit eventually overflows the model's context window and degrades every decision.

**Step budgets.** A step budget is a hard integer cap on inner-loop iterations. It exists because a model can loop convincingly without converging, calling the same tool with slight variations, sure it is close. The budget is your circuit breaker. Set it per task class, not globally: a refund lookup and a multi-system migration do not deserve the same ceiling. Pair the step budget with a token budget and a wall-clock timeout, because a run can blow through any one of the three.

**Termination conditions.** A run must end when at least one condition is true:

- **Goal met.** Reflection confirms the objective is satisfied, ideally against an explicit success check rather than the model's word alone.
- **Budget exhausted.** Steps, tokens, or time hit their cap. The run stops and reports partial progress.
- **Fatal error.** An unrecoverable failure, a revoked credential, a missing permission, a hard dependency down.
- **Escalation.** The agent judges it cannot finish and hands off.

Design the loop so it cannot continue when none of these is progressing. The dangerous state is a run that is neither succeeding nor terminating.

### Failure, retry, and escalation

Tools fail. That is normal, and the runtime must treat failure as data, not as a crash.

On a failed action, the runtime distinguishes transient failures (a timeout, a rate limit, a 503) from permanent ones (a 404, a validation error, a denied permission). Transient failures get a bounded retry, ideally with backoff. Permanent failures do not; retrying a 404 just wastes budget. Each retry decrements the step budget so a flapping tool cannot loop forever.

When retries are exhausted, or the agent reflects that it is blocked, it escalates. Good escalation is not just stopping. It packages the goal, what was tried, the last error, and the working state, then routes to a human who can take over without reconstructing the run from scratch. Escalation is a feature of a trustworthy AI employee, not an admission of failure. The failure mode to fear is the opposite: an agent that fabricates a confident answer rather than admitting it is stuck.

## Enterprise perspective

The lifecycle is where your controls attach. Step and token budgets are cost controls. The execute boundary is your permission and audit point. Termination conditions are your safety guarantee that no run outlives its usefulness. Escalation is your fallback to human judgment. When an auditor asks "what did this agent do and why did it stop," the answer is a trace of the lifecycle: every step, every tool call, every reflection, and the termination reason.

Instrument all of it. A run that completes without a trace is a run you cannot defend. Emit a structured record per step and a summary per run, and keep it queryable.

{% hint style="warning" %}
An agent with no step budget, no timeout, and no escalation path is not an employee, it is an unbounded loop with your credentials and your cloud bill. Set all three limits before the first production run, not after the first runaway.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| No step budget | The demo finished in three steps, so nobody set a cap | Set a per-task-class step budget plus token and time limits before launch |
| Letting the model both act and finish itself | It is easier to trust the model's word than to write a success check | Verify completion against an explicit condition, not the model's claim |
| Retrying permanent errors | The retry logic does not classify failures | Distinguish transient from permanent; only retry transient, with backoff |
| Working state grows unbounded | Every step appends and nothing is trimmed | Bound state; summarize or drop old steps before context overflows |
| No escalation path | The happy path was built first and the blocked path never got built | Route exhausted or blocked runs to a human with full run context |
| Reflecting on every step | Fear of drift leads to over-checking | Reflect on a cadence or on events, not every iteration, and measure the cost |

## Key takeaways

- An agent runs a loop, not a single call; the runtime supplies the loop the stateless model cannot.
- The inner loop is plan, execute, observe, reflect; the runtime executes actions, the model only proposes them.
- The outer lifecycle runs from intake through completion, replan, or escalation to termination, with memory updated deliberately along the way.
- Every run needs a step budget, a token budget, and a timeout; a run that is neither progressing nor terminating is the state to prevent.
- Classify failures before retrying, cap retries against the budget, and escalate with full context instead of fabricating an answer.
- The lifecycle is where cost, safety, and audit controls attach, so instrument every step and record every termination reason.

## What's next

Now that you have the backbone, see why a raw chat model has none of it in [Why ChatGPT Isn't an AI Employee](../guides/01-why-chatgpt-isnt-an-ai-employee.md), the first Guide that expands this lifecycle into practice.

**Further reading:** [Glossary](../resources/glossary.md) for precise definitions of run, step, and working state, and [Research papers](../resources/research-papers.md) for the reasoning-and-acting loop this model is built on.
