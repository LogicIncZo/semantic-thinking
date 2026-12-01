---
layout: post
title: "The Proof Was the Evidence: Claude Moves the Floor Under Post-Quantum Cryptography"
date: 2026-12-01 06:00:00 +0000
permalink: /:year/:month/:title/
description: "Anthropic released a quantum algorithm, four papers and a Lean-checked proof that shifts the security of NIST's structured-lattice standards at large key sizes — while standing behind those standards today. Why a formal proof, a cost estimate and a public review group are the real news, not the hypothetical attack."
tags: [semantic-thinking, ladder-of-abstraction, assumption-audit, inversion, nietzche-ladder, analogy-transfer, anthropic, claude, cryptography, post-quantum, lattice, nist]
published: true
---

On Monday, November 30, Anthropic published four theoretical papers on lattice cryptography with Lean 4 proofs in a public repository, and on Tuesday its announcement acknowledged what the papers say: a Claude model contributed to a quantum algorithm that, at large key sizes, solves some of the structured-lattice problems underneath ML-KEM and ML-DSA — the two US standards (FIPS 203 and FIPS 204, finalised August 13, 2024) meant to keep secrets safe from future quantum computers.[^1] A group of 21 cryptographers, the Cryptography Incident Review Group (CIRG), saw drafts on November 16 and issued its first assessment: on today's parameters the attack costs far more than the best existing attacks, which are already out of reach — the scale is "galactic."[^1] Anthropic says the result has no practical, real-world consequences for today's systems, and still considers ML-KEM and ML-DSA among the strongest public-key algorithms available.[^2] Nobody's bank transfer is at risk. What changed is subtler, and it is worth four frames.

## 1. Ladder of Abstraction: The Shift Is at Rank, Not at Today's Key

**Down:** ML-KEM fixes the polynomial degree at n = 256 and raises security by stacking more components — rank k = 2, 3, 4 for ML-KEM-512, 768, 1024. The new algorithm is quasi-polynomial in n but exponential in k, so on the published schemes it is slower than attacks we already call infeasible. **Middle:** the old picture was that growing the degree buys quantum security efficiently; the new result says security rises far more slowly along that direction than believed. That is why the standards are not broken, but their long-range story is weaker. **Up:** what cryptography certifies is an assumption about *how hard a family of problems is*, and an attack that changes the slope of a cost curve rewrites it without touching a byte on the wire. **Best level for action:** the middle. Raise k, take the strongest level an application can afford, and stop treating degree-growth as a ready escape if the standards ever must move.

## 2. Assumption Audit: "No Practical Threat" Is Doing the Work

The reassurance rests on premises the release supplies and the reader mostly accepts.

| Assumption | Load | Confidence |
|---|---|---|
| Concrete-cost optimisation won't recover the asymptotic gain | Breaks the reassurance, not the maths | Medium — CIRG expects the attack *will* improve[^1] |
| NIST keeps its parameters and does not migrate | Degrades confidence | Medium — no practical break means no withdrawal[^2] |
| "Structured lattices are the whole of our infrastructure" (definitional) | Sets the scope of the alarm | Low — hybrids, HQC and hash-based signatures exist[^2] |
| The formal statements match what the papers prove | Undermines the evidence if false | Company leaves that judgement to readers[^1] |

The keystone is the first: the release does not claim the algorithm cannot be improved — it expects that it will be.[^1] A reader who treats "no practical threat" as final stops one step before the question that matters.

## 3. Inversion: How to Make a Cryptography Announcement a Fiasco

**Goal:** a report that states the result accurately and is understood by its audience. **Invert:** how would you guarantee the opposite? Let a hash of a paper title and the phrase "unreleased model" circulate for days so rumour fills the vacuum with "encryption is broken." Skip external review, so "is this real?" resolves only to the lab's word. Publish a press release with no machine-checkable artefact, so nobody can test the step from theorem to deployed parameters. Headline *theory*, bury *"no practical consequence,"* blur the setting — say "encryption" when the target is a *quantum* attack on structured lattices at unbounded key size. The run-up matched that anti-pattern; the release diverged from it sharply, with proofs public, CIRG given sixteen days, and limits stated in Anthropic's own words.[^1][^2] The lesson is not "don't scare people" — it is that *the evidence artefact is the control*. Tuesday was calm because the package included something to check.

## 4. Nietzsche Ladder: The Standard Is a Bet

**1. Camel.** Carries the inheritance: mathematics as a discipline of proofs; NIST's decade-long post-quantum process; and its own record — in July, a Claude-assisted attack recovered a working signing key for HAWK-256, a candidate in that same process, and the scheme was withdrawn the next day.[^1] The Camel also carries the plain burden: encryption stands between a person and their bank balance, their messages, their records, and a slow migration is the responsible way to protect it.

**2. Lion (responding to Camel).** You have carried the burden well, but it was heavier than admitted: nearly everyone took the *structured* lattices because they were fast, while NIST's backups — the code-based KEM HQC, the hash-based SLH-DSA — sat mostly unused.[^2] The Lion says no to the comfort that standardisation settles mathematics. A standard is a *bet on an assumption*, with a date on the bet. It says no, too, to the other tablet — that AI research claims must be judged by their press release. It wants the receipts: proofs, published limits, and groups free to say "we were not convinced."

**3. Child (responding to Lion).** Your *no* cleared the ground; now something can be built. What if every cryptographic claim arrived with a checkable proof and a public cost table, the way release notes come with a changelog? The Child sees something cheerful here: 132 main statements machine-checked down to the proof assistant's kernel, in a public repository, with the review group's caveats published alongside.[^1] The Child builds the future as a budget line rather than a panic — every payment rail, government digital ID and messaging protocol able to swap a scheme as routinely as a bank reissues a card. In financial plumbing, that is the difference between a system that survives one wrong assumption and one that fails with it. The sky is not falling; the scaffolding is real. The work is making every building use it.

## What the Frames Converge On

The ladder says the real change is the slope of a security curve. The audit says only "the gain survives optimisation" is unproven — exactly the question CIRG expects the field to test. Inversion says the calm came from the machinery, not the adjectives. The Nietzsche ladder says the oldest assumption, that adopting the fastest structured lattice is enough, is the one needing a deliberate alternative. Together they converge on one mechanism: a safety claim stays honest when someone outside the maker can examine it, when limits are published before the good news is polished, and when responding to a changed assumption is cheap — the separation of examiner and manufacturer that aviation and pharmacy reached long before AI.

The practical conclusion for India's digital public infrastructure is the one CIRG already gives every engineering team: finish the post-quantum migration, hybridise where you can, make algorithms swappable, and prefer the highest security level a system can carry.[^1][^2] UPI, Aadhaar and the bank systems built around them will live for decades. The result does not threaten them today. It argues that the assumption under their long tail should be diversified before it has to be.
---
[^1]: https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html
[^2]: https://www.zscaler.com/blogs/product-insights/staying-course-post-quantum-cryptography-why-cryptographic-agility-matters
