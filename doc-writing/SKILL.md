---
name: doc-writing
description: Write or revise standalone documents from requirements, investigation notes, UI walkthroughs, or test data — including technical proposals, design reviews, RFCs, architecture docs, ADRs, product proposals, PRDs, evaluation reports, postmortems, and how-to guides (manuals, SOPs, runbooks, tutorials, FAQs). Use when the reader needs to review a proposal, make a decision, align on conclusions, or complete a task in a UI or process. Not for short chat replies, commit messages, code comments, or exhaustive field-by-field API dictionaries.
---

# Write documents people actually read

## Route by what the reader must do

First answer two questions:
1. **Who reads this?** (cross-team reviewers, security, leadership, operators, support, new teammates, future maintainers)
2. **What must they do after reading?**

Load the reference that matches the reader's goal before drafting:
- **Judge, decide, approve, or align:**
  - Technical proposal / architecture review / RFC / ADR → `references/tech-design.md`
  - Product proposal / PRD → `references/product-doc.md`
  - Evaluation report / postmortem → `references/eval-postmortem.md`
- **Complete a task in a UI or a process** (user manual, SOP, runbook, tutorial, FAQ) → `references/how-to.md`

Do not use this skill for short chat answers, status updates, commit messages, code comments, or exhaustive API dumps. Follow the target publishing platform's own conventions separately; they are independent of how the document is written. If the request comes with a repo or team template, follow that template's headings and apply the rules below inside them.

## Lock the audience and the information boundary

Include only material that helps the named reader reach their goal. Do not organize the document around what *you* did (investigation history, repo layout, file paths, how the page was built).

- **Do not widen the audience** (e.g. adding your own team as co-reviewers when the user named only external teams) to justify including internal details.
- **Code and UI access are for verifying facts, not dumping internals.** Read code to verify boundary contracts (signatures, limits, error codes, flag behavior) or exact rules a reader must follow; inspect the live UI to verify labels and entry points. Do **not** pour your own subsystem's internal implementation (field-length validation rules, cache key formats, pagination strategy, storage presets, internal log fields) into a document for external reviewers — even when those facts are true in code.
- **Do not present unrequested config or deploy guesses as confirmed defects.** Stick to facts established by the provided material or directly verified behavior; list unverified states as items to confirm, not as confirmed bugs.
- **Never mutate production to produce material.** Walk through flows in a test environment when possible, and never expose real user IDs, personal data, tokens, or credentials (use placeholders such as `<service-credential>`).

## Build a reading spine, not a fill-in template

Do **not** force every document into a fixed chapter list (Background → Goals → Option Comparison → Overall Design → Detailed Design → Security → Monitoring → Schedule), nor organize an operational guide by the system's menu tree. Derive the sections from what the reader needs, in the order they need it:

1. **Put the most useful information first.** For a proposal or evaluation, lead with the core answer or verdict in 1–3 sentences. For a task guide, go straight to the environment/entry table (when multiple environments exist) and Step 1 — no "About this guide" or "Before you begin" preamble.
2. **Order by the reader's flow and artifact dependencies, not your research order.** Decision docs typically flow: why action is needed → target state or verdict → key flow or decisive evidence → contracts and real risks → rollout or next actions. Task guides follow the real job sequence, ordered so each step produces what the next step consumes (never ask the reader to enter a value or switch something live only to undo it in a later test step).
3. **Every section must earn its place.** In a decision doc, each section answers a question the reader has. In a task guide, each section is a step the reader performs. If a section does neither, cut it or fold it into a paragraph.
4. **Carry complexity visually.** Use a sequence diagram for multi-hop calls, a flow diagram for branches, a table for contracts, field rules, or multi-run metrics, and a cropped screenshot where a control is hard to locate. Never narrate in prose what a diagram, table, or screenshot already shows.

## What to cut without mercy

- **Settled decisions dressed up as analysis.** If a direction is already decided (e.g. a legacy system is being retired), do not write a "whether to retire it" assessment or a fake pros/cons table of rejected options. Discuss trade-offs only when a real, undecided fork exists — and state your recommendation plainly.
- **Meta-commentary and self-address.** Never write "This proposal does not evaluate whether to keep the legacy system", "This guide is intended for...", "This document will not cover...", or "Here we only discuss..." to announce that you are following a scoping rule. Skip revision histories and "why I wrote this". State the given premise as a plain fact or jump straight to the steps; let omitted topics disappear silently.
- **Dead-end legacy trivia.** Obsolete compatibility flags, abandoned intermediate designs, and historical baggage that play no role in the current path should be dropped entirely — do not even add "Note: X is no longer used".
- **Unchanged, deterministic mechanics and screen paraphrase.** Standard service-to-service auth, routine CRUD, unchanged security boundaries, and "no new interface needed" housekeeping take at most one clause where relevant, never a dedicated section. Likewise, do not transcribe every visible button or default field on a screen.
- **Throat-clearing, reassurance, and filler.** Cut "In summary", "It should be noted that", "With the rapid development of...", "This proposal aims to...", "empower", "closed-loop", "Don't worry", "simply", "just", "easy", and "more conveniently" when nothing follows that changes what the reader decides or does.
- **Repeating the same point and decorative scaffolding.** Tell each fact once, in the place that best supports the reader. Do not retell it in Background, Goals, and Design. Prefer flat `##` sections and compact tables over `###` subsections wrapping multi-level bullets; avoid bold spans everywhere, decorative numbered callouts (①②③), and "Three key points" wrappers.
- **Turning writing frameworks into rigid headings.** The checklists in this skill and its references are thinking tools, not chapter templates. Organize sections around the reader's domain questions or tasks, not around internal categories like "evidence grading".
- **Unverified claims presented as fact.** Distinguish what was verified in production vs staging vs code inspection vs hypothesis. Flag open dependencies explicitly.

## Self-check before delivering

- Can the target reader grasp within 30 seconds either (a) the core proposal or verdict and what is asked of them, or (b) where to start and how to finish the task without missing context?
- Is there a clear narrative or task thread, rather than a wall of dense bullets and headings?
- Are flows, contracts, field rules, and key metrics carried by diagrams, tables, or screenshots instead of walls of text?
- Does every section contain at least one fact, rule, or action the reader did not already know?
