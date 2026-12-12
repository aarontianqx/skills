# Product proposals

## Anchor on user and business decisions

Readers (PM, design, engineering leads, business owners) need to agree on **what problem is worth solving, for whom, what we will build, and how we know it worked** — before debating implementation.

## Content guidance by purpose (adapt, don't fill in blindly)

- **Problem & evidence.** Who is hurt, in which scenario, and what data or observed behavior proves it. Skip market-size boilerplate unless the decision is market entry.
- **Goal & non-goals.** What changes for the user, what metric moves (with baseline and target if known), and explicitly what is **out of scope** for this iteration to prevent scope creep.
- **Proposed experience / core flow.** Walk through the main user journey and key edge states (empty, error, permission-denied, expired). A flow diagram or wireframe beats three paragraphs of UI narration.
- **Rules & edge contracts.** Eligibility, limits, state transitions, and reversibility (what happens on refund, suspension, expiry, or retry).
- **Rollout & measurement.** Experiment or gradual rollout plan, guardrail metrics, and kill-switch criteria.

## Pitfalls to avoid

- Turning a product proposal into a database or API design doc; keep tech stack details out unless they constrain the product scope.
- Listing ten nice-to-have features without naming the one core loop that must work first.
- Writing success criteria that cannot be measured ("improve user experience" without a metric or observable behavior).
