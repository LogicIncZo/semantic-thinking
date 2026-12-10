---
layout: post
title: "The Average Is the Outlier: OpenAI Counts a ChatGPT Query and Publishes the Median"
date: 2026-12-10 06:00:00 +0000
permalink: /:year/:month/:title/
description: "On December 9 OpenAI published its first per-query energy and water report: 0.33 Wh median, 2.9 Wh average, 0.002 mL of data-center water at the median. The headline is the median, the bill is the average, and the 0.1% sample covers four-fifteenths of one month. Golden circle, ladder of abstraction, decision matrix and assumption audit."
tags: [semantic-thinking, golden-circle, ladder-of-abstraction, decision-matrix, assumption-audit, first-principles-thinking, openai, chatgpt, codex, ai-data-centers, ai-power, data-center-water, ai-disclosure, sustainability]
published: true
---

On December 9, OpenAI published its first study of what one ChatGPT or Codex request costs in electricity and water.[^1] It is a real disclosure, and a good one. It is also the first object that lets us audit the sentence every AI lab has been trading since June 2025: "one query, about one-fifteenth of a teaspoon of water."

The report assigns a cost to real July 2026 prompts using data-center records, covering each request's full path — multi-step reasoning, searches, image and audio — plus cooling and idle equipment.[^1] The headline figures:

| Measure | Median | Average | 90th percentile |
|---|---:|---:|---:|
| Electricity | 0.33 Wh | 2.9 Wh | 2.7 Wh |
| Water at the data center | 0.002 mL | 0.97 mL | 1.0 mL |
| Water for generation, counting hydro (US sites) | 0.91 mL | 11 mL | 11 mL |
| Water for generation, excluding hydro (US sites) | 0.55 mL | 5.7 mL | 4.9 mL |
| Emissions (US sites) | 0.15 g CO₂e | 1.5 g | 1.5 g |

Two facts matter more than any single cell. The average is 8.8 times the median and sits *above* the 90th percentile — a long tail where a few agentic Codex runs drag the mean. And data-center water is four hundred times smaller than grid water: 0.002 mL against 0.91 mL at the median. Which you quote decides which system bears blame — the cooling tower or the state's grid.

## Golden Circle: Whose Purpose Is the Number?

**Why.** OpenAI is answering a UN rights complaint filed December 1 by ClientEarth and Leitmotiv over its emissions and water, and a Hawley bill introduced the same day as this post — a one-year freeze on AI data-center construction unless projects pay utility costs, compensate landowners, hold hearings, disclose incentives and drop NDAs.[^2][^3] The complaint asks what OpenAI must disclose; a per-query figure is the cheapest answer only OpenAI can produce. Its tagline — first to publish both data-center and power-plant water — aims at the gap ClientEarth names.

**How.** Sample 0.1% of July requests on Google Cloud, Azure and CoreWeave — just over a quarter of inference compute; measure hourly GPU draw; allocate by active tokens to monthly site energy; add facility overhead; use provider water records and, for the grid, modelled power-plant water by US site. Codex is up-weighted for under-sampling.[^2][^4]

**What.** A table of three statistics per measure. **Alignment check:** the "what" is honest and decomposable; the "how" is plausible but not reproducible — the report says data and code were not released to the outside reviewer who checked it. The "why" is defensive first, informative second. That ordering is not a conspiracy; it is a reply. The question is which statistic the reply will put on the cover.

## Ladder of Abstraction: Climbing From One Query to the Cost Curve

| Level | OpenAI's frame | The same report, read against it |
|---|---|---|
| One request | 0.33 Wh, a sesame seed of water | Mostly the cheap 90% of traffic |
| The user | "a small number of demanding requests raise averages" | Codex work, now the labs' fastest-growing class |
| The industry | "estimates depend on boundaries" | API traffic and training are outside the boundary |
| The scarce resource | water, or coal at the power plant | which utility and which basin the site draws on |

The descent is the report's strength: the abstraction has a measurement underneath it. The climb is where it stops. Per-query energy fell 27% from March to July even as requests cost *more* tokens. What matters is energy per request × requests per task × tasks, and only the first is published; training (2.43 Wh, which OpenAI calls an *upper bound*), API, construction and chips sit outside.[^1][^6] That is how a per-query figure stays accurate while missing a complaint about the buildout.

## Decision Matrix: Which Number Should the Reader Use?

Three legitimate statistics, and no guidance on which is for what. That omission is the policy.

| Use | Median | Average | 90th percentile |
|---|---|---|---|
| Public argument about "a ChatGPT query" | ✅ best — typical user | ❌ exaggerates 90% of traffic | ⚠️ credible, but a power-user claim |
| Data-center siting and utility load | ❌ understates total | ✅ best for aggregate demand | ⚠️ partial; misses concurrency |
| Grid capacity and water planning | ⚠️ per-request is the wrong unit — use MWh | ✅ closest to a total-load input | ⚠️ spikes matter, but schedules, not requests, drive peaks |
| Pricing inference | ❌ | ✅ mean cost per request | ⚠️ tiers matter more |
| Honest answer to "what does AI use" | ✅ with range | ✅ with caveat | ✅ with caveat |

The reading: median for consumers, average for the grid, never either alone. OpenAI leads with the median and a TV comparison ("15 seconds"); most coverage ran the median — right for the consumer question, useless to a planner. The distribution is not a failure; publishing it is the fix. But a report that lets a lab cite 0.33 Wh and a plaintiff cite 2.9 Wh has resolved nothing; it has made the dispute visible.

## Assumption Audit: What the Transparency Rests On

| # | Assumption | Category | Load | Confidence | Testability |
|---|---|---|---|---|---|
| 1 | "A query" is the right unit of accountability | Definitional | Breaks the report | Low | Hindsight |
| 2 | Active tokens track each request's true energy | Causal | Metrics shift | Medium | Expensive |
| 3 | Provider water averages match the sites that served the traffic | Factual | Headline wrong | Low–Medium | Cheap |
| 4 | July's request mix represents the year | Continuity | Picture moves | Low | Cheap, next year |

**Keystone: #1.** The numbers are per *request*, but AI's footprint is decided by *which requests* and *who serves them*. The 0.33 Wh median is true of July at 27% of one company's fleet, not of "AI." #2 is the layer under it: if tokens misallocate energy between a search call and an agent's tool loop, the Codex up-weighting drives the tail, and the error lands where the policy fight is.

## First Principles and the Missing Boundary

Strip it down. Electricity is power × time, bought at a site in megawatt-hours, not watt-hours per prompt. Water is evaporated in cooling or withdrawn upstream — the first in a data center, the second in the state's water plan. OpenAI measures the first on provider records; for the second it models, and 0.91 mL covers US sites only.[^5] It gives no total. Per-query for the user, per-site for the regulator: both figures sit below the older 3 Wh anecdote and above "a sesame seed," and the report's table shows the gap.

## What the Frames Converge On

The golden circle says the purpose is defence, and the defence works. The ladder says the report measures what labs can cut and omits what raises totals. The matrix says quote a range, use the median for consumers, ignore per-query units when regulating. The audit says the keystone is the unit.

A lab can win the per-query argument and lose the per-site one. OpenAI's next report should publish totals and the grid assumption; on the Georgia site it has promised to build and operate itself, the reader gets the table this one avoided — hours, megawatts, and a basin with a name.

---
[^1]: https://openai.com/index/how-much-water-and-electricity-does-ai-use
[^2]: https://www.wired.com/story/openai-power-users-water-and-energy-use/
[^3]: https://www.hawley.senate.gov/hawley-introduces-ai-data-center-moratorium-bill-to-protect-american-families
[^4]: https://www.clientearth.org/latest/press-office/leading-ai-company-openai-faces-legal-action-over-climate-impact
[^5]: https://groundtruth.day/news/openai-publishes-july-per-query-water-and-electricity-estimates.html
[^6]: https://watershed.com/blog/openai-emissions
