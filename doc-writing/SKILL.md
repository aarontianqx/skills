---
name: doc-writing
description: Write or revise substantive documents (technical proposals, design reviews, RFCs, architecture docs, ADRs, product proposals, PRDs, evaluation reports, postmortems) from requirements, investigation notes, or test data. Use when the reader needs to review a proposal, make a decision, or align on conclusions. Not for step-by-step operational guides (use howto-guide), short chat replies, code comments, or exhaustive API dictionaries.
---

# Write documents people actually read

## Scope

Handle technical proposals, design reviews, RFCs, architecture documents, ADRs, product proposals, PRDs, evaluation reports, and postmortems — documents whose job is to help a reader **judge, decide, approve, or align**.

Do **not** use this skill for:
- Step-by-step UI or process guides (user manuals, SOPs, tutorials): use `howto-guide`.
- Short chat answers, status updates, commit messages, code comments, or exhaustive field-by-field API dumps.
- Publishing mechanics of any website, CMS, or chat tool: follow the target platform's own conventions separately.

## Before drafting: anchor on the reader's decision

Answer two questions first:
1. **Who reads this?** (cross-team reviewers, security, leadership, operators, future maintainers)
2. **What must they do after reading?** (approve an interface, accept a risk, decide whether to cut over, understand an incident)

Include only material that helps that reader make that decision. Do not organize the document around what *you* did (investigation history, repo layout, file paths, how the page was built). Internal pull-request links and implementation pointers belong in a short appendix at the end unless the reader owns that code.

**Lock the audience and the information boundary:**
- **Do not widen the audience** (e.g. adding your own team as co-reviewers when the user named only external teams) to justify including internal details.
- **Code access is for verifying boundary contracts, not dumping internals.** When you can read the codebase, use it to verify facts that cross the reader's boundary (interface signatures, timeouts, limits, error codes, feature-flag contracts). Do **not** pour your own subsystem's internal implementation (field-length validation rules, cache key formats, pagination strategy, storage presets, internal log fields) into a document for external reviewers — even when those facts are true in code.
- **Do not present unrequested config or deploy guesses as confirmed defects.** Stick to facts established by the provided material or directly verified boundary contracts; list unverified deployment states as items to confirm, not as confirmed bugs.

If the request already comes with a repo or team doc template, follow that template's headings and apply the rules below to the content inside them.

## Build a reading spine, not a fill-in template

Do **not** force every document into a fixed chapter list (Background → Goals → Option Comparison → Overall Design → Detailed Design → Security → Monitoring → Schedule). Derive the sections from what the reader needs to know, in the order they need it:

1. **Lead with the core answer in 1–3 sentences.** State the proposal's essence or the evaluation's verdict up front so a reader can decide whether to read on.
2. **Order by decision flow, not research order.** Typically: why action is needed now → target state or verdict → the one key flow or the decisive evidence → contracts, boundaries, and real risks → rollout or next actions. Let the subject dictate the sections; omit any section that has nothing non-obvious to say.
3. **Every section must answer a reader question.** If you cannot name the question a section answers for the reader, cut the section or fold it into a paragraph.
4. **Carry complexity with one good diagram and tight tables.** A multi-hop call chain belongs in a sequence diagram; parallel branches belong in a flow diagram; contracts and multi-run metrics belong in tables. Do not narrate in prose what a diagram or table already shows.

Load the guide that matches the document type before writing:
- Technical proposal / architecture review: `references/tech-design.md`
- Evaluation report / postmortem: `references/eval-postmortem.md`
- Product proposal: `references/product-doc.md`

## What to cut without mercy

- **Settled decisions dressed up as analysis.** If a direction is already decided (e.g. a legacy system is being retired), do not write a "whether to retire it" assessment or a fake pros/cons table of rejected options. Discuss trade-offs only when a real, undecided fork exists — and state your recommendation plainly.
- **Meta-commentary about what you omitted.** Never write "This proposal does not evaluate whether to keep the legacy system", "This document will not cover...", or "Here we only discuss..." to announce that you are following a scoping rule. State the given premise as a plain fact and move on; let omitted topics disappear silently.
- **Dead-end legacy trivia.** Obsolete compatibility flags, abandoned intermediate designs, and historical baggage that play no role in the new path should be dropped entirely — do not even add "Note: X is no longer used".
- **Unchanged, deterministic mechanics.** Standard service-to-service auth, routine CRUD, unchanged security boundaries, and "no new interface needed" housekeeping take at most one clause where relevant, never a dedicated section.
- **Throat-clearing and filler.** Cut "In summary", "It should be noted that", "With the rapid development of...", "This proposal aims to...", "empower", and "closed-loop" when nothing follows that changes a decision.
- **Repeating the same point and deep nesting.** Tell each fact or story once, in the place that best supports the decision — do not retell it in Background, Goals, and Design. Prefer flat `##` sections and compact tables over `###` subsections wrapping multi-level bullets, which read as a dense wall of text.
- **Turning writing frameworks into rigid headings.** The checklists in this skill and its references are thinking tools, not chapter templates. Organize sections around the reader's domain questions, not around internal categories like "evidence grading".
- **Unverified claims presented as fact.** Distinguish what was verified in production vs staging vs code inspection vs hypothesis. Flag open dependencies explicitly.
- **Secrets and raw sensitive data.** Never put real tokens, passwords, personal phone numbers, or credentials in a document; use placeholders such as `<service-credential>`.

## Self-check before delivering

- Can a busy reviewer grasp the core proposal or verdict and what is asked of them within 30 seconds?
- Is there a clear narrative thread, rather than a wall of dense bullets and headings?
- Are cross-service flows, contracts, and key metrics shown as diagrams or tables instead of walls of text?
- Does every section contain at least one fact or decision the reader did not already know?
