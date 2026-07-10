---
description: >-
  How the open-runtime repository is organized as a monorepo, what each package owns, and how to run it locally and contribute.
---

# GitHub Repository

{% hint style="info" %}
The open-runtime repository is the source of truth for the runtime that turns a stateless model into an AI employee. It is a monorepo with five packages: `core` (the control loop), `tools` (capability adapters), `memory` (state and retrieval), `gateway` (the network boundary), and `cli` (the operator interface). This page describes the layout, the dependency graph between packages, and the workflow for running it locally and submitting changes. Replace the placeholder repository URL with your own fork or origin.
{% endhint %}

## Why this matters

The runtime is the part of the system you own. The model is a dependency you call; the runtime is code you write, test, deploy, and audit. Where that code lives, how it is structured, and how contributors change it safely determine whether your AI employee is maintainable or a pile of scripts.

A monorepo keeps the control loop, the tools it calls, the memory it reads, and the boundary it sits behind in one versioned tree. That means one commit can change a tool contract and the code that consumes it together, and one test run can catch the break. For a system where a bad tool call has business consequences, that atomicity is worth the coordination cost.

## Core concepts

You read this repository as a set of packages with a strict dependency direction: everything depends on `core`, `core` depends on nothing internal. The `gateway` and `cli` are the two entry points; the rest are libraries.

| Term | Definition |
| --- | --- |
| Monorepo | A single repository holding multiple independently buildable packages under one version history. |
| Package | A unit with its own manifest, tests, and public interface, published or consumed internally via a workspace. |
| Workspace | The tooling (npm, pnpm, or uv workspaces) that links local packages so they resolve without publishing. |
| `core` | The plan, execute, observe, reflect control loop plus the model client and typed interfaces. |
| `tools` | Adapters that expose external capabilities to the loop under a common tool schema. |
| `memory` | Short-term context assembly and long-term storage/retrieval behind one interface. |
| `gateway` | The HTTP boundary: authentication, request validation, rate limits, and observability. |
| `cli` | The operator surface for running, inspecting, and replaying agent sessions locally. |

## Architecture diagram

```mermaid
flowchart TD
    CLI[cli entry point] --> CORE[core control loop]
    GATEWAY[gateway HTTP boundary] --> CORE
    CORE --> TOOLS[tools adapters]
    CORE --> MEMORY[memory state and retrieval]
    TOOLS --> CORE
    MEMORY --> CORE
    CORE --> MODEL[model client]
```

## Deep explanation

### Directory layout

The tree is flat under `packages/`, with shared configuration and CI hoisted to the root.

```text
open-runtime/
  packages/
    core/          # control loop, model client, typed interfaces
      src/
      tests/
      package.json
    tools/         # capability adapters, tool registry, schemas
      src/
      tests/
      package.json
    memory/        # context window assembly, vector and record stores
      src/
      tests/
      package.json
    gateway/       # HTTP server, auth, validation, rate limiting
      src/
      tests/
      package.json
    cli/           # local operator commands, session replay
      src/
      tests/
      package.json
  examples/        # runnable reference agents
  docs/            # this GitBook source
  .github/
    workflows/     # CI pipelines
  package.json     # workspace root
  README.md
  LICENSE
```

### What each package owns

`core` holds the loop and the interfaces every other package implements or calls. It defines the `Tool`, `MemoryStore`, and `ModelClient` types. It has no internal dependencies, so you can unit-test the loop with fakes.

`tools` implements the `Tool` interface for concrete capabilities (search, HTTP, database reads, ticket systems). Each adapter declares a JSON schema for its inputs so the model receives a typed contract. `tools` depends on `core` only for the interface.

`memory` implements `MemoryStore`: assembling the working context sent to the model, and reading and writing long-term records. Swapping a vector store or a database is a change confined to this package.

`gateway` is the production entry point. It authenticates callers (OAuth/OIDC), validates requests, applies rate limits, and emits traces and metrics before handing work to `core`.

`cli` is the local entry point. You use it to run an agent against a task, inspect each loop iteration, and replay a recorded session for debugging.

### Running locally

Clone the repository, install workspace dependencies once from the root, and provide a model API key through an environment variable — never a committed file.

```bash
git clone _add your repository URL_
cd open-runtime
# JavaScript/TypeScript workspace
pnpm install
export MODEL_API_KEY="your-key"
pnpm --filter cli run dev -- run examples/support-agent

# or run the gateway
pnpm --filter gateway run dev
```

Run the full test suite from the root so changes across packages are checked together: `pnpm test`. Package-scoped runs use `pnpm --filter <package> test`.

### Contributing

Branch from `main`, keep the change inside the smallest set of packages, and add or update tests in the same commit. Open a pull request against the placeholder origin; CI runs lint, type-check, and tests for every affected package. Because the packages share a version tree, a change to a tool schema must update its consumers in the same pull request.

## Enterprise perspective

Treat the repository as a governed artifact, not just source. Branch protection on `main`, required reviews, signed commits, and a green CI gate are the minimum for code that decides business actions. Pin the model client version and record it in releases so you can reproduce any agent run from a commit hash.

{% hint style="warning" %}
Do not commit secrets, and do not read model keys from files in the tree. Load them from environment variables backed by a secrets manager. A leaked key in git history is a credential you must rotate everywhere, and history rewriting rarely removes it from every clone.
{% endhint %}

Keep the license explicit. Whether you choose Apache 2.0, MIT, or a source-available license, a `LICENSE` file at the root removes ambiguity for internal teams and external contributors about how the runtime may be used and redistributed.

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Circular dependencies between packages | Convenience imports creep in over time | Enforce the `core`-at-the-bottom rule with a dependency lint check in CI |
| Splitting into many repos too early | Teams copy microservice habits | Start as a monorepo; split only when release cadences genuinely diverge |
| Secrets in the tree | A test key gets committed once | Environment variables plus a secret scanner in CI and a pre-commit hook |
| No license file | The repo starts as a prototype | Add `LICENSE` at day one and reference it in the README |
| Cross-package changes across many PRs | Fear of large diffs | Change the schema and its consumers in one atomic pull request |

## Key takeaways

- The runtime lives in one monorepo with five packages; `core` is the base and depends on nothing internal.
- `gateway` and `cli` are the two entry points; `tools`, `memory`, and `core` are libraries.
- Install once from the root, supply the model key via an environment variable, and run tests across all affected packages.
- Governance — branch protection, reviews, signed commits, secret scanning, and an explicit license — applies to this repository the same as any production code.

## What's next

Continue to [Docker](../deployment/docker.md) to see how these packages build into a container image and ship as a deployable unit.

**Further reading:** your repository's `CONTRIBUTING.md` and `LICENSE` — _add your repository URL_
