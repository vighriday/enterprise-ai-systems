# Enterprise AI Systems — GitBook Design Spec

**Date:** 2026-07-10
**Status:** Approved for build

## Purpose

Transform an empty working directory into a world-class, GitBook-ready documentation
repository for "Enterprise AI Systems" — reverse-engineering how enterprise AI employees
are designed, deployed, and operated. Output must read like official engineering
documentation (Stripe / Anthropic / Vercel / OpenAI register), not a personal notebook.

## Scope decisions (locked)

- **Content source:** Generated from scratch. No pre-existing playbook. Technical claims
  are authored; framework claims are grounded in web research.
- **v1 scope:** Full skeleton + deep core. All ~46 pages scaffolded. Foundations (5) and
  Guides (9) written deep. Frameworks (6) web-researched. Open-runtime (5), Deployment (8),
  Resources (5) get solid real drafts.
- **Framework research:** Web-research each framework via fan-out agents.
- **Hermes:** Ambiguous. Research all "Hermes" candidates in the AI-agent space, pick the
  one fitting an enterprise-agent-runtime doc, note disambiguation on the page.
- **Delivery:** Build + commit locally, then guide a GitHub push and GitBook Git Sync
  connection that replaces the existing template site.

## Repository architecture

```
enterprise-ai-systems/
├── .gitbook.yaml            # GitBook config: root, structure.readme, structure.summary
├── README.md                # Introduction landing page (GitBook root)
├── SUMMARY.md               # The sidebar — nested bullet list = navigation
├── CONTRIBUTING.md          # how to add/maintain pages
├── assets/                  # shared images (diagrams are inline mermaid, so few)
└── content/
    ├── start-here.md
    ├── foundations/         # what-is-enterprise-ai, ai-employees, llms-vs-agent-runtimes,
    │                        #   enterprise-architecture, runtime-lifecycle
    ├── guides/              # 01..09
    ├── frameworks/          # hermes, langgraph, openai-agents-sdk, crewai, openhands, (+overview)
    ├── open-runtime/        # vision, architecture, design-decisions, roadmap, github-repository
    ├── deployment/          # docker, azure, kubernetes, authentication, rbac, secrets,
    │                        #   monitoring, scaling
    └── resources/           # glossary, books, research-papers, reference-architectures, faq
```

### Facts driving the layout

- `SUMMARY.md` is parsed literally by GitBook: its nested bullet order defines the sidebar.
- `.gitbook.yaml` `root:` + `structure.summary` + `structure.readme` must point correctly or
  GitBook renders nothing.
- `README.md` is the Introduction page (GitBook README-as-section-root convention).
- Mermaid renders natively — no diagram image files. Callouts use `{% hint %}` blocks.

## Page template (every page)

1. Title (`# H1`, one per page)
2. Executive Summary (`{% hint style="info" %}`)
3. Why this matters (`## H2`)
4. Core Concepts (`## H2` + definition table)
5. Architecture Diagram (```mermaid``` block)
6. Deep Explanation (`## H2` + sub-headings)
7. Enterprise Perspective (`## H2` + callout)
8. Common Mistakes (table: Mistake / Why it happens / Fix)
9. Key Takeaways (bullets)
10. What's Next (link to next page + Further reading)

## Depth tiers

- **Deep** (Foundations, Guides): full template, 800–1500 words, 1–2 mermaid diagrams.
- **Researched** (Frameworks): full template, Deep Explanation grounded in fetched docs;
  what-it-is, runtime model, planning/memory/execution, enterprise fit, when-to-use table.
- **Solid draft** (Open-runtime, Deployment, Resources): full template, shorter prose, real
  technical content, "Further reading" placeholders where a link needs user input.

## Style rules (enforced)

- Banned marketing words: leverage, seamless, revolutionary, powerful, cutting-edge,
  game-changing, unlock, supercharge, effortless, robust (as filler), best-in-class.
- Every page ends by linking the next → sidebar order = reading path.
- Internal links relative (`../guides/03-planning.md`) so GitHub + GitBook both resolve.
- Voice: direct, second person, concrete. Stripe/Anthropic register.

## Research plan

Parallel fan-out agents, one per framework (LangGraph, OpenAI Agents SDK, CrewAI, OpenHands,
Hermes-disambiguation). Each fetches real docs and returns structured facts (runtime model,
planning, memory, execution, governance, when-to-use). Adversarial verify on Hermes identity.
Pages authored from verified facts, not raw memory.

## Build sequence

1. Scaffold repo (`.gitbook.yaml`, `SUMMARY.md`, `README.md`, tree, `git init`).
2. Introduction + Start Here.
3. Foundations ×5.
4. Guides ×9.
5. Framework research → Frameworks ×6.
6. Open-runtime ×5, Deployment ×8, Resources ×5.
7. Verify: link-check, banned-words = 0, template completeness, mermaid validity.
8. Commit.

## Delivery

1. Build + commit at `c:\Users\Hriday\OneDrive\Desktop\GitBook`.
2. User creates empty GitHub repo.
3. Push `main`.
4. GitBook: site → Sync → connect GitHub repo → branch `main`. Imports `SUMMARY.md`,
   replaces template. Git Sync bidirectional thereafter.

## Verification before "done"

- Markdown file count == expected (~46).
- Grep banned marketing words == 0.
- Every `SUMMARY.md` link → existing file.
- Mermaid blocks syntactically valid.
