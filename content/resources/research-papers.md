---
description: >-
  The foundational research papers behind modern agent runtimes, with a one-line takeaway for each and where it shows up in production systems.
---

# Research Papers

{% hint style="info" %}
This page maps the small set of papers that explain how agent runtimes actually work. The model gives you language and reasoning; these papers give you the runtime patterns around it — reasoning traces, tool calls, retrieval, memory, and self-correction. Read them to understand why an AI employee is built the way it is, not to reproduce benchmarks. Each entry has a single takeaway you can carry into a design review.
{% endhint %}

## Why this matters

When you debate an agent's architecture, you are usually re-deriving results that already exist in the literature. Whether the model should think before it acts, whether it should call tools mid-reasoning, whether it should retrieve documents or hold them in context, whether it should critique its own output — each of these has a paper that named the pattern and measured it.

Knowing the source material changes how you argue. Instead of "let's add a scratchpad," you say "this is chain-of-thought, and here is what it buys and costs." Instead of "let the agent try again," you say "this is Reflexion, and it needs an explicit memory of the failure." Precise references make design reviews shorter and post-mortems honest.

## Core concepts

The papers below cluster into five runtime capabilities: representation, reasoning, acting, retrieval, and self-improvement. The model supplies the representation. The runtime supplies the rest.

| Term | Definition |
| --- | --- |
| Transformer | The attention-based architecture that most modern LLMs are built on. |
| Chain-of-thought | Prompting the model to produce intermediate reasoning steps before an answer. |
| ReAct | Interleaving reasoning steps with tool actions and observations in one loop. |
| Reflexion | Turning a failed attempt into written feedback the agent reads on retry. |
| RAG | Fetching external documents at inference time and conditioning generation on them. |
| Tool use | Letting the model call APIs or functions and read the results back. |

## Architecture diagram

```mermaid
flowchart TD
  A[Transformer / Attention] --> B[Chain of Thought reasoning]
  B --> C[ReAct reason plus act loop]
  C --> D[Tool use / Toolformer]
  C --> E[RAG retrieval]
  C --> F[Reflexion self critique]
  F --> C
  D --> G[Agent runtime]
  E --> G
  G --> H[Generative Agents memory patterns]
```

## Deep explanation

### Representation

**Attention Is All You Need** (Vaswani et al, 2017) introduced the Transformer, replacing recurrence with self-attention. Every LLM you deploy inherits this architecture. Takeaway: the model's ability to relate distant tokens comes from attention, which is why context window and prompt structure matter so much to runtime behavior.

### Reasoning

**Chain-of-Thought Prompting Elicits Reasoning in Large Language Models** (Wei et al, 2022) showed that asking the model to write out intermediate steps improves performance on multi-step tasks. Takeaway: reasoning quality is partly a prompting and runtime decision, not only a model property — you can elicit it or suppress it.

### Acting

**ReAct: Synergizing Reasoning and Acting in Language Models** (Yao et al) combined reasoning traces with tool actions, so the model can think, act, observe the result, and think again. Takeaway: this is the core loop most agent runtimes implement; plan and execute are not separate phases but interleaved turns.

**Toolformer: Language Models Can Teach Themselves to Use Tools** (Schick et al) showed a model learning when to call external tools and insert their results. Takeaway: tool use is a first-class capability, and the runtime's job is to expose tools cleanly and validate their outputs.

### Retrieval

**Retrieval-Augmented Generation** (Lewis et al, 2020) paired a retriever with a generator so answers are grounded in fetched documents rather than parametric memory alone. Takeaway: when facts change or must be cited, put them in the context at inference time instead of expecting the model to have memorized them.

### Self-improvement

**Reflexion** (Shinn et al) gave agents a memory of their own failures, turning an error into written feedback that guides the next attempt. Takeaway: retries without a record of what went wrong tend to repeat the same mistake; reflection needs to be explicit and stored.

### Memory and behavior over time

**Generative Agents: Interactive Simulacra of Human Behavior** (Park et al) built agents that record observations, reflect on them, and retrieve relevant memories to act consistently over long horizons. Takeaway: durable behavior depends on a memory pipeline — write, summarize, and retrieve — not on a longer prompt.

## Enterprise perspective

Treat these papers as shared vocabulary for your engineering organization, not as implementation blueprints. Production runtimes diverge from research setups in ways that matter: you add authentication, rate limits, audit logs, cost controls, and failure handling that no paper measures. The value of the reference is precision in conversation and design, so a new engineer can read "we use a ReAct loop with RAG grounding and Reflexion-style retry memory" and understand the system in one sentence.

{% hint style="warning" %}
Do not cite a paper's benchmark numbers as expected production performance. Research results come from curated datasets, specific prompts, and specific model versions. Your task distribution, model, and governance constraints are different. Use papers for the pattern and the intuition, and measure your own system for the numbers.
{% endhint %}

## Common mistakes

| Mistake | Why it happens | Fix |
| --- | --- | --- |
| Citing benchmark scores as production SLAs | The numbers look concrete and authoritative | Measure on your own traffic; treat papers as pattern sources |
| Inventing authors or years to sound rigorous | Pressure to cite precisely from memory | Describe the pattern generically if you are unsure of the citation |
| Treating a paper as an implementation spec | Research code looks close to production | Add auth, logging, cost limits, and error handling the paper omits |
| Adding chain-of-thought everywhere | It helped on reasoning tasks | Use it where multi-step reasoning is needed; it adds tokens and latency elsewhere |
| Confusing RAG with fine-tuning | Both inject knowledge | Use RAG for changing or citable facts; use tuning for stable behavior |

## Key takeaways

- The model provides representation and reasoning; the papers here describe the runtime patterns that turn it into an agent.
- ReAct is the loop, RAG is the grounding, Reflexion is the retry memory, and Toolformer frames tool use as a core capability.
- Chain-of-thought is a runtime lever you control, not a fixed model trait.
- Generative Agents shows durable behavior needs an explicit memory pipeline, not just a bigger prompt.
- Cite papers for patterns and vocabulary; never quote their benchmarks as your production numbers.

## What's next

Continue to [Reference Architectures](../resources/reference-architectures.md) to see how these patterns combine into concrete, deployable runtime designs.

**Further reading:** your internal architecture decision records and reading list — _add link_.
