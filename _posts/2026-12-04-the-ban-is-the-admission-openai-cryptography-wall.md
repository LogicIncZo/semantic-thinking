---
layout: post
title: "The Ban Is the Admission: OpenAI Walls Off the Maths Its Own Models Might Crack"
date: 2026-12-04 06:00:00 +0000
permalink: /:year/:month/:title/
description: "On November 12, OpenAI's chief research officer told staff to stop pointing the company's models at integer factorisation, discrete logarithms, lattices and SAT — the day Anthropic published a Claude-discovered lattice result. Four frames on the first AI lab to classify its own output, and the receiving process it never builds."
tags: [semantic-thinking, first-principles-thinking, nietzche-ladder, analogy-transfer, assumption-audit, openai, anthropic, cryptography, ai-safety, lab-self-regulation]
published: true
---

On November 12, OpenAI chief research officer Mark Chen told staff to stop using the company's AI models — including unreleased internal ones — on mathematical and algorithmic problems that could break cryptography: integer factorisation, discrete logarithms, lattice problems and Boolean satisfiability.[^1] A breakthrough, he reportedly warned, could "melt the internet," doing more damage than recent software flaws such as the PHP bug. Cryptography work moved to a need-to-know footing, so defenders would learn of a weakness before attackers. The Information reported it on November 30; OpenAI declined to comment, and a follow-up clarified that the instruction governs staff use of the models, not a stop to cryptanalysis.[^1][^2]

The timing is the story. November 30 is also the day Anthropic published four lattice papers, with results it says an internal, unreleased Claude model found — and lattice problems are on Chen's list. Anthropic's headline result is a quantum, quasi-polynomial algorithm against some module-lattice problems, the mathematics under ML-KEM and ML-DSA.[^3] The independent Cryptography Incident Review Group, 21 cryptographers who read the drafts, called its analysis asymptotic and its cost "galactic": at real parameter sets it needs more computation than the best previously known attacks, already unreachable.[^4] On one day, a lab published a model-found cryptanalysis result and another lab withdrew its models from the field. Four frames on the restriction, and the receiving process it never builds.

## 1. First Principles: The Veto Binds the Model, Not the Maths

Strip the products. A cryptographic assumption is sound until someone proves otherwise. Nobody can govern whether the maths falls; a lab can govern only the model, its people and the prompt. That is the whole instrument here — a use restriction on an asset it already sells.

What must hold is "every group with a capable model decides to be careful" — a norm living in press coverage, not in a rule. What is new is that a lab picks which evaluations to run on the public's behalf and which to skip in case the answer is too strong. Rebuild from the harm instead. Exposure is one-way in time: a factorisation announced a year before a bank migrates protects that bank; the same result announced yesterday protects nobody. The real choice is not "publish or probe" but "probe with a pre-committed route to the people who must patch" — which the restriction claims to be, privately.

But that route is the missing piece. OpenAI can tell its staff not to probe lattices; it cannot tell a bank's HSM vendor to be ready for the answer. The restraint buys time for the people who will need it. It does not build the list of those people.

## 2. Nietzsche Ladder: From Privilege to a Receipt

**1. Camel.** The labs carry the last decade competently. They disclose software flaws, coordinate with vendors, and the structure assumes their cryptography is a discipline to implement rather than contest. The inherited posture is paternalistic: we generate the capability, so we decide who hears first.

**2. Lion (responding to Camel).** Yes, those are the old tables, but who wrote the exemption? Weeks ago these same companies backed a government call for urgent migration — hybrids, agility, because assumptions can fall. The lab that champions agility because its own models can erode assumptions now says those models must not look too hard. That may be prudence. It is also privilege: whoever can probe decides who may ask, and no outsider sees the answer. The Lion asks for the receipt.

**3. Child (responding to Lion).** Your no cleared the ground: a lab may curtail its own models. It does, and it should. The question is what gets built in the space. Let labs probe cryptography in isolation, with every session writing its prompt, its result and independent verification into a custody trail, sealed until a named reviewer and a named defender have inspected it. The Child's answer is not fewer probes but probes with a pipeline and an expiry date on the silence.

The Child's test fits a quarter. One lab, one subject area, one written rule: who may probe, who receives the result before publication, and after how many days the silence lapses. One lab publishing its custody rule makes the second lab's comparable.

## 3. Analogy Transfer: From Bug Bounty to Crypto Custody

The structural form: a system holds until an insider's discovery says otherwise, and the insider can keep the result, publish it, or hand it to whoever can act. Several fields have built the third option.

| Domain | Their version of the problem | Their mechanism |
|---|---|---|
| Software vulnerability disclosure | Faults found in widely used code | Vendor first, then public, on a clock and through a CERT-style coordinator |
| Financial info-sharing | Weakness in a shared payment standard | Regulator briefed before customers |
| Public health | A dangerous pathogen's biology | Pre-publication review by a national advisory body |

The software twin's key feature is a coordinator — US CERT/CC, or CERT-In in India — mandated to receive reports. Cryptanalysis has none. CISA said this week the discoveries "do not present an immediate and widespread threat"[^5]: true, and not a finding a coordinator could act on. CIRG asks labs to share "what they tried, which systems resisted attack, and how much effort they devoted to each,"[^4] — a disclosure request with no receiver. The **disanalogy** is decisive: a patch can ship and be verified; a broken assumption can only be outlived by migration. The embargo logic transfers; the patch-first logic does not.

The financial twin fits better, because the stake is not one vendor's code but the assumption under every interoperating system. In payments, a flaw in a shared standard is briefed to the scheme before customers, and the scheme decides what is released and when. Crypto has no scheme and no brief.

## 4. Assumption Audit: Openness Breaks the Embargo

| # | Assumption | Load | Confidence | Testability |
|---|---|---|---|---|
| 1 | Staff use of models is the main route to cryptanalytic progress | Breaks the control | Low — capable models exist elsewhere | Medium |
| 2 | OpenAI is uniquely capable at these problems | Degrades the control | Medium — Anthropic found its result with its own model | Expensive |
| 3 | A need-to-know list keeps findings from adversaries | Breaks the protection | Low — the list is unseen | Expensive |
| 4 | The public need not know until defenders do | Sets the ethics | Medium — "defenders" is undefined | Cheap: who, when |
| 5 | A maths embargo holds as long as a software embargo | Breaks the model | Low — one capable lab can re-derive it | Expensive |

The keystone is #5. A vulnerability is bounded by one product's update path; a reproducible theorem is bounded by nothing once a capable model exists. That does not make the restriction wrong — it makes its relief wrong. A wall can limit how many generate a finding, not how many can verify it.

## What the Frames Converge On

First principles says the ban binds the model, and its only use is the route it opens to defenders. The ladder names the shift: vendor to trustee. The analogy shows coordinated disclosure already exists — with a coordinator and a clock, neither of which the labs have. The audit says the restriction assumes a capable-model oligopoly that openness has already tested.

The restriction is only as good as its receiving process, and today that is 21 cryptographers writing statements and a government saying nothing is urgent. For an economy wiring Aadhaar, UPI and its PKI into decades-long infrastructure, that is the gap that matters. OpenAI is right to restrict its models. What nobody outside can see is what was restricted, who was told, and for how long. A restriction nobody can audit is a promise about a promise.

[^1]: https://crypto.news/openai-restricts-cryptography-research-as-ai-raises-concerns-over-crypto-security
[^2]: https://app.dealroom.co/news/note/openai-tells-staff-to-keep-ai-away-from-encryption-breaking-maths
[^3]: https://x.com/AnthropicAI/status/2127538548119339339
[^4]: https://cirg.org/statements/1/
[^5]: https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
