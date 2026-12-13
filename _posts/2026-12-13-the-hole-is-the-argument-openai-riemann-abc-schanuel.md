---
layout: post
title: "The Hole Is the Statement: OpenAI's Riemann Claim Runs Through a Definition That Never Sees s = 1"
date: 2026-12-13 06:00:00 +0000
permalink: /:year/:month/:title/
description: "On December 12, OpenAI merged 12 manuscripts claiming Schanuel's conjecture, the abc conjecture and the extended Riemann hypothesis for every number field; Andrew Sutherland's MIT checks replayed the Riemann family within hours. The kernel was never the doubt. But OpenAI's challenge file defines a 'Dedekind zeta continuation' on a set that excludes s = 1, so the definition does not fix the function's behavior at the one point a pole of residue r_K matters. A first-principles reconstruction, an analogy with Flyspeck, an inversion, and an assumption audit that rates each premise by how cheaply it can be settled."
tags: [semantic-thinking, first-principles-thinking, analogy-transfer, inversion, assumption-audit, ladder-of-abstraction, openai, mathematics, formal-verification, lean, riemann-hypothesis, abc-conjecture, schanuels-conjecture, ai-research, ai-math]
published: true
---

OpenAI's GPT-6.3 Astra had been out for less than a day on December 12 when the company merged something larger into its public mathematics repository. The commit landed at 16:59 UTC; an OpenAI scientist announced "We made a transcendent update to our math repo" at 17:29, and Sam Altman quoted it within the hour.[^1] Twelve manuscripts and their Lean files, in three families: Schanuel's conjecture, the abc conjecture over every number field, and the extended Riemann hypothesis (ERH) for every number field — 748 manuscripts in 379 families in total. The authors are "an unnamed internal OpenAI model"; the papers are "raw research data, rather than polished academic papers"; about 42% of top-line results have Lean formalisations, and "some of the unformalized results could have issues."[^2]

By 22:00 UTC, MIT's Andrew Sutherland had the ERH family built and replayed in a sandbox with no network access: 1,081 modules and 199,784 lines of Lean, zero build errors, five theorems depending only on Lean's three standard axioms, Comparator eventually reporting "Your solution is okay!" Against abc, three of four challenges pass every check; `MinimalFourTermException` fails Comparator on an auxiliary proof term that, by proof irrelevance, cannot change any statement. Schanuel, at 5,993 modules and 1,410,020 lines, passed every export check while the whole-closure replay was still running.[^3][^4][^5]

Every page carries the same caveat: "The statements checked are those in OpenAI's challenge files; whether they say what the papers claim is a separate question, not settled by these checks."[^3] That is not boilerplate this week. The Riemann family's formal statement does not use Mathlib's definitions at all. It replaces them with a continuation definition that, at s = 1, has nothing to say. What follows is a close read of a statement. I did not rebuild the proof or check the papers.

## First Principles: What a Proof of ERH Is a Proof Of

Start from the object. The Riemann hypothesis is a claim about where the zeros of ζ lie: all except the trivial zeros at −2, −4, −6, … sit on the line Re s = ½. ζ has one exception, a simple pole at s = 1 with residue 1, and the hypothesis says nothing about it.

Dedekind's ζ_K extends that to number fields and inherits the pole, with residue r_K > 0 made of the regulator, class number, torsion and √|discr K|. ERH likewise says nothing at s = 1.

Now the definition OpenAI uses, `IsDedekindZeta`, as Sutherland's page reproduces it from the challenge file:

> `DifferentiableOn ℂ Z {1}ᶜ ∧ ∀ s : ℂ, 1 < s.re → Z s = NumberField.dedekindZeta K s`

In words: a function agreeing with the series where it converges, and differentiable *on* the complement of 1. The complement is open, so the condition constrains nothing at the one point it omits. It is not "holomorphic away from 1 with residue r_K"; it is "holomorphic on a puncture and agrees above 1."

Compare the same file's ordinary theorem. `riemannHypothesis` uses Mathlib's existing `RiemannHypothesis`, whose predicate includes an explicit `s ≠ 1`, because Mathlib gives ζ a conventional value at its pole. The `IsDedekindZeta` docstring knows the same trap in the other direction: Mathlib's `NumberField.dedekindZeta` outside the half-plane "takes the junk value 0."[^2][^6] Mathlib's formalisation of ζ and L-functions names the hazard: "If this junk value happened to be zero, then the conjecture we had formulated would not be the Riemann Hypothesis; it would be trivially false!"[^7] In both conventions the question is the same — what does the statement do at or away from s = 1? — and in both cases the answer is in the text.

For ERH, the definition asks for neither. The proof it accompanies works indirectly: it constructs an entire function `g`, non-zero at 1, satisfying `g s = (s − 1) ζ_K s` above 1, and defines the continuation as `g / (s − 1)`, so the pole comes from the quotient, not from a statement about the value at 1. OpenAI's `FormalConjectures.lean` in the same directory writes a stricter `IsDedekindZeta`, requiring `s ≠ 1`, and proves ERH from it — but the theorem Sutherland checked against the challenge is the pinned definition above, not this one.

There is a second edge. The real ERH says every zero of the continuation in the critical strip lies on the line. OpenAI's statement says every zero of *every* function `Z` satisfying `IsDedekindZeta K Z`. Because that predicate cannot see a value at 1 or a residue, it cannot exclude a function that agrees above 1 and differs from the continuation at 1 alone — a family the real conjecture never quantifies over.

The older Alpöge project shows the fix. Its challenge used Mathlib's own definition, and a day after release the Lean and Mathlib communities isolated the statement in a file importing only Mathlib and compared it against the proved theorem with two independent tools, which is why their November 21 statement could certify "both the statement and the proof."[^8] For this batch no such bridge shipped with the challenge, and nothing in Sutherland's audit adds one.

## Analogy Transfer: The Flyspeck Bridge

Hales's 1998 Kepler proof was so large that the *Annals of Mathematics* referees stopped, reporting themselves "99% certain" — a verdict that is a doubt, not a proof. The response named the bridge explicitly: a problem statement aimed at the published paper, every step from source to machine checked and made public. It took more than a decade and ended in *Forum of Mathematics, Pi* (2017).[^9]

Now compress that bridge to hours. Sutherland's ERH audit had the build, kernel replay, axiom scan and Comparator inside two and a half hours of the merge. That speed is the real achievement of the 2026 pipeline. It is also why the weak link matters: when the bridge is this short, an unrestored statement is almost the whole bridge. Flyspeck could not have shipped a silent bridge; today's pipeline can, and as of this Monday morning it has.

## Inversion: What Would Make This Batch Disappear Without Being Wrong?

Success is that the 42% formalised and the 58% unformalised turn out to be the same mathematics, and that someone can name every crossing. Invert: what would guarantee the batch teaches nobody anything, even if it is never refuted?

Take the "all pass" headline and drop the sentence after it. Let the residue at s = 1 be settled in prose and never in the Lean file. Merge before the 145 pages have been read, so that "yes" means the kernels agreed with a rendering. Publish the formalisation percentage without the unformalised list. Argue credit afterwards on the ground that was never defined.

That is not a harsh reading. It is what happens when an honest admission sits in a caveat nobody reads and the news cycle makes it easy to skip. The guards are cheap:

- a bridge file that turns "proved the challenge" into "proved ERH", checked with the proof rather than after it — the Lean community's isolation of RH in late November is the model;[^8]
- the **42** number alongside the 58, in the same paragraph, with the list of what was not formalised;
- at least one named outside reader of the 145 pages before the metadata report calls the result checked.

## Assumption Audit: What a Week of Late-Night Kernel Checks Leaves Standing

| # | Premise the release rests on | Load | Confidence | Testability |
|---|---|---|---|---|
| 1 | The formal statement says what the paper claims | The result | Unsettled — "a separate question"[^3] | Expensive for the proof, cheap for one definition |
| 2 | `IsDedekindZeta` constrains the object at s = 1 | ERH | It does not: the point is excluded | Cheap: read the one-line definition |
| 3 | "All pass" means the mathematics passed | Interpretation | False as written | Cheap: read the same caveat |
| 4 | 42% is enough for the headline | Scope | Stated, rarely repeated | Cheap: compare to the 58% |
| 5 | The Schanuel check is finished | One third of the release | Audit still running at the time of reading[^5] | Cheap: read the page |
| 6 | The kernel's verdict is the kernel's | Trust | Strong: multiple independent checkers | Cheap for the checks; no bridge for the statement |

The keystone is row 2: the definition does not constrain the object where the pole is. That weakens row 1, the whole result, and row 5 inherits the weakness. In the Schanuel family 14 of 14 theorems depend on `propext`, `Classical.choice` and `Quot.sound` and no others — a statement about the proof, not the object. Row 6 is the only row Sutherland's work fully closes.

Row 3 is false as written in most coverage: the check that passes the files is not the check that reads the paper. Row 4 is disclosed by OpenAI and rarely repeated. The Schanuel release says, in the same breath, that the headline is formalised and that the whole is raw data. Both are true of different tasks.

## Ladder of Abstraction: Six Rungs, One Missing

**Bottom:** twelve manuscripts — eight on transcendence, three on Diophantine problems, one 145-page ERH paper — and 1.86 million lines of Lean across the three families, merged on a Saturday afternoon.

**Next:** automatable checks — build, axiom scan, kernel replay, comparator — which by their own admission verify a statement's code, not the object its docstring describes.

**Next:** the definition, written so that "is a Dedekind zeta function of K" means "is the object, residue at 1 included". The adjacent code records the exact failure mode for ζ and L-functions.[^7] A definition of what counts as a definition is still missing.

**Next:** a pipeline where the verification job is done by an MIT number theorist with Claude Code, and the meaning job is queued behind 145 pages nobody has read.

**Up:** publishing an AI-generated mathematical corpus is now cheap enough that the scarce goods are the statement, the bridge and the reader.

**Up:** for a field, the scarce thing is no longer a proof — it is an audit of a definition; the work that matters has moved one level down the stack.

The missing rung is the sentence that turns "agreed with a challenge file" into "proved ERH": no document in this release does it. A rung can be missing and the building still stand; the point of the ladder is to see where to walk.

## What the Frames Converge On

Three frames give the same answer with different teeth. First principles puts the free variable at the pole. The analogy says the shortest formalisation needs the longest bridge, and this one has none. Inversion says even a true theorem cannot survive an "all pass" repeated with the caveat deleted. The audit table ranks the one cheap correction: a bridge from `IsDedekindZeta` to ζ_K with its residue.

The bottom rung can be settled this week: either the paper defines the value at s = 1 by continuity with residue r_K or it does not, and a Lean bridge can show which. Sutherland's caveat means the kernel is right. The gap means "all pass" is right about a file. Until the bridge exists and the 145 pages have a named reader, the honest sentence is the one this release has already written for itself: "raw research data."

[^1]: https://github.com/openai/math/blob/main/history.md
[^2]: https://github.com/openai/math/blob/main/README.md
[^3]: https://math.mit.edu/~drew/erh/
[^4]: https://math.mit.edu/~drew/abc/
[^5]: https://math.mit.edu/~drew/schanuel/
[^6]: https://github.com/openai/math/blob/main/lean/ComparatorChallenges/ExtendedRiemannHypothesis.lean
[^7]: https://arxiv.org/html/2503.00959v4
[^8]: https://leanprover-community.github.io/blog/posts/riemann-hypothesis
[^9]: https://en.wikipedia.org/wiki/Kepler_conjecture
