---
layout: post
title: "The Explanation Is the Pressure: Eight Companies Urge a Crypto Migration Without Saying What They Found"
date: 2026-12-03 06:00:00 +0000
permalink: /:year/:month/:title/
description: "On December 2, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle backed a US government call to accelerate the move to post-quantum cryptography — two days after Anthropic's lattice papers said today's standards are not threatened. Four frames on a consensus that cites a finding and withholds it."
tags: [semantic-thinking, golden-circle, assumption-audit, first-principles-thinking, nietzche-ladder, anthropic, openai, cloudflare, cryptography, post-quantum, cryptography-policy, nist]
published: true
---

On December 2, the Office of the National Cyber Director, the National Security Agency and CISA jointly urged organisations to move to NIST's post-quantum cryptography standards "before outdated systems can be exploited." The same evening, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle published a seven-sentence statement endorsing that guidance and saying they were "working to support organizations and governments in implementing this change across the internet."[^1][^2] Cloudflare chief executive Matthew Prince added: "Do not ignore this. Do not underestimate it… it is urgent to move encrypted systems to post-quantum (maybe more appropriately called post-AI) standards," while conceding he could not give the details yet.[^3] Bitcoin briefly fell about 10% to around $55,300.[^3]

Two days earlier, Anthropic had released four lattice-cryptography papers, and the independent Cryptography Incident Review Group (CIRG) had read drafts. On the two NIST standards the papers concern — ML-KEM and ML-DSA — the group's assessment was blunt: the new quantum attack needs "vastly more computation than the best previously known attacks," which are themselves out of reach; the scale is "galactic."[^4] Anthropic itself said the results "do not have practical, real-world consequences for today's security systems."[^3] The government statement's own assessment calls the discoveries "do not present an immediate and widespread threat" — while "some cryptography currently in use" is named.[^1]

So the story is not a broken padlock. It is a coalition, a deadline-shaped urgency, and a disclosure that cites what it will not describe. Four frames on what that combination is actually doing.

## 1. Golden Circle: Why Would a Lab Say "Move Now" and "Nothing Is Broken"?

**Why:** not "quantum computers are coming" — that is the inherited reason, and it has justified cautious migration for a decade. The new reason is that AI has become a *cryptanalysis tool*, and its output no longer fits the labs' ability to promise the public that the maths behind their systems holds. When the producer of the capability says its own field may not be able to vouch for today's assumptions, the honest response is to build systems that can change assumptions quickly.

**How:** the mechanism is speed and coordination, not panic. The government set the tone in June with Executive Order 14412 on cryptographic attacks and has now accelerated it; the companies supply the same advice CIRG gave — switch to PQC, prefer the highest security level, hybridise, design for agility.[^1][^4] The companies are not offering a new standard; they are lending the weight of eight market gatekeepers to a migration they each must perform anyway.

**What:** a joint statement, a set of roadmaps, and the promise to help migrating organisations. No new algorithm, no published finding beyond Anthropic's papers, no cost estimate for what "as soon as possible" means for an Indian bank, a telco or an identity system.

**Alignment check:** the What lags the Why. A migration message with no inventory, no scope, no timeline and no named threats is a signal — and a signal costs nothing to send. Whether it is a working plan will be visible only in what Google, Microsoft, Cloudflare and the rest publish in the next quarter. The probably-real Why — "we cannot certify the old assumptions; shorten the window in which we depend on them" — is better stated plainly than wrapped in urgency.

## 2. Assumption Audit: The Consensus Is Not the Evidence

| # | Assumption | Category | Load | Confidence | Testability |
|---|---|---|---|---|---|
| 1 | A finding exists beyond Anthropic's published lattice papers | Factual | Breaks the "urgent" framing | Low — nobody has shown one | Expensive; only disclosure can settle it |
| 2 | Speeding migration does more good than confusion does harm | Causal | Breaks the recommendation | Medium — CIRG agrees, on narrower grounds[^4] | Cheap: watch renegotiation and protocol churn |
| 3 | Eight signatories share the same reason | People | Degrades the message's information content | Low — a coalition statement is a veto-free common denominator | Cheap: compare each company's own roadmap |
| 4 | "Some cryptography currently in use" means RSA, elliptic curves or deployed PQC | Definitional | Sets whether anything on the internet is exposed | Low — the statements never say[^1][^3] | Expensive |
| 5 | The public reading it needs to act *now* rather than plan | Continuity | Breaks the choice of "urgent" over "accelerate" | Medium — market shock says the ambiguity travels faster than the caveat | Cheap: look at who ran to sell quantum exposure |

The keystone is #1, and #4 determines its damage. If "some cryptography currently in use" is the RSA and elliptic-curve suites already being phased out, then faster migration is prudent housekeeping and no crypto asset, no payment rail is newly exposed. If it is a deployed post-quantum scheme, the urgency is justified and CIRG's "no practical impact" cannot be the final word. Nobody outside a briefing room knows which, and the statement leaves the scope exactly vague enough that both readings survive it. **Cheapest test:** CIRG — independent reviewers who have the papers — asked for exactly this: what Anthropic tried, what resisted, and how much effort each attempt took.[^4] A version of that disclosure matters more than eight signatures.

## 3. First Principles: Cipher Agility Costs Money Before It Buys Safety

Strip the products. Cryptography is a bet that reversing a function costs more than the value of the secret. A bet can be won or lost regardless of the algorithm's name, so the only structural guarantees are: a diversity of bets, a stated expiry, and a cheap way to swap. There are exactly two migration levers — move today's traffic onto standards already chosen, which CIRG recommends and succeeds only if ML-KEM and ML-DSA stand[^4]; and buy agility, which is capital: an inventory of every endpoint and protocol, hardware roots that can be updated, certificates and keys that can be reissued without a customer noticing.

The migration is not evenly costly. A browser update reaches billions in weeks; a payment switch that runs on closed cryptographic hardware, a card-issuer HSM, an Aadhaar enrolment terminal at a bank branch or a UPI-adjacent point-of-sale fleet takes quarters to years, and each upgrade window is a change that must not break settlement. Speed is not one global dial; it is a thousand small ones. The fundamentals say something narrower and more useful than "move now": the value of the warning is not the speed of anyone's change but the completeness of the map of places change is slow — and *that* inventory is the one thing no joint statement supplies. It is also the one thing that is cheap to produce. Two days of finding cryptographic endpoints in an Indian bank's stack reveals more usable risk than a headline about Bitcoin.

## 4. Nietzsche Ladder: The Watchmen Change Their Mind About the Watch

**1. Camel.** Carries the inheritance: NIST's competition, the standards finalised in 2024, the long migration plan that says quantum threats are years away and a patient move is the responsible one. It carries, too, the old arrangement in which the agencies and the labs that make the technology also shape the advice: the labs assess threats to their own products, the agencies assess threats to the nation, and the public is told the conclusion.

**2. Lion (responding to Camel).** You have carried the burden well, but the tablets were written by the people who profit from the reading. The Lion asks who set the timetable and why the timetable is now "as soon as possible." It refuses the comfort of a consensus statement that lists eight companies and no finding, and it refuses its mirror image — the posted wisdom that "the experts say nothing is broken," when the experts who say that are reading one lab's papers while the government describes more. The Lion demands the disclosure the coalition will not make: which systems, which attacks, which assumptions now look doubtful. It also turns on the market reflex that sold Bitcoin on a warning nobody has been told the content of.

**3. Child (responding to Lion).** Your *no* has cleared something: neither the fear nor the dismissal is the answer. What can be built in the space you opened? A public register of cryptographic dependencies — every rail, identity system, and terminal that cannot change in a day, with its migration date — is not glamorous, but it is the only artefact that makes "urgent" mean something. The Child takes the CIRG recommendation literally and makes it the design brief: hybridise so that no single flaw is fatal, pick the strongest level a system can carry, and make the swap routine, so that tomorrow's paper moves no market. The deepest signal in the week is not that the maths moved but that the producers of AI asked to be believed about an undisclosed finding. The Child's answer is to make belief unnecessary.

## What the Frames Converge On

The Golden Circle finds a Why — "our checks are becoming weaker than our machinery's power" — expressed as a What that cannot carry it: a joint statement with no inventory, no scope, no timeline. The audit names the keystone as an undisclosed finding and shows that the safest public reading and the most alarming one are both compatible with the words used. First principles say the only durable response is a cheap way to swap bets and a map of where swapping is slow — the map a migrating economy needs and a press release cannot produce. The Nietzsche ladder shows the real change: the old arrangement, in which labs and agencies assured the public about assumptions in their own products, now needs an outside examiner and a published record.

Together they point at the one concrete demand worth making of this week's consensus: publish what the eight companies and three agencies have seen, or stop using "urgent" to describe a finding they will not name. CIRG already asked.[^4] For India, which is wiring UPI, Aadhaar and a national PKI into systems built to last forty years, the migration is the right default — but *cryptoagility* is the thing to buy, and the greatest cost is the systems nobody currently lists. Begin the inventory, choose the strongest parameters each system can support, and treat the joint statement as a deadline for planning, not a verdict on safety.

[^1]: https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
[^2]: https://www.anthropic.com/news/joint-statement-post-quantum-cryptography
[^3]: https://www.nbcnews.com/tech/tech-news/tech-giants-statement-upgrade-encryption-ai-advances-anthropic-nsa-rcna612556
[^4]: https://cirg.org/statements/1/

