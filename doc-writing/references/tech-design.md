# Technical proposals & architecture reviews

## What the reviewer actually cares about

Especially when the reader is another team (upstream service owners, security, infrastructure, client teams), they do not care how many services or files you touched. They care about:
- **What breaks without this change** (concrete business impact).
- **What you need from them** (review a config, expose an internal method, run a migration, schedule a freeze).
- **How the new path works across the boundary** (who calls what, with which identity and fields, and what is *not* checked).
- **Blast radius and reversibility** (what changes for existing traffic, rollout order, rollback point).

## Content guidance by purpose (not a mandatory chapter list)

Use the elements that apply; drop the rest:

- **Core proposal (1–2 sentences at the top).** E.g. "Move account state into our service and replace per-user token calls with one service-authenticated API call, with no new upstream endpoints."
- **Business impact of inaction.** Concrete failure modes (e.g. authors show as deleted, historical items disappear from feeds, publishing fails with 401), not generic "improve system stability and maintainability".
- **Target architecture & the one critical call chain.** Use a sequence diagram (Mermaid, ASCII, or a figure suited to the medium) when a request crosses two or more services or roles. Label the actor, the call, the key parameter (e.g. an identity header), and the return value. Mention self-contained flows briefly; zoom in on the cross-team boundary.
- **Interface & data contract.** A compact table of endpoints, key request fields, key response fields, and headers (with placeholder secrets). Explicitly state **what is NOT validated** when that is the whole point (e.g. "checks ownership against the caller-supplied ID only; does not query account status").
- **State, cache, and idempotency rules** only where a bug or inconsistency could occur (cache invalidation, non-idempotent writes, behavior with the switch on vs off).
- **Rollout order & rollback.** Ordered steps that make hard dependencies explicit (e.g. upstream exposure → backend deploy → backfill → enable switch → observe → decommission). State when rollback stops being possible (e.g. after upstream data deletion).

## Pitfalls to avoid

- **Leaking your own subsystem's internals to external reviewers.** External teams need the cross-boundary contract, not your internal validation rules (e.g. name length limits), cache key formats, storage preset names, or pagination strategy. Describe your own side at the responsibility level (e.g. "resolve author profiles locally first, backed by a cache invalidated on write"); save detailed field tables for the cross-team boundary.
- Re-litigating whether to deprecate the legacy system — or writing meta sentences like "This proposal does not evaluate whether to retire the old version". Simply state the premise (e.g. "The legacy login path is being retired by the owning team.") and move straight to the impact.
- Mentioning dead legacy configs or migration leftovers that have no effect on the new path; if they are irrelevant, leave them out completely rather than adding a footnote that they are unused.
- A dedicated "Security & Auth" section that merely restates standard service-to-service token auth.
- Listing every modified source file path in the main body; put pull-request links in a short appendix at the end.
- Padding the call-chain section with internal defensive trivia that has no external impact (e.g. orphan internal records nobody can see). Keep only hard limits the caller or reviewer must respect (timeouts, size limits, switch contracts).
- Hiding the one thing you need the reviewer to approve in the middle of paragraph four — make the ask explicit.
