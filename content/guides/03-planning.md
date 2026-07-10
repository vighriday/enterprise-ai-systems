---
description: >-
  How agents decide what to do next, from reactive loops to deliberate plans,
  and why enterprise runtimes treat plans as auditable, approvable artifacts.
---

# Guide 03 — Planning

{% hint style="info" %}
Planning is how an agent turns a goal into a sequence of actions. A model does not plan on its own; the runtime asks it to. This page covers the two dominant strategies (reactive and deliberative), how tasks get decomposed into subtask graphs, how agents recover when a step fails, and why enterprise systems store plans as first-class records that a human can inspect and approve before execution.
{% endhint %}

## Why this matters

Every non-trivial responsibility you give an AI employee spans multiple steps. Closing a support ticket means reading it, checking an order system, drafting a reply, and maybe issuing a refund. The model produces text for each of those steps, but something has to decide the order, notice when a step fails, and stop when the work is done. That something is the planning layer of the runtime.

Get planning wrong and the agent loops forever, skips a required check, or takes an irreversible action before anyone can review it. Get it right and you have a system whose intended path is written down before it runs, checked against policy, and comparable against what actually happened. For a CTO, planning is where an agent stops being a chat toy and starts being an accountable worker. The plan is the closest thing you have to a work order.

## Core concepts

Planning strategies fall along a spectrum from acting one step at a time to committing to a full plan before touching anything. Most production runtimes sit somewhere in between and switch modes depending on the task.

| Term | Definition |
| --- | --- |
| Reactive planning | The agent chooses only the next action, executes it, observes the result, then chooses again. No plan beyond the immediate step. |
| Deliberative planning | The agent produces a multi-step plan up front, then executes against it. |
| ReAct | A loop that interleaves reasoning and acting: think, act, observe, repeat. The canonical reactive pattern. |
| Plan-and-execute | The agent writes a complete plan first, then a separate phase runs each step. The canonical deliberative pattern. |
| Task decomposition | Breaking a goal into smaller subtasks, often recursively, until each is directly executable. |
| Subtask graph | The dependency structure over subtasks. A tree when subtasks are independent branches, a graph when they share dependencies. |
| Replanning | Revising the plan mid-execution because a step failed or the world changed. |
| Step budget | A hard cap on how many actions the agent may take before the runtime forces a stop. |

## Architecture diagram

The diagram below shows a goal decomposed into a subtask graph, where some subtasks depend on the output of others.

```mermaid
flowchart TD
    G[Goal Resolve refund request] --> A[Verify order exists]
    G --> B[Check refund eligibility]
    A --> C[Fetch payment record]
    B --> C
    C --> D[Issue refund via payments tool]
    D --> E[Notify customer]
    B --> F[Draft denial if ineligible]
    F --> E
    E --> H[Close ticket]
```

## Deep explanation

### Reactive planning and ReAct

In reactive planning the agent never commits to a future. It looks at the current state, decides the single best next action, takes it, and reads the result. The best-known form is ReAct, which alternates a reasoning turn ("the order id is missing, I should ask the order system") with an action turn (a tool call), then feeds the observation back into the next reasoning turn.

Reactive planning is well suited to tasks where the path cannot be known in advance because each step reveals new information. Debugging, exploratory research, and most customer conversations fit this shape. The cost is that the agent can wander. Without a plan to check against, it may repeat work, chase dead ends, or fail to notice it is going in circles. Step budgets and loop detection exist mostly to contain reactive agents.

### Deliberative planning and plan-and-execute

Deliberative planning flips the order. The agent first produces a full plan, a numbered list of steps, then a separate execution phase carries them out. Plan-and-execute names this split explicitly: a planner model writes the steps, and an executor runs them, often calling back to a smaller model or direct tool invocations per step.

The advantage is legibility. The plan exists as an object before any action happens, so you can read it, validate it against policy, estimate its cost, and gate it behind approval. The disadvantage is brittleness. A plan written against assumptions about the world breaks the moment those assumptions are wrong, which is why deliberative systems always pair with replanning.

### Task decomposition and subtask graphs

Decomposition is the mechanism underneath both strategies. A goal like "resolve this refund request" is too coarse to execute, so the runtime asks the model to break it into subtasks: verify the order, check eligibility, fetch the payment record, issue the refund, notify the customer. Decomposition is often recursive; "verify the order" may itself split into "look up order id" and "confirm it belongs to this customer."

The subtasks are rarely a flat list. They form a dependency structure. When branches are independent you get a tree. When subtasks share a common dependency, such as two steps both needing the payment record, you get a graph. Representing this structure explicitly lets the runtime run independent branches in parallel, know which steps to skip when a branch becomes irrelevant, and identify exactly which subtask failed.

### Replanning on failure

Real execution deviates from any plan. A tool returns an error, an assumption proves false, or a result contradicts an earlier step. Replanning is the runtime's response: it hands the current state and the failure back to the planner and asks for a revised plan from where it stands.

Good replanning is scoped. You do not usually throw away the whole plan; you revise the affected subtree and keep completed work. The runtime needs to distinguish a transient failure worth retrying (a timeout) from a structural one that invalidates the plan (the order does not exist). That distinction usually lives in tool error semantics and retry policy, not in the model.

### Step budgets and when to plan versus act

Every agent needs a hard stop. A step budget caps the number of actions before the runtime halts and escalates, regardless of whether the goal is met. Budgets protect you from infinite loops, runaway cost, and agents that mistake motion for progress. Treat the budget as a safety limit, not a target.

The deeper question is when to plan at all. Upfront planning pays off when steps are expensive or irreversible, when the path is knowable, and when a human must approve before execution. Incremental reactive acting pays off when the environment is unpredictable, steps are cheap and reversible, and speed matters more than a written path. Many runtimes blend the two: a coarse upfront plan for the shape of the work, reactive execution within each step, and replanning at the boundaries.

## Enterprise perspective

In an enterprise runtime the plan is not a throwaway intermediate. It is an artifact you store, version, and reason about. Because the plan exists before execution, you can insert a human approval gate between planning and action: the agent proposes, a person reviews the proposed steps, and only then does execution begin. This is the single most effective control for high-stakes work, because it moves human judgment to the point where it matters most, before anything happens rather than after.

Auditable plans also change incident response. When an agent does something wrong, you compare the stored plan against the observed action log and see exactly where reality diverged from intent. That comparison is far more useful than reading raw model output after the fact.

{% hint style="warning" %}
Do not let the executor silently deviate from an approved plan. If replanning changes the steps a human signed off on, the new plan needs its own approval or a clearly defined auto-approval boundary. An approval gate that the agent can route around is not a control.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| No step budget | Reactive loops feel like they will terminate on their own | Set a hard action cap that escalates to a human on breach |
| Planning everything upfront in a changing world | Deliberative plans look tidy and reviewable | Plan coarsely, act reactively inside steps, replan at boundaries |
| Treating the plan as disposable | Teams focus on the final answer, not the path | Store the plan as a versioned artifact tied to the run log |
| Replanning from scratch on any failure | Simpler to regenerate than to patch | Scope replanning to the failed subtree and keep completed work |
| Approval gate the agent can bypass | Replanning generates new steps after sign-off | Require re-approval or a defined auto-approval boundary for changed plans |
| Flat task lists that hide dependencies | A numbered list is easy to prompt for | Represent subtasks as a graph so parallelism and failures are explicit |

## Key takeaways

- Planning is a runtime function, not a model capability. The runtime decides how much to plan and enforces the limits.
- Reactive planning (ReAct) chooses one step at a time and suits unpredictable work; deliberative planning (plan-and-execute) commits to a plan up front and suits knowable, high-stakes work.
- Decomposition turns a goal into a subtask graph; the dependency structure is what lets you parallelize, skip, and pinpoint failures.
- Replanning should be scoped to the affected subtree, and it must distinguish transient failures from structural ones.
- Step budgets are a safety stop, not a performance target.
- In production the plan is an auditable, approvable artifact; a human approval gate between planning and execution is your strongest control for irreversible actions.

## What's next

Planning decides what to do, but an agent that cannot remember what it already did will replan the same work forever, which is why the next page, [Guide 04 — Memory](../guides/04-memory.md), covers how runtimes give agents state that persists across steps and sessions.

**Further reading:** [Glossary](../resources/glossary.md), [Research papers](../resources/research-papers.md)
