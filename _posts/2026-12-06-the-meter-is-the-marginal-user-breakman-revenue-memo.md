---
layout: post
title: "The Meter Is the Marginal Customer: OpenAI Puts Revenue Ahead of Users and Admits the Free Tier Was Never the Product"
date: 2026-12-06 06:00:00 +0000
permalink: /:year/:month/:title/
description: "On December 3 OpenAI's president told staff that revenue, not weekly active users, is now the top metric — a day before sources told the WSJ revenue had plateaued near $50 billion, close to 20% short of target. Meanwhile ChatGPT Ads hit a $3 billion annualized run rate off Cyber Monday. Four frames on a company that stopped measuring people it never charged and started measuring the people it does."
tags: [semantic-thinking, ladder-of-abstraction, inversion, assumption-audit, analogy-transfer, openai, chatgpt, revenue, advertising, ai-business-model, ipo, free-tier]
published: true
---

On December 3, OpenAI president Greg Brockman told staff that revenue — not weekly active users — is now the company's primary metric. Word of the memo reached reporting the same week: more than 1.2 billion people use ChatGPT weekly, the majority on the free tier, and the free and cheaper Go plans "are not going away"; ads and conversion to paid subscriptions are how the company will make them pay.[^1] The next evening, the Wall Street Journal reported, citing sources, that OpenAI had ended November at roughly $50 billion in annualized revenue — about where it sat two months earlier and close to 20% below its internal fourth-quarter target — after a muted debut for GPT-6.2.[^2] On December 4, CFO Sarah Friar said ChatGPT Ads had reached a $3 billion annualized run rate on the strength of Cyber Monday, while cautioning that one shopping day is no steady pace.[^3] Friday's market did the arithmetic: Nvidia fell 7.8%, AMD 8%, CoreWeave 12%, the Nasdaq 2.4%.[^4]

Four frames on the memo, the plateau and the ad run rate.

## 1. Ladder of Abstraction: From a Memo Line to a Definition of the Customer

**Down.** A memo subject line; a number that didn't move; a $3 billion run rate built on one Tuesday; four tickers that fell on Friday. **Middle.** A metric change is a definitional act. Until December 3, "1.2 billion weekly users" was a sentence about reach; after it, reach is evidence for a different argument — reach is inventory. The plateau is the other half: at about 6% of $50 billion, ads are a rounding error reported as a growth engine.[^8] **Up.** The pattern predates the industry. A company discovers the metric it can manage directly, revenue per active account, only after the metric it fronted stops helping it raise money. Social platforms sold monthly active users for a decade; once their bases saturated, they pivoted to average revenue per user and the ad model arrived to rescue the growth story.

**The abstraction that fits:** a metric is a customer relationship stated as a number. "Weekly active users" says the product is a utility. "Revenue" says it is a business. "Ads" says the customer is the advertiser and the user is distribution. **Best level for action:** the middle, where a user decides what they are to the platform — and whether the free plan is a kindness or an inventory line.

## 2. Inversion: How to Guarantee the Free Tier Becomes the Worst Value in the House

**Goal:** a free product that funds itself without turning ads into the product. **Invert it:** how would you guarantee failure? Make paid tiers cheaper per unit than free, so only the unlucky pay. Give free users the loudest model, so the tier boundary is a speed dial and the ad surface must grow to keep pace. Let 24-hour automation run free, so per-session cost is unbounded before the first dollar. Report one revenue figure, so nobody can ask which cohort is margin-negative. Then price ads against commerce intent — shopping, checkouts, agents — and treat every other query as unsellable. The last two are in this week's product news: automation now counts against the shared Plus/Pro pool, and sponsored business agents are the inventory on sale.[^5][^6]

Negate them. Cap free automation, not free chat: a long agentic run costs orders of magnitude more than a typed question, so the guard should follow the cost curve. Publish per-tier contribution, because a 6% ad share is either a growth story or a subsidy story. And, the one OpenAI didn't invert, pick a metric that prices the user rather than the advertiser, so a free session doesn't quietly become someone else's inventory.

The self-inflicted failure here is timing: the memo went out hours before December 4 reported revenue 20% short.[^1]

## 3. Assumption Audit: What the $50 Billion Plateau Claims to Prove

| # | Assumption | Category | Load | Confidence | Testability |
| --- | --- | --- | --- | --- | --- |
| 1 | Price held while volume stalled, so revenue is a demand signal | Causal | Breaks "growth ended" | Low | Cheap, rarely done: revenue is price × volume |
| 2 | The 20% shortfall is the company's own target, not a consensus forecast | Definitional | The "miss" is defined by the subject of the report | Medium | Cheap, but board numbers are private |
| 3 | Ads can scale to $53 billion by 2029 without degrading the free product | Causal | Underpins the ad pivot | Low | Only hindsight |
| 4 | Free users are a conversion pipeline, not inventory | People | Underpins the "free stays free" reassurance | Low | Hindsight only |
| 5 | The memo was a strategy shift, not a message to reassure investors | Continuity | Determines whether the plateau is news or the memo is | Medium | Observable in the next quarter |

The keystone is **#1**. If OpenAI cut prices in October to compete with Anthropic, as Steve Eisman suggests, a flat revenue line with rising usage may mean *more* service delivered, not *less* demand.[^7] A flat revenue number under falling prices, reported by the company that chose which metric to lead with, is not an accounting error; it is a selection effect. Every outside reading of "OpenAI is stalling" rests on price having held, the one thing the WSJ sourcing cannot confirm. The cheapest test is an ARPU series for the same two months.

## 4. Analogy Transfer: What Cable Learned When It Sold the Set-Top Box

Cable TV ran the advertising-platform cycle inside one industry, and it has the cleanest mechanical analogue. Early cable was "television, only better": the customer was the viewer, the product was access. Then came regional sports fees and the set-top-box rental — the customer became the operator, the product became willingness to pay again for hardware needed to watch what one had bought. OpenAI's analogue is not the ad; it is the set-top box, a charge on the last step to the product. The deep structure maps: a platform monetises the same customer twice through the distribution layer, the charge is invisible in a flat headline price, and it works only because leaving costs more than staying.

The disanalogy is the interesting part. Cable had the last mile and a regulator that allowed the rental; OpenAI has a rival selling the same service cheaper, and open weights from labs abroad at a fraction of the price.[^7] The set-top box had no substitute running on your own television. An API does.

## What the Frames Converge On

Four frames converge. The ladder says a metric change is a change in who the customer is. Inversion says the cheapest route to a revenue metric is billing those never expected to pay. The audit says a $50 billion plateau cannot tell less demand from lower price. The cable analogy says the mechanism is old, and that what protects the marginal customer is not goodwill but somewhere else to go. OpenAI's revenue is real; its growth is contested by its own numbers. What is undisputed is the memo's decision: it has stopped measuring the people it doesn't charge and started measuring the ones it is about to. That is a fair statement of the deal. The honest free tier is one that knows it is being sold — and the memo says so, which two years of "1.2 billion weekly users" never did.

---
[^1]: https://mlq.ai/news/openai-tells-staff-revenue-not-weekly-users-is-its-top-metric
[^2]: https://www.cnbc.com/2026/12/04/openai-revenue-target-wsj.html
[^3]: https://www.adweek.com/media/chatgpt-ads-hit-a-3b-run-rate-as-openais-growth-stalls
[^4]: https://www.facebook.com/100094611364069/videos/openai-just-missed-its-own-revenue-target-and-ai-stocks-paid-for-it-the-wsj-repo/2145634189383486
[^5]: https://www.instagram.com/reel/DgkxInFhWr9
[^6]: https://www.linkedin.com/pulse/taglines-52-dario-takes-lead-ai-slowdown-japan-law-dow-darren-boey-bko0c
[^7]: https://finance.yahoo.com/technology/ai/articles/steve-eisman-warns-openai-growth-085348973.html
[^8]: https://www.adweek.com/media/chatgpt-ads-hit-a-3b-run-rate-as-openais-growth-stalls
