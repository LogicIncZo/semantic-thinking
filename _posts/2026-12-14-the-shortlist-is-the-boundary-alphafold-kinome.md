---
layout: post
title: "The Shortlist Is the Boundary: AlphaFold Kinome Draws the Line Between a Prediction and a Discovery"
date: 2026-12-14 06:00:00 +0000
permalink: /:year/:month/:title/
description: "On December 10, Google DeepMind and EMBL-EBI put 154,683,151 AlphaFold Kinome predictions into the AlphaFold Database: for six species, a ranked shortlist of which kinase may add a phosphate tag to each protein site. The headline is 'top 12 versus top 33', but the top-10 hit rate is 47%, the weights stay home, and the licence stops at non-commercial use. An analogy with search engines, an assumption audit, an inversion, a Golden Circle and a ladder of abstraction on what ships and what stays behind."
tags: [semantic-thinking, analogy-transfer, assumption-audit, inversion, golden-circle, ladder-of-abstraction, google-deepmind, alphafold, kinase, structural-biology, drug-discovery, open-data, science-ai]
published: true
---

On December 10, 2026, Google DeepMind announced AlphaFold Kinome, built on AlphaFold 3, and released it with EMBL-EBI: 154,683,151 ranked kinase–site predictions covering 548,045 phosphorylation sites and 1,303 kinases across six species — human, mouse, fruit fly, nematode worm, budding yeast and fission yeast — inside the AlphaFold Database.[^1] The gap it addresses is real: for more than 95% of known phosphorylation sites, DeepMind says, nobody knows which kinase adds the tag. It ranks every candidate kinase for a site and attaches a confidence tier: a 372-enzyme search becomes a shortlist for the lab.

The published numbers are decent and narrower than the coverage. On 617 held-out human sites against 372 serine/threonine kinases, the known kinase had a median rank of 12 (peptide screens: 33), with 47% top-10 accuracy; for the highest-trust tier the median rank is 5.[^2] Trained only on human and mouse data, it ranked the true kinase at a median of 4 of 109 in fission yeast, and a live experiment switching off the yeast kinase Ark1 found 16 dependent sites, 11 previously unannotated.[^2][^3] It is a preprint. Weights and code stay at DeepMind until peer review. Tyrosine kinases — the drug-target class — are not in it. Every output is a hypothesis, not a measurement.

## Analogy Transfer: A Ranked List Is a Search Result

Strip the biology and the problem is familiar: thousands of candidates, a handful of true causes, a cheap proxy for fit, and expensive verification. A chess engine does not hand you the winning move; it orders moves and scores each line so you know how much to trust the order. Medicine did it with evidence grading: a ranked recommendation plus an explicit "insufficient evidence" grade.

DeepMind made the right transfer: an ordering plus a trust tier, with the Very Low tier designed as an abstention, and low trust reported to correlate with noisy mass-spec detections.[^1] It breaks at the unit of payoff. Twelve chess moves take seconds to check; one kinase candidate costs days. Cutting 33 to 12 saves two-thirds of a screen, not two-thirds of the error — at 47% top-10 accuracy, about half of shortlists still hide the true kinase.

## Assumption Audit: What "Predictions Scientists Can Trust" Rests On

| # | Premise | Category | Load | Confidence | Testability |
|---|---|---|---|---|---|
| 1 | The 95% unknown-kinase gap is the binding constraint | Definitional | High | The field agrees[^1] | Moderate: a lab-cost study |
| 2 | A top-12 shortlist means fewer validated experiments | Causal | Breaks the pitch | Untested outside DeepMind | Expensive: outside labs, real assays |
| 3 | The held-out benchmark generalises | Factual | Breaks | One split, one group, preprint[^2][^3] | Needs an independent benchmark |
| 4 | Yeast transfer proves learned 3D physics | Causal | High for "across evolution" | Suggestive, self-reported | Moderate: the Ark1 assay is a start |
| 5 | Confidence tiers are a usable abstention signal | Causal | Medium | Correlates with noise[^1] | Moderate |
| 6 | Non-commercial openness is sufficient | Continuity | Medium | True today | Cheap: read the licence[^4] |

The keystone is row 2. Every number in the release is a ranking metric on curated pairs; none shows that a lab holding a top-12 list spends less than one holding a top-33 list. That experiment cannot be run on a GPU. Row 4 is the release's strongest scientific claim and its weakest evidence: the live-cell confirmation came from collaborators inside the paper. Row 6 is the deliberate carve-out — predictions are CC BY-NC, not the database's usual CC BY 4.0, so researchers get the map and commercial labs must ask.[^4]

## Golden Circle: The Why Is a Virtual Cell

**Why.** The stated goal is a virtual cell: how molecules work together as an integrated living system. AlphaFold gave the static parts; signalling is the layer structures cannot show. That is why the fission-yeast test matters — an organism a billion years from mammals shows the model learned transferable chemistry.

**How.** Freeze the AF3 trunk, add adapters trained on about 15,000 curated kinase–substrate pairs plus self-training, model kinase, full-length substrate and cofactors together, and publish a pairwise probability and a site trust score that says when to abstain.

**What.** 150 million+ predictions for six species in the AlphaFold Database under CC BY-NC, weights withheld, and a Gemini-powered Antigravity skill to combine it with expression, localisation and genome data.

The What does not deliver the Why to anyone who wants a seventh species or a company that needs a kinase target. "Look, don't build" is a coherent research-sharing posture and an incoherent innovation policy. The Antigravity pathway also lands exactly where Isomorphic Labs — DeepMind's sister drug-discovery company, which supported the work — lives.

## Inversion: What Would Make the Release Useless Without Being Wrong?

- Let "very high trust" circulate as a finding. The database's FAQ says a probability of 0.8 is not an 80% chance of tagging;[^4] that sentence has to travel wherever the rankings do.
- Lead with "top 12 versus top 33" and bury the 47% top-10 rate.
- Let "non-commercial" become "not for you" for every start-up and public-sector lab in countries that cannot buy a licence.
- Let the only independent evaluators be the group with the model and the data.
- Market the Very Low tier as a prediction instead of a refusal; then users learn to discard the honest part of the system.
- Leave tyrosine kinases off the roadmap while the drug-industry interest is entirely there.

The guards are cheap: post the hit rate wherever the rank appears, publish outside benchmarks before the weights, name a commercial licence route and its price, and state the roadmap.

## Ladder of Abstraction: From 154 Million Rows to the Rules of Science

**Bottom:** 154,683,151 kinase–site pairs with a rank and a tier. A researcher finds AURKB first for p53 serine 183 and decides whether one experiment settles it.

**Next:** a method — reuse the structure trunk, adapt it, read the interface — that drops a hypothesis from weeks of screening to a click.

**Next:** a boundary. Predictions ship; weights stay; the licence stops at research; the agent is Google's. That boundary is the product.

**Up:** a pattern. The lab computes all the connections, ships the list, keeps the engine. Mathematics automated this way last weekend; signalling now. The community gets a large answer; the lab keeps the next question.

**Top:** what kind of public good is a prediction? A structure is useful to anyone who looks. A shortlist is useful only if someone can afford to act on it — and that ability is unevenly distributed.

## What the Frames Converge On

The Golden Circle shows the ambition is real and the shipped object stops short of it. The assumptions show where promotion outruns evidence: ranking accuracy is measured, experiment reduction is not. The analogy shows that a shortlist carries value proportional to its posted precision. Inversion produces the one guard that matters: publish the hit rate with the rank.

The ladder explains why the release matters anyway. DeepMind is no longer predicting shapes but publishing a causal skeleton of the cell that only it can extend. That posture is defensible if the boundary is stated as clearly as the science: these are rankings, the model is theirs, the validation is yours, and 47% is the number to remember when you read "top 12".

[^1]: https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/
[^2]: https://www.marktechpost.com/2026/12/13/google-deepmind-alphafold-kinome-kinase-signaling-predictions/
[^3]: https://hol.org/blog/alphafold-kinome
[^4]: https://i10x.ai/news/alphafold-kinome-kinase-predictions-alphafold-database-p53-check-license
