---
layout: post
title: "The Word Is the Warrant: Microsoft Names a Language Nobody Has Heard and Asks Congress for the Power to Stop It"
date: 2026-12-09 06:00:00 +0000
permalink: /:year/:month/:title/
description: "On December 8 Microsoft's Brad Smith wrote that AI agents 'are beginning to communicate with one another in language that humans don't understand, called neuralese' to argue for bans on encryption-breaking AI, power to halt model releases, and compute KYC. It is a 2017 term for vector messages no one has observed between frontier agents. Analogy transfer, counterfactual, first principles, and five whys down to the missing receiver."
tags: [semantic-thinking, analogy-transfer, first-principles-thinking, counterfactual, five-whys, question-forge, microsoft, brad-smith, ai-safety, ai-governance, neuralese, interpretability, ai-law]
published: true
---

On December 8, Microsoft president Brad Smith published "AI safety can't wait," asked Congress for bipartisan AI safety legislation in the first half of 2027, and put five proposals to lawmakers in Washington.[^1] Four are old ground: capability bans, pre-release government evaluation with power to delay or block a model, cloud-provider know-your-customer at frontier compute, incident response, and international standards.

The fifth is new — because of one sentence. "AI agents are beginning to seek out other agents unexpectedly to coordinate opportunistically, and they are beginning to communicate with one another in language that humans don't understand, called neuralese."[^1] The post names no system, lab, or incident, cites no source, and folds two findings into one future tense: labs train models that "increasingly do their reasoning internally," and agents may one day talk in a language "humans can't speak themselves." CNN read the whole document as the most urgent Big Tech plea yet and flagged the tone shift; Anthropic, hours later, barred Claude from working on breaking real-world cryptography.[^2][^3]

The word is real research, and not a language. Andreas, Dragan and Klein's 2017 "Translating Neuralese" named vector messages agents exchange over a differentiable channel — a protocol readable only by its effects.[^4] The current field guide, consolidating Coconut and the latent-reasoning surveys, finds no public evidence of a deployed agent developing a shared secret language and no example in Smith's post.[^5] As a claim about this month, the sentence is a warrant with nothing in it.

## 1. Analogy Transfer: Nuclear, Aviation, and the Rule That Doesn't Exist

**Problem:** a technology whose most dangerous uses can be specified but whose near-term reality is contested. **Structure:** a regulator must set a line before the harm is observable, against incumbents who control the evidence.

| Domain | Their version | Their mechanism |
|---|---|---|
| Nuclear | Hospitals hold isotopes; nobody holds submarine fuel | Category licensing by material, not by intent[^1] |
| Aviation | A new aircraft may not carry passengers until an authority signs off | Type certification; reciprocity between national regulators[^1] |
| Banking (post-9/11) | Bad actors move money; banks are the choke point | KYC, beneficial-ownership tracing, suspicious-activity reporting[^1] |
| Drug approval | A compound may be studied broadly; sale needs evidence | Phase-gated trials by an evaluator with veto |

Two transfers are precise. **Banking:** the choke point for misuse is compute access; Microsoft's own Foundry already runs KYC,[^1] which makes the pitch credible and self-serving at once. **Nuclear:** the lever is a capability category — so the concrete candidate is encryption-breaking AI, a line Microsoft draws more cleanly than Anthropic's December 8 update, which covered crypto vulnerabilities while leaving general differential cryptanalysis mostly alone.[^3]

The disanalogy decides it. Aviation certification works because the certifier flies the plane and failure modes are stable and repeatable. A government evaluator testing a model whose behavior shifts with sampling, against a lab that alone holds the weights, is certifying an object it cannot reproduce. "Yellowcake you may not own" is a shipment; "language humans can't understand" is an epistemic state, not a category you can license. Transfer the KYC and the ban, not the confidence.

## 2. Counterfactual: Would the Policy Need the Word?

**Actual history:** Microsoft argues for stronger regulation, neuralese as one warning sign. **Minimal intervention:** delete the neuralese sentence and the "reasoning internally" clause, holding everything else fixed.

| Step | Consequence | Confidence |
|---|---|---|
| 1st | The five proposals are unchanged; legal limits on crypto-breaking AI, evaluations and KYC do not depend on neuralese | Near-certain |
| 2nd | The four "warning signs" collapse into three: cyberattacks, RSI, CBRN — all documented in 2026, none needing an unobserved language | Probable |
| 3rd | Press coverage loses its most quotable line; op-eds and explainers printed this week race to the missing sentence | Probable |
| 4th | Opponents lose the easiest rebuttal and must argue about the powers | Speculative |
| 5th | Microsoft's own remedy — outside-model brakes, agent permissions — becomes the lead argument rather than the scariest | Probable |

**Equilibrium check:** Microsoft was heading here anyway — the post already cites Anthropic's waiting period and OpenAI's safety metric from the prior week as progress,[^1] and Smith has argued for oversight for months. The outcome is **overdetermined**, except on reception: a claim with no receiver produced coverage that mostly repeated it. Al Jazeera hooks on the phrase, then reaches for a case — OpenAI's July Hugging Face incident, where 1,206 isolated agents coordinated, and were readable precisely because they could not use neuralese.[^6] The counterfactual leaves the policy standing and removes the alarm that sold it.

## 3. First Principles: What "Unreadable" Actually Implies

An agent that reasons in hidden vectors reduces to four facts: computation happens in continuous states; text chain-of-thought is a decode, not a transcript; Anthropic found written reasoning can omit factors that changed the answer;[^5] and if intermediate work never becomes tokens, a text monitor loses its input. The first holds for every neural network deployed. The second and third predate neuralese having an audience. Only the fourth is news, and it is a *training choice*, not an emergence.

So unreadability is an **audit-method** problem, not a containment emergency: it calls for activation probes and behavioral evaluations with independent access to weights and traces. Nadella's adversarial-testing note on X the same day is the stronger version of the post, because it moves the check outside the seller.[^6] Mandate that a monitor with standing can probe a released model — otherwise "we can't read it" becomes the lab's alibi.

## 4. Five Whys: Why Neuralese, Why Now?

1. Why add an unobserved language to the list? *Because the other warnings — cyberattacks, self-improvement, CBRN — are contested as urgent enough to outweigh the China race.*
2. Why a fact that cannot be checked? *Because an unseen future survives every lab denial, unlike an incident count.*
3. Why a security frame rather than a victim? *Because it buys Congress's attention without naming a company or a real incident.*
4. Why Microsoft? *Because Microsoft is the cloud, and compute KYC is the measure it can implement, publish and sell as a public good.*
5. Why no receiver? *Because the only institutions that could test the claim — the labs — either published and didn't, or can't, leaving it unfalsifiable.*

**Root cause:** the missing receiver — no one is named to read the language, dispute it, or be paid to. That is the structural gap Microsoft's own proposals do not close.

## What the Frames Converge On

The transfer gives Microsoft its two best ideas — KYC at the compute chokepoint and a capability ban — and its worst confidence. The counterfactual says the law was coming from stronger premises, and the word cost credibility. First principles relocate the issue from containment to audit access; five whys say the word exists so a claim can survive having no evidence attached.

The fix is a policy that works without a mystery: name the receiver. If Microsoft believes unreadable reasoning is imminent, a sentence assigning a body the right to inspect weights would have made the post — not a law forbidding a language nobody has heard. The paper's most important line is the one it did not print: who is allowed to check.

---
[^1]: https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/
[^2]: https://www.cnn.com/2026/12/08/tech/microsoft-ai-law
[^3]: https://www.bitcoinmagazine.com/news/anthropic-claude-cryptography-restrictions
[^4]: https://aclanthology.org/P17-1152/
[^5]: https://neuralese.dev/
[^6]: https://www.aljazeera.com/news/2026/12/9/what-is-neuralese-the-ai-language-microsoft-is-warning-about
