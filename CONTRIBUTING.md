# Contributing

This repository is the source of truth for the **Enterprise AI Systems** documentation.
GitBook renders it via Git Sync. Edit the Markdown here; GitBook updates automatically.

## Repository layout

* `README.md` — the Introduction page (GitBook treats README as the section root).
* `SUMMARY.md` — the sidebar. Its nested bullet list defines navigation order and hierarchy.
* `.gitbook.yaml` — GitBook configuration (`root`, `structure`, `redirects`).
* `content/` — all pages, grouped by section.
* `assets/` — shared images. Prefer inline Mermaid diagrams over image files.

## Adding a page

1. Create the Markdown file under the right `content/<section>/` folder.
2. Add a bullet to `SUMMARY.md` at the correct position — **this is what makes it appear in
   the sidebar.** A file not listed in `SUMMARY.md` will not show up in navigation.
3. Follow the page template below.
4. Link the previous page's "What's next" to the new page if it belongs in the reading path.

## Page template

Every page contains, in order:

1. Title (`# H1`, exactly one per page)
2. Executive Summary (`{% hint style="info" %}` callout)
3. Why this matters (`## H2`)
4. Core Concepts (`## H2` + a definition table)
5. Architecture Diagram (a ` ```mermaid ` block)
6. Deep Explanation (`## H2` with sub-headings)
7. Enterprise Perspective (`## H2` + a callout)
8. Common Mistakes (a table: Mistake / Why it happens / Fix)
9. Key Takeaways (bullet list)
10. What's Next (link to the next page + Further reading)

## Style rules

* No marketing language. Banned words include: leverage, seamless, revolutionary, powerful,
  cutting-edge, game-changing, unlock, supercharge, effortless, best-in-class.
* Write in second person, present tense, concrete terms.
* Use relative links (`../guides/03-planning.md`) so they resolve on both GitHub and GitBook.
* One `# H1` per page. Use `##` and `###` for structure.
* Diagrams are Mermaid, rendered inline. Callouts use GitBook `{% hint %}` blocks.

## Callout styles

GitBook supports four hint styles:

```
{% hint style="info" %}    neutral / summary
{% hint style="success" %} good practice
{% hint style="warning" %} caution
{% hint style="danger" %}  do not do this
```
