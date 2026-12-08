---
name: doc-writing
description: Write or revise substantive documents (技术方案/设计评审、架构文档/ADR、产品方案/PRD、评测报告/复盘) from requirements, investigation notes, or test data. Use when the reader needs to review a proposal, make a decision, or align on conclusions. Not for step-by-step operational guides (use howto-guide), short chat replies, code comments, or exhaustive API dictionaries.
---

# Write documents people actually read

## Scope

Handle 技术方案 / 设计评审 / RFC / 架构文档 / ADR / 产品方案 / 产品提案 / 评测报告 / 复盘报告 — documents whose job is to help a reader **judge, decide, approve, or align**.

Do **not** use this skill for:
- Step-by-step UI or process guides (操作手册 / SOP / 教程): use `howto-guide`.
- Short chat answers, status updates, commit messages, code comments, or exhaustive field-by-field API dumps.
- Publishing mechanics of any website, CMS, or chat tool: follow the target platform's own conventions separately.

## Before drafting: anchor on the reader's decision

Answer two questions first:
1. **Who reads this?** (cross-team reviewers, security, leadership, operators, future maintainers)
2. **What must they do after reading?** (approve an interface, accept a risk, decide whether to cut over, understand an incident)

Include only material that helps that reader make that decision. Do not organize the document around what *you* did (investigation history, repo layout, file paths, how the page was built). Internal MR links and implementation pointers belong in a short appendix at the end unless the reader owns that code.

**Lock the audience and the information boundary:**
- **Do not widen the audience** (e.g. adding your own team as co-reviewers when the user named only external teams) to justify including internal details.
- **Code access is for verifying boundary contracts, not dumping internals.** When you can read the codebase, use it to verify facts that cross the reader's boundary (interface signatures, timeouts, limits, error codes, feature-flag contracts). Do **not** pour your own subsystem's internal implementation (field-length validation rules, Redis key names, pagination strategy, storage presets, internal log fields) into a document for external reviewers — even when those facts are true in code.
- **Do not present unrequested config/deploy guesses as confirmed defects.** Stick to facts established by the provided material or directly verified boundary contracts; list unverified deployment states as items to confirm, not as confirmed bugs.

If the request already comes with a repo or team doc template, follow that template's headings and apply the rules below to the content inside them.

## Build a reading spine, not a fill-in template

Do **not** force every document into a fixed chapter list (背景 → 目标 → 方案对比 → 总体设计 → 详细设计 → 安全 → 监控 → 排期). Derive the sections from what the reader needs to know, in the order they need it:

1. **Lead with the core answer in 1–3 sentences.** State the proposal's essence or the evaluation's verdict up front so a reader can decide whether to read on.
2. **Order by decision flow, not research order.** Typically: why action is needed now → target state / verdict → the one key flow or the decisive evidence → contracts, boundaries, and real risks → rollout / next actions. Let the subject dictate the sections; omit any section that has nothing non-obvious to say.
3. **Every section must answer a reader question.** If you cannot name the question a section answers for the reader, cut the section or fold it into a paragraph.
4. **Carry complexity with one good diagram and tight tables.** A multi-hop call chain belongs in a sequence diagram; parallel branches belong in a flow/DAG diagram; contracts and multi-run metrics belong in tables. Do not narrate in prose what a diagram or table already shows.

Load the guide that matches the document type before writing:
- Technical proposal / architecture review (技术方案 / 架构评审): `references/tech-design.md`
- Evaluation report / postmortem (评测报告 / 复盘): `references/eval-postmortem.md`
- Product proposal (产品方案 / PRD): `references/product-doc.md`

## What to cut without mercy

- **Settled decisions dressed up as analysis.** If a direction is already decided (e.g. an old system is being retired), do not write a "whether to retire it" assessment or a fake pros/cons comparison table of rejected options. Discuss trade-offs only when a real, undecided fork exists — and state your recommendation plainly.
- **Meta-commentary about what you omitted.** Never write 「本方案不再评估是否保留旧体系」「本文不展开……」「这里仅讨论……」 to announce that you are following a scoping rule. State the given premise as a plain fact and move on; let omitted topics disappear silently.
- **Dead-end legacy trivia.** Obsolete compatibility flags, abandoned intermediate designs, and historical baggage that play no role in the new path should be dropped entirely — do not even add 「注：XX 已无实际作用」.
- **Unchanged, deterministic mechanics.** Standard internal auth, routine CRUD, unchanged security boundaries, and "no new interface needed" housekeeping take at most one clause where relevant, never a dedicated section.
- **Throat-clearing and AI filler.** Cut 「综上所述」「总而言之」「赋能」「打造闭环」「随着……的不断发展」「本方案旨在通过……」「需要注意的是」 when nothing follows that changes a decision.
- **Repeating the same point and deep nesting.** Tell each fact or story once, in the place that best supports the decision — do not retell it in 背景, 目标, and 方案. Prefer flat `##` sections and compact tables over `###` subsections wrapping multi-level bullets, which read as a dense wall of text.
- **Turning writing frameworks into rigid headings.** The checklists in this skill and its references are thinking tools, not chapter templates. Organize sections around the reader's business questions or subject areas, not around internal categories like "evidence grading".
- **Unverified claims presented as fact.** Distinguish what was verified in production vs test vs code inspection vs hypothesis. Flag open dependencies explicitly.
- **Secrets and raw sensitive data.** Never put real tokens, passwords, phone numbers, or credentials in a document; use placeholders such as `<内网服务凭证>`.

## Self-check before delivering

- Can a busy reviewer grasp the core proposal / verdict and what is asked of them within 30 seconds?
- Is there a clear narrative thread, rather than a wall of dense bullets and headings?
- Are cross-service flows, contracts, and key metrics shown as diagrams/tables instead of walls of text?
- Does every section contain at least one fact or decision the reader did not already know?
