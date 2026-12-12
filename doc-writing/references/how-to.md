# How-to guides (manuals, SOPs, runbooks, tutorials, FAQs)

## What the reader actually needs

The reader wants to **finish a concrete task in a UI or a business process** without getting stuck, asking a colleague, or pasting test data into production. They do not need a system overview, a tour of the navigation menu, or a preparation pep talk.

## Before writing

- **Verify against the real UI or process when reachable.** Labels, entry points, and defaults change; the guide must match the deployed UI, not an older mental model. Walk through the flow in a test environment when possible, and never mutate production just to produce material.
- **Quote only labels you have actually seen.** When working from notes or code rather than a live UI, quote only the exact labels present in the source. Never invent button captions, toggle names, or parenthetical glosses that change an option's meaning.
- **Acceptance standard:** a reader with zero context can finish the task by following the steps in order without backtracking, every quoted label matches the real UI, and no sentence exists only to reassure or address the reader.

## Structure

- **Task-ordered and dependency-ordered, not module-ordered.** Follow the sequence in which artifacts are actually produced and consumed: if step B needs a link, ID, or audience created in step A, put step A first. When a test-then-launch flow exists, have the reader configure the test state once and switch only the differing fields to go live — never have them fill in production values, go live, and then redo the setup for testing.
- **Environment table first when multiple environments exist.** Put test vs production URLs (console and user-facing page) in a small table at the top so nobody pastes test data into production by mistake. Start Step 1 immediately after; skip "Before you begin" checklists unless a genuine external prerequisite (such as requesting access) blocks Step 1.
- **Action headings.** Each section is one step the reader performs ("Create a form", "Select target users", "Export results"), not a topic ("Form module overview"). Keep the main flow flat; move deep reference material (such as advanced field types or conditional-logic rules) to a short appendix at the end so it does not interrupt the steps.
- **Every step answers three things:** where to go, what to do, and what value to enter. If a paragraph has none of these, it is not a step — cut it.
- **End with a short FAQ of the 3–6 failures that actually happen** (page not visible, permission denied, quota full, link expired, changes not taking effect). Each answer is 1–2 lines with the concrete cause and the ordered checks or fix (using `→` for diagnostic chains, not circled numbers), including any built-in diagnostics page. Do not use the FAQ to repeat rules already stated in the steps.

## What earns a sentence inside a step

Keep only three kinds of explanatory sentences:
1. **Values and formats:** naming rules, URL patterns, file formats and size limits, required vs optional fields, and what becomes immutable after creation.
2. **Consequences and reversibility:** when a change takes effect, whether it can be undone, what happens when a limit is reached, and what protection is lost if an optional field is left blank.
3. **Order dependencies:** what must be done before another step (e.g. clearing test submissions before going live, switching from a test audience to a real one).

**Use a compact table for dense forms, and skip self-explanatory fields.** List only the fields that require judgment or carry consequences (`Field | What to enter / consequence`), and state in one clause that the rest can keep their defaults. Do not document obvious fields like "Title" or "Description" unless they have a non-obvious constraint.

## Tone

- Imperative, present tense, concrete verbs (click, enter, select, export), short declarative sentences.
- Use the exact labels from the live UI in quotes; bold only the two or three things per page that genuinely need emphasis (such as an irreversible setting or a protection lost when left blank).
- Professional but not stiff: no corporate boilerplate, no parallel slogan structures, no chatty colloquialisms.

## Screenshots

A screenshot earns its place only when the reader must **locate a control or field visually**: complex editors, dense forms, upload dialogs, modal actions, filter bars. Do not include navigation menus, homepages, list pages with obvious buttons, or screenshots that merely repeat the previous step.

- Place one image immediately after the non-trivial step it illustrates (roughly 5–8 images for a 6-step guide).
- Crop to the working area; avoid full-screen browser chrome unless the layout itself is the point.
- Never capture real user IDs, submission contents, staff emails, tokens, or production data; use test fixtures in a test environment, and inspect each image before including it.
- **When screenshots cannot be captured** (no browser access or no test account), place a concise descriptive image placeholder (`![Button configuration](...)`) at the exact step where a visual anchor is needed, and make sure the text alone still lets the reader complete the step.
