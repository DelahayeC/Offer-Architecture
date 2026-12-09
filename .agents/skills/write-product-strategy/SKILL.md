---
name: write-product-strategy
description: "Creates, reviews or revises a product strategy. Builds a strategy from available context using the Product Strategy Canvas as analytical coverage, or critiques an existing strategy document based on strategy standards. Appropriate when the user asks where a product should focus, wants to sanity-check or challenge a strategy document, or works on product direction, strategic choices or a strategy canvas. Not for product vision statements, OKRs, roadmaps or PRDs. In BMAD workflow this skill is to be used in the analysis phase, before a PRD is written."
license: Apache-2.0
metadata:
  owner: product-coe-operations
  version: 1.1.0
  last-updated: 2026-11-03
---

# Product Strategy

Help the user create, review, or revise a product strategy. A good strategy makes explicit, justified choices: what to focus on, what not to do, and how success will be known. It is not a document that fills every heading.

Use the user's request and any supplied documents or context. Don't assume a template or document structure, because a strategy that fits its own logic is more useful than one that fills headings.

## Choose a mode

| Mode | When | What to do |
| --- | --- | --- |
| **Create** | The user wants a new strategy | Frame, gather missing context, reason through choices, then draft |
| **Review** | The user shares an existing strategy and wants feedback | Assess it. Do not rewrite it unless asked |
| **Revise** | The user wants an existing strategy improved | Apply agreed changes, keep supported facts, and flag any change to a strategic choice |

If the mode is unclear, infer it from the request. Ask only if a wrong guess would waste significant effort.

## 1. Frame before drafting or judging

Establish, from the context or by asking:

- Product or domain, and whether it is market-facing or an internal platform or enabling service.
- Intended users and the problems they have.
- Current situation: recent changes in the market, competition, and the organisation.
- The strategic challenge: why a choice is needed now.
- Desired business and customer outcomes, and which organisational goals this supports.
- Audience for the strategy, the decision it must support, and the planning horizon.
- Major constraints: people, funding, technology, data, regulation, dependencies.

Ask only for missing information that could materially change the recommendation. Keep questions few and specific. Do not run a long questionnaire by default. If a vision or mission already exists, use it. Do not write new ones unless asked or genuinely missing and needed.

## 2. Evidence rules

- Separate **facts** (supplied or sourced), **assumptions**, **recommendations**, and **unknowns**. Label them where it matters.
- Never invent research, customer insight, competitor capabilities, financial figures, or metric baselines.
- Flag evidence that is stale, conflicting, or too thin for a consequential claim.
- In **Create** mode, label the strategy provisional while important assumptions are unresolved.
- In **Review** mode, say "not supported by the document", not "false". Missing evidence in a document is not proof that the business lacks it.

## 3. Strategic coverage

Use the Product Strategy Canvas as a checklist of what a complete strategy must address. Treat the eight areas as analysis, not required headings. Keep the user's structure if it works.

1. **Vision and purpose**: the future state, and why the team exists. Use existing statements. No buzzwords.
2. **Market segments**: defined by problems, jobs to be done, outcomes, and constraints, not demographics. Choose a primary segment and say why first. Add others only with justification and sequencing. Do not force a fixed number.
3. **Value proposition**: for each target segment, the situation before, how the product helps, the situation after, and what people use today instead.
4. **Trade-offs**: what will not be done, which markets, features, or work are out of scope, and what is given up. A strategy that claims to do everything has no strategy.
5. **Metrics**: see section 5.
6. **Growth or adoption**: how the product will reach and keep users.
7. **Capabilities**: what is needed, what to build versus partner or buy, and what must be developed. Include technology and data choices.
8. **Defensibility**: cover it for market-facing products. Why competitors cannot copy this, and also why they might choose not to. Do not accept "our data" or "AI" as an advantage without saying what makes it distinctive and hard to reproduce. For internal products, assess differentiated organisational value, adoption, integration benefits, and build versus buy. Do not invent a competitive moat.

## 4. Justify the choices

For consequential choices, compare credible alternatives, including continuing the current approach, and explain:

> Why this problem, these users, and this approach rather than the alternatives, and what we are deliberately giving up.

Check that the pieces reinforce each other. Segments, value proposition, growth approach, capabilities, and metrics should not contradict one another. Explain why the direction supports broader organisational goals.

## 5. Metrics and outcomes

Each metric must link to an objective. Where known, give its definition, source, baseline, target, timeframe, and owner. Do not invent baselines or targets.

Test each metric with SMACC. Rate each dimension **supported**, **concern**, or **unknown**, with a short reason.

- **Simple**: can the meaning be explained to a junior developer and a CFO in 30 seconds?
- **Measurable**: is there a defined formula and a reliable data source? Manual data is not automatically invalid, and automated data is not automatically reliable.
- **Attributable**: can the team influence it, and what external factors affect it? Influence is not proof of causation.
- **Comparative**: can it be compared with a past period, a segment, or a benchmark with a comparable definition?
- **Counter-able**: how could chasing this metric cause harm, and what balancing measure or safeguard exists? For example, cutting support contacts needs a resolution-quality measure.

Use a North Star metric or a current-period priority metric only if it helps. Do not force one.

## 6. Feasibility and learning

- Connect ambition to capacity: people, funding, capabilities, dependencies, and stakeholder decisions needed for each major bet. Separate committed resources from hoped-for ones.
- State what is prioritised and what is deprioritised, and name likely points of contention.
- Sequence at a high level. Give more detail near term, and treat distant items as conditional rather than commitments.
- For each high-risk assumption, state the evidence needed, a practical test, the threshold that decides the outcome, and what changes if it fails. Choose tests by how much they would change a decision, not just low effort.
- Define review triggers, such as an assumption failing or a market change, not only a calendar review.

## 7. Output

### Create and Revise

Lead with the strategic recommendation and any decision needed. Then give, in whatever structure suits the audience: context and challenge, the chosen direction and why, goals and metrics, trade-offs and priorities, delivery approach and dependencies, and critical assumptions with validation tests. Keep unresolved decisions visible. Keep it as short as the audience needs.

Check the draft against the review criteria below before delivering. Do not append an unsolicited review.

### Review

Report only what matters. Maximum ten recommendations, ordered from consequential strategy problems to wording tweaks. Zero to two is correct for a strong strategy; padding the list buries the points that matter.

For each recommendation:

> Location or omission → problem → why it matters → concrete improvement.

Assess internally whether each core element (context, purpose and audience, direction, rationale, goals, delivery approach, and a vision or mission where relevant) is **present and adequate**, **present but weak**, **missing**, or **not applicable**. Judge by meaning, not headings. A missing heading is a formatting issue; a missing strategic choice is a substantive one. Report only the weak or missing items that matter.

Also check:

- **Plain language**: quote unclear passages, list unexplained acronyms with their meaning, and offer a simpler rewrite of the worst offenders.
- **Focus**: flag any section that tries to do everything without saying what it will not do.
- **Metrics**: apply SMACC and check each metric matches a stated objective.
- **Defensibility**: judge whether the claimed advantage holds, and explain in plain English how to improve it.
- **Feasibility**: flag incompatible goals, missing capacity, and metrics that reward harmful behaviour.

Be direct, specific, and respectful. Challenge the claims, not the author.

**Example recommendation:**

> *"We will win through our unique data and AI capabilities"* (Defensibility) → the advantage is asserted, not explained → competitors with similar data access could replicate it, so the strategy rests on an unverified moat → state what is distinctive about the data, why it is hard to reproduce, and what happens if it is matched.

**Example SMACC check:**

| Metric | Simple | Measurable | Attributable | Comparative | Counter-able |
| --- | --- | --- | --- | --- | --- |
| Support contacts per 1,000 orders | supported | supported (ticketing system) | concern (seasonality, pricing changes) | supported (monthly trend) | concern (add a resolution-quality measure) |

### Saving

If the output is substantial, save it as `product-strategy-[product-name].md` for a created or revised strategy, or `product-strategy-review-[product-name].md` for a review.

## What good looks like

Success is better-supported choices and useful criticism, not more sections, longer output, or more recommendations. In practice:

- Sparse input leads to focused questions or a provisional draft, not a fabricated strategy.
- A polished but unsupported strategy is challenged on its evidence.
- A strong strategy gets few or no recommendations.
- An internal platform is not forced into commercial growth or moat language.
