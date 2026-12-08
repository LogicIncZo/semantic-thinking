---
layout: post
title: "The Dial Is the Disclosure: OpenAI and Anthropic Publish Their Progress and Spend a Week Arguing Over What It Means"
date: 2026-12-08 06:00:00 +0000
permalink: /:year/:month/:title/
description: "OpenAI proposed a shared loss-based speed limit on November 30 and published its perplexity curve; on December 4 Anthropic published its own, showed with OpenAI's numbers that a loss cap would have blocked the stronger model's inferior predecessor, and anchored the real measure in its own internal index. METR finds loss falling 4–10× faster this year with no matching benchmark jump; Google's DeepMind chief calls the self-improvement loop already here; Amodei wants a statutory clock. Five frames on a speedometer neither lab will submit to being driven by, and an authority nobody has named."
tags: [semantic-thinking, nietzche-ladder, inversion, decision-matrix, assumption-audit, ladder-of-abstraction, openai, anthropic, google-deepmind, ai-safety, ai-governance, pretraining-loss, recursive-self-improvement, metr, pacing-the-frontier]
published: true
---

On November 30, the fourth anniversary of ChatGPT, OpenAI published "People must remain in control of the future": evolving limits on how smart superintelligence becomes relative to people, and safeguards demonstrated before each capability threshold is crossed. Its yardstick was perplexity, "our closest approximation of model IQ", with monitorability as the test for the first threshold — and no number, timeline or enforcer.[^1] Eight days earlier, chief scientist Jakub Pachocki had published "Perplexity and Intelligence": five years of OpenAI's log-perplexity on a fixed held-out codebase set, from about 0.99 at GPT-3.5 to below 0.8 at GPT-6.2 Astra, plus an invitation for labs to agree common limits.[^2]

On December 4, Anthropic's chief science officer Jared Kaplan answered with "Measuring model capabilities for pacing the frontier": Anthropic's own loss curve, Claude 1 to its most capable internally deployed model, and the case that a cap on loss alone cannot pace the frontier.[^3] On November 24, METR estimated the same series falling four to ten times faster since early 2026 than in 2022–2025, with no matching benchmark jump and three readings, no consensus.[^4] On November 29, DeepMind chief Koray Kavukcuoglu told the FT that recursive self-improvement drives Gemini's recent leap and pace — while Google publishes no curve to check it against. OpenAI's CEO and Anthropic's CEO took opposite sides of one fight: Amodei asked Congress for a statutory pause; a San Francisco suit says the labs already agreed to slow down.[^6][^7]

Five frames on a speedometer two labs published and neither will submit to. The headline is not where the needle sits but who will read it.

## 1. Nietzsche Ladder: The Camel, the Lion, and the Dial

**Camel.** The burden is real. Loss on a fixed held-out set is smooth, mostly monotone, and falls long before capability shows up — a speedometer, not a crash report. Naming a yardstick in public is an old safety duty; loss is the only pre-capability signal labs publish.

**Lion.** But who drew the axes? Capability already appeared at 0.8 log-perplexity; the next window is 0.68 to 0.7 — the line sits behind the traffic.[^2] The tablets say "measure", not whose ruler. A cap computed on a private set and checked against the lab's own observations is a certificate, not a sensor.

**Child.** Yes: the writer cannot be the reader. But "no single number" collapses too fast into "no number at all," and a race with no number belongs to the loudest. Keep the Camel's discipline — write the number down — and take the Lion's point: write it where a stranger can recompute it. What can be shared is a fixture: one frozen set, one harness, owned by a body with no model to sell, the developer blind until publication. The week gave a weaker version: two rivals published the *inputs* to their own case.

## 2. Inversion: How to Guarantee a "Speed Limit" Slows Nothing

**Goal:** a limit that binds where the risk lies. **Invert it:** let each lab pick a proxy that goes flat after RL, so capability grows under the line. Kaplan used OpenAI's numbers: GPT-4.5 had the *lower* loss, 0.876, and scored 137 on Anthropic's index, under o3's 149 at 0.902 — so a loss cap, he wrote, "would have blocked GPT-4.5 before it blocked o3."[^3] Then, having proved it, decline to run the test on your own models — the week's sharpest self-inflicted inversion. Leave enforcement to the lab, since neither proposal names an outside party.[^1][^3] Negate them: put the frozen set outside, plot loss and capability on one curve, and treat a limit not run on the proposer's own model as a review.

## 3. Decision Matrix: Nothing on the Table Is a Limit Yet

**Options:** (A) OpenAI's November 30 proposal — evolving caps on capability relative to humans, perplexity plus other evaluations, no number until a threshold is set;[^1] (B) Kaplan's multi-metric regime — loss, an Epoch-style capability index, monitor-evasion tests and AI-accelerated-R&D tracking;[^3] (C) Amodei's statutory speed limit — 60–90 days before a frontier model may help build its successor, extendable by a qualified agency, plus a regulator able to block models that cross capability thresholds without matching safety gains;[^6] (D) an evaluator-held fixture — one frozen set and harness, outside the labs, scored blind.

| Criterion (weight, %) | A — OpenAI caps | B — Anthropic regime | C — Amodei clock | D — outside fixture |
| --- | --- | --- | --- | --- |
| Specifies who checks it (30) | 2 — "shared standards", no body[^1] | 3 — "embedded" evaluators, chosen by the lab | 6 — "qualified agency", unnamed, not enacted | 9 — the evaluator |
| Binds a faltering competitor (20) | 2 — voluntary[^1] | 2 — norms plus data | 8 — if a law passes | 5 — depends on adoption |
| Tracks capability after RL (20) | 3 — loss plus evaluations | 9 — capability index and audits | 7 — thresholds, not the metric | 9 — measures outcomes directly |
| Portable today, not in 2027 (15) | 3 | 5 | 4 — proposal, no bill | 7 — a fixture could be built now |
| Cheap to verify (10) | 5 — one lab's number | 5 — multi-source, own index | 8 — a date is a date | 4 — costly to maintain |
| **Weighted total** | **2.9** | **4.95** | **6.65** | **7.45** |

**Sensitivity.** Drop "who checks it" to 10 and raise "cheap to verify" to 30: C leads at 7.4 against D's 6.8. Weight "binds a faltering competitor" at 40 and "who checks it" at 10 instead: C wins at 7.8 to D's 6.6. Amodei wants a *law* because voluntary limits fail;[^6] subscribers suing in San Francisco say the labs already agreed to slow down.[^7] Between them sits the only stable position: the limit comes from outside, and its evidence is not the mover's own. Amodei's clock alone would have changed this year's training: it says in advance that this week's model cannot touch next week's research; a loss cap says only "not below this number."

## 4. Assumption Audit: What "Speed" Has to Mean

| # | Assumption | Category | Load | Confidence | Testability |
| --- | --- | --- | --- | --- | --- |
| 1 | Loss falling faster than benchmarks means capability will follow | Causal | Sets the urgency of any cap | Low — METR names three readings and no consensus[^4] | Within months: do ECI scores bend |
| 2 | Each lab's loss is comparable in level | Definitional | Would let one number bind two labs | Low — Kaplan says only shapes compare[^3] | Already contradicted |
| 3 | A cap with no numeric threshold or enforcer binds | Continuity | Determines whether November 30 was a commitment | Low | Observable in January |
| 4 | Self-improvement is already driving the frontier | Causal | Grounds Amodei's clock and Kavukcuoglu's claim[^5][^6] | Medium — a lab claim, not a measured loop | Partly: compute share under agents |
| 5 | Safer models can wait without being overtaken | People | Makes any pause rational for the firm | Low | Hindsight |
| 6 | The "bend" since early 2026 is real progress, not overfitting | Continuity | If false, the whole debate is about an artifact | Medium-low | Cheap: fresh held-out data |

The keystone is **#1**. If loss leads, the curve is a delayed alarm and every month of unsupervised RL runs past the klaxon; if benchmarks are right, a loss cap constrains nothing. The labs would legislate on a variable METR cannot settle, and neither proposes the test that would. Note what the other rows share: four are about the instrument, one about the competitor, none about the public. Nobody in the papers is asking who besides the lab and its rival has standing — the consumer, the researcher, the regulator.

The sharpest audit this week was Kaplan's, run on someone else's models. GPT-4.5, with the better loss, scoring 137 against o3's 149, shows loss does not order capability — that alone should disqualify it as a sole threshold. But his fix is not "use our index instead": AECI, per his own footnotes, is noisier than loss, depends on which benchmarks are included, has saturating components, and can be gamed in both directions. GPT-4o and o1, at near-identical loss, score 127 and 142.5 because the gap opens after pretraining. Both measures are honest instruments; only one can be recomputed by a stranger.

## 5. Ladder of Abstraction: From a Bend to a Constitution

**Down.** Claude 3.5, 3.6 and 3.7 Sonnet at near-identical pretraining loss, with AECI climbing 130 to 133 to 140 — three capabilities, one loss.[^3] **Middle.** A metric cap is a constitution: threshold, instrument, authority to stop. Loss is the instrument; Amodei's clock is authority with no instrument — 60–90 days, an unnamed agency, no threshold it acts on.[^6] **Up.** The question is not how fast a model gets smarter but who reads the dial — and whether the person clearing the number is the person whose model produced it. A limit defined and read by the regulated party is not a speed limit; it is a self-assessment with a ceiling attached.

The action is on the middle rung: who holds the instrument.

## What the Frames Converge On

The ladder says a metric is a ritual, and rituals need a referee. Inversion says the rabbit should not hold the stopwatch, and Anthropic's figures show a loss cap does not bind — and the fix it offers, its own index, is a scale no outsider can build. The matrix ranks Amodei's clock first because it names an outside authority, a fixture second because it moves the checking outside the lab. The audit says it all rests on one unsettled claim.

Two labs publishing once-secret curves is a concession; the harder question is what it buys. The week's narrow proof: the labs now argue in public over the same facts — the only check on a number whose author is its subject. Every frame lands on the same office: a referee with nothing to sell. The test is not January's run. It is whether a third lab matches the disclosure, Google explains its loop, and an institution that owns no model takes custody of the frozen set and the log before the race settles what "fast" is allowed to mean — and who is allowed to say the dial is read wrong.

---
[^1]: https://iacompa.com/news/openai-superintelligence-limits-people-control-future
[^2]: https://thesuperintelligencenews.com/articles/metr-pretraining-loss-falling-seven-times-faster-since-early-2026-openai-perplexity-data-november-24-2026
[^3]: https://kivorent.news/stories/anthropic-kaplan-pretraining-loss-curve-pacing
[^4]: https://metr.substack.com/p/2026-11-24-interpreting-a-recent-acceleration-in-pretraining-loss
[^5]: https://clashreport.com/world/articles/kavukcuoglu-deepmind-ai-self-improvement-2osaydd6cy3
[^6]: https://www.economictimes.indiatimes.com/news/international/business/anthropic-ceo-amodei-outlines-plan-to-put-speed-limit-on-ai-improving-itself/articleshow/136310580.cms
[^7]: https://devtom.co.ke/blog/the-ai-slowdown-lawsuits-whats-being-claimed-and-whos-involved
