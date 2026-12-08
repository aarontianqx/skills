# Technical proposals & architecture reviews (技术方案 / 架构评审)

## What the reviewer actually cares about

Especially when the reader is another team (主端 / 安全 / 基础设施 / 客户端), they do not care how many services or files you touched. They care about:
- **What breaks without this change** (concrete business impact).
- **What you need from them** (review a config, expose an internal method, run a migration, schedule a freeze).
- **How the new path works across the boundary** (who calls what, with which identity/fields, and what is *not* checked).
- **Blast radius and reversibility** (what changes for existing traffic, rollout order, rollback point).

## Content guidance by purpose (not a mandatory chapter list)

Use the elements that apply; drop the rest:

- **Core proposal (1–2 sentences at the top).** E.g. 「账号体系收敛为社区本地维护；唯一跨端链路是持内网凭证调 Chat V2 建分享，主端无新增接口。」
- **Business impact of inaction.** Concrete failure modes (e.g. 作者显示已注销、推荐流过滤历史内容、发布报 401), not generic 「提升系统稳定性与可维护性」.
- **Target architecture & the one critical call chain.** Use a sequence diagram (Mermaid, ASCII, or described figure depending on medium) when a request crosses ≥2 services or roles. Label the actor, the call, the key parameter (e.g. identity header), and the return value. Mention local/self-contained flows briefly; zoom in on the cross-team boundary.
- **Interface & data contract.** A compact table of interfaces, key request fields, key response fields, and headers (with placeholder secrets). Explicitly state **what is NOT validated** when that is the whole point (e.g. 「仅按 user_id 校验会话归属，不查询用户中心、不校验账号是否封禁」).
- **State / cache / idempotency rules** only where a bug or inconsistency could occur (cache invalidation, non-idempotent writes, feature-switch behavior on both on/off paths).
- **Rollout order & rollback.** Ordered steps that make hard dependencies explicit (e.g. upstream interface exposure → backend deploy → backfill → switch on → observe → decommission). State when rollback stops being possible (e.g. after upstream data deletion).

## Pitfalls to avoid

- **Leaking your own subsystem's internals to external reviewers.** External teams need the cross-boundary contract, not your internal validation rules (e.g. nickname length limits), cache key formats (`user:<id>`), storage preset names, or pagination strategy. Describe your own side at the responsibility level (e.g. 「作者资料收口为本地优先解析 + 缓存，写后失效缓存」); save the detailed field/parameter table for the cross-team boundary.
- Re-litigating whether to deprecate the old system — or writing meta sentences like 「本方案不再评估是否下线 V1」. Simply state the premise (e.g. 「安全侧计划停用固定验证码并封禁存量马甲号」) and move straight to the impact.
- Mentioning dead legacy configs or migration leftovers that have no effect on the new path; if they are irrelevant, leave them out completely rather than adding a footnote that they are unused.
- A dedicated "Security & Auth" section that merely restates standard internal Bearer-token auth.
- Listing every modified Go/TS/Python file path in the main body; put MR links in a final 相关 MR / 附录 list.
- Padding the call-chain section with internal defensive trivia that has no external impact (e.g. orphan internal records nobody can see). Keep only hard limits the caller or reviewer must respect (timeouts, message limits, switch contracts).
- Hiding the one thing you need the reviewer to approve in the middle of paragraph four — make the ask explicit.
