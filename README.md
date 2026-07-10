---
description: >-
  Reverse-engineering how enterprise AI employees are designed, deployed, and
  operated.
---

# Introduction

{% hint style="info" %}
**Executive summary.** This documentation explains how autonomous AI systems become
_enterprise AI employees_ — software agents that own work end to end, operate under
governance, and run in production. It separates timeless concepts (planning, memory,
execution, reflection) from framework-specific research, so the ideas outlast any single
library.
{% endhint %}

Most teams meet AI through a chat box. You type, it answers, you copy the result somewhere
useful. That interaction pattern is real work, but it is not an employee. An employee holds
a goal across time, decides what to do next, uses tools, remembers what happened, and is
accountable for outcomes. This site is about the gap between those two things and the
engineering required to cross it.

## What this documentation is

This is engineering documentation, not a product pitch. It describes the architecture,
lifecycle, and operational reality of enterprise AI agents at the level of detail a
staff engineer, founder, or enterprise architect needs to make decisions.

It is organized into six parts:

| Part | What it covers |
| --- | --- |
| **Foundations** | The core concepts — AI employees, the difference between a model and a runtime, enterprise architecture, and the lifecycle every agent moves through. |
| **Guides** | A sequenced path from "why a chatbot isn't an employee" through planning, memory, execution, reflection, governance, observability, and deployment. |
| **Framework Analysis** | Grounded research on how existing agent frameworks — Hermes, LangGraph, OpenAI Agents SDK, CrewAI, OpenHands — solve these problems. |
| **Building an Open Runtime** | The design of an open, self-hostable agent runtime: vision, architecture, decisions, roadmap. |
| **Deployment** | Running agents in production — Docker, Azure, Kubernetes, auth, RBAC, secrets, monitoring, scaling. |
| **Resources** | Glossary, books, research papers, reference architectures, and an FAQ. |

## Who this is for

* **CTOs and founders** deciding whether — and how — to put autonomous agents into their
  business.
* **Engineers** building agent runtimes, tools, and integrations.
* **Enterprise architects** who have to make agents fit security, compliance, and existing
  systems.

You do not need an ML background. You need to think clearly about distributed systems,
state, failure, and control. Agents are a systems problem more than a modeling problem.

## How to read it

If you are new, start at [Start Here](content/start-here.md) — it gives you a reading path
based on your role. If you already know the space, jump straight to
[Foundations](content/foundations/what-is-enterprise-ai.md) or pick a framework in
[Framework Analysis](content/frameworks/README.md).

## Key takeaways

* An AI _employee_ differs from an AI _chatbot_ by owning goals over time, not by being a
  bigger model.
* The hard engineering lives in the **runtime** around the model — planning, memory,
  execution, reflection, and governance.
* Frameworks are implementations of these ideas, not the ideas themselves. Learn the
  concepts first; the frameworks become easy to compare.

## What's next

Continue to [Start Here](content/start-here.md) for a role-based reading path.
