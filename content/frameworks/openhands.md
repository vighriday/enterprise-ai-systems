---
description: >-
  OpenHands runs autonomous software-engineering agents inside sandboxed runtimes, driven by a typed event stream of Actions and Observations.
---

# OpenHands

{% hint style="info" %}
OpenHands (formerly OpenDevin) is an open-source platform for autonomous software-engineering agents that write, run, and debug code inside sandboxed runtimes. Its core abstraction is an agent as a function from event history to the next event, run in a loop over a typed stream of Actions and Observations. The flagship CodeActAgent expresses actions as executable code rather than bespoke JSON tools, and reaches roughly 72% on SWE-bench Verified with a strong model. The platform is Beta and mid-migration from its V0 monorepo architecture to a V1 Software Agent SDK.
{% endhint %}

## Why this matters

Most agent frameworks are general-purpose orchestration layers. OpenHands is opinionated in a different direction: it is built for one job — software engineering — and every abstraction reflects that. The agent edits files, runs shell and Python commands, browses documentation, runs tests, and opens pull requests from a natural-language issue. Because that work is dangerous when it touches a host, the platform puts a sandboxed runtime and an explicit safety layer at the center rather than bolting them on afterward.

For an enterprise, this focus is the point. If you want an AI employee that closes bug tickets or implements features under review, OpenHands maps cleanly onto that: the intelligence is in the model, but the employee — the sandbox, the event log, the confirmation policy — is in the runtime. It also serves as a research and benchmarking harness, so teams can swap agent implementations and measure them against SWE-bench without rebuilding the surrounding machinery.

## Core concepts

An agent in OpenHands is a function from event history to the next event, executed in a loop. Every interaction is either an **Action** (something the agent decided to do) or an **Observation** (the result of that action). Both are typed Pydantic models flowing through a central event stream. The **CodeAct** paradigm expresses actions as executable bash, Python, or browser-DSL code instead of many narrow JSON tools. Execution happens in a **sandboxed runtime**, never in the agent process itself.

| Term | Definition |
|------|------------|
| Action / Observation | Typed events: what the agent decided to do, and the result it observed. |
| Event stream / EventLog | Append-only chronological record of Actions and Observations; the agent's state. |
| CodeActAgent | Flagship agent that emits executable code as its actions (the CodeAct paradigm). |
| AgentController | V0 orchestrator that runs the observe-think-act loop. |
| ConversationState | V1 event-sourced state: mutable metadata plus an immutable EventLog. |
| Runtime / Workspace | Sandboxed environment (Docker, local, or remote) where actions execute. |
| SecurityAnalyzer | Rates each tool call LOW / MEDIUM / HIGH / UNKNOWN. |
| ConfirmationPolicy | Decides when a human must approve an action before it runs. |

## Architecture diagram

```mermaid
flowchart TD
    User[User task] --> Controller[Agent controller loop]
    Controller --> Agent[CodeActAgent proposes action]
    Agent --> Analyzer[Security analyzer rates risk]
    Analyzer --> Policy[Confirmation policy]
    Policy -->|Confirm required| Wait[Waiting for human approval]
    Wait --> Runtime
    Policy -->|Auto approve| Runtime[Sandboxed runtime executes]
    Runtime --> Obs[Observation event]
    Obs --> Stream[Event stream / EventLog]
    Stream --> Controller
    Runtime --> Bash[Bash shell]
    Runtime --> Jupyter[Jupyter server]
    Runtime --> Browser[Playwright browser]
```

## Deep explanation

### What it is

OpenHands began as the research project OpenDevin and is maintained by All Hands AI, founded in 2024 by the OpenDevin/OpenHands core maintainers. It ships in several forms: a self-hostable stack, a managed OpenHands Cloud SaaS, an Enterprise offering, and a Software Agent SDK. The CodeActAgent reaches roughly 72% on SWE-bench Verified with a strong model, among the top scores for open-source agent frameworks, and the CodeAct approach is published (ICLR 2025 paper).

### Runtime model

The core abstraction is that an agent is a function from event history to the next event, run in a loop. In the V0 architecture the pieces are the AgentController, which orchestrates the loop; an Agent from the agenthub (such as CodeActAgent) implementing `step(state) -> action`; the EventStream pub/sub bus; and a Docker Runtime that turns actions into observations. The V1 Software Agent SDK reframes this as event-sourced ConversationState plus an immutable, stateless Agent processor: the LLM proposes tool calls, the system validates them, executes via a ToolExecutor, emits Observation events, and updates state — with pause and resume available at any step. This is the framework's answer to the plan / execute / observe / reflect loop of the shared mental model.

### Planning and control flow

Planning is emergent from the observe-think-act loop rather than a fixed planner. Each step, the LLM decides the next Action given the full event history, executes it, observes the result, and iterates until a terminal action. Multi-step decomposition comes from delegation: a generalist agent hands subtasks to specialized agents, for example delegating web navigation to a BrowsingAgent. This is the framework's answer to planning — planning is the loop, not a separate module.

### Memory

State is the event history itself. V0 uses an EventStream: a chronological, append-only collection of past Actions and Observations that constitutes the agent's State, re-serialized into LLM context each step. V1 makes this explicit event sourcing — ConversationState holds mutable metadata plus an append-only EventLog of immutable, type-safe events, enabling deterministic replay, incremental persistence, and pause/resume/recovery. Context-window pressure is handled by Condensers that summarize events rather than a separate long-term vector store. A SecretRegistry provides late-bound, auto-masked per-conversation credentials. This is the framework's answer to memory — the log is the memory.

### Execution and tools

Actions execute in a sandboxed runtime, not in the agent process. In V0, the Docker Runtime builds a runtime image and launches a container running an Action Execution Server that exposes a REST API; the backend sends Actions and receives Observations. Inside the sandbox are a bash shell, a Jupyter/IPython server, and a Playwright-driven Chromium browser. An AgentSkills library adds Python utilities auto-imported into IPython, such as `edit_file`, `scroll`, and `parse_pdf`. In V1, Tools follow an Action -> ToolExecutor -> Observation pattern, and a ToolDefinition unifies custom and MCP tools. Workspaces abstract where code runs: LocalWorkspace, DockerWorkspace, and RemoteWorkspace/APIRemoteWorkspace. This is the framework's answer to execution.

### Governance and observability

Safety decouples policy from execution. The SDK pairs a SecurityAnalyzer, which rates each tool call LOW / MEDIUM / HIGH / UNKNOWN, with a ConfirmationPolicy (AlwaysConfirm, NeverConfirm, ConfirmRisky). Analyzers include an LLMSecurityAnalyzer plus deterministic options: a PatternSecurityAnalyzer (regex), a PolicyRailSecurityAnalyzer (rules), and an EnsembleSecurityAnalyzer. When a policy triggers, the conversation enters WAITING_FOR_CONFIRMATION and the application surfaces pending actions to approve or reject with feedback — the human-in-the-loop path. Observability comes from the event-sourced design: every step emits structured events via callbacks for real-time streaming over WebSocket, incremental debugging, and deterministic replay. Secrets are auto-masked. The platform is model-agnostic through a LiteLLM-backed abstraction spanning 100+ providers. This is the framework's answer to reflection and governance.

## Enterprise perspective

OpenHands fits enterprises that treat coding agents as reviewable workers rather than autonomous black boxes. The SecurityAnalyzer plus ConfirmationPolicy design gives a concrete answer to "who approved this action," and the event-sourced log gives auditors a deterministic replay of everything the agent did. Sandboxing means arbitrary generated code runs without touching the host. The licensing is largely MIT, though the enterprise directory carries separate commercial terms, so review the boundary before shipping.

The main caveat is maturity of the API surface, not of the ecosystem.

{% hint style="warning" %}
OpenHands is Beta and actively migrating: code is being split out of the monorepo into a V1 Software Agent SDK (packages openhands-sdk, openhands-tools, openhands-agent-server, openhands-workspace). Some documented V0 abstractions are being superseded by SDK equivalents. Pin versions, and expect the V0 and V1 vocabularies to coexist in docs during the transition. Teams needing a frozen, stable API surface should wait for V1 to settle.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
|---------|----------------|-----|
| Running the agent without a sandbox | Skipping Docker to reduce setup friction | Keep execution in a Docker or remote workspace; never grant host access. |
| Setting ConfirmationPolicy to NeverConfirm in production | Confirmations feel slow during demos | Use ConfirmRisky with a SecurityAnalyzer so HIGH-risk actions still pause. |
| Mixing V0 and V1 abstractions | Docs and blog posts predate the migration | Choose one target — V0 monorepo or V1 SDK — and follow its docs consistently. |
| Expecting it to handle non-coding workflows | The event loop looks general-purpose | Reserve OpenHands for software tasks; its skills and runtime are tuned for engineering. |
| Ignoring context growth on long tasks | The event log is re-serialized each step | Configure Condensers to summarize history and control token cost. |

## Key takeaways

- OpenHands is a software-engineering-first platform: agents edit files, run commands, browse, and open PRs inside a sandbox.
- The unit of state and control is a typed event stream of Actions and Observations; the agent is a function over that history.
- CodeAct expresses actions as executable code rather than many bespoke JSON tools, and CodeActAgent scores roughly 72% on SWE-bench Verified.
- Governance is explicit: a SecurityAnalyzer rates each tool call and a ConfirmationPolicy decides when a human must approve.
- Event sourcing gives deterministic replay, pause/resume, and real-time streaming — the observability an AI employee needs.
- It is Beta and mid V0-to-V1 migration; pin versions and expect both vocabularies in the docs.

## What's next

Having examined a software-engineering-first framework, we leave Framework Analysis and turn to synthesis in [Building an Open Runtime](../open-runtime/vision.md), where the runtime patterns seen across these frameworks become a design.

**Further reading:**

- https://docs.openhands.dev/
- https://docs.openhands.dev/openhands/usage/architecture/runtime
- https://github.com/All-Hands-AI/OpenHands
- https://arxiv.org/html/2407.16741v3
- https://docs.openhands.dev/sdk/guides/security
