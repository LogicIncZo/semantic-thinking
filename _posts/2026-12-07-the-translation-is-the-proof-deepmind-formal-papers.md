---
layout: post
title: "The Translation Is the Proof: DeepMind Machine-Checks 25,000 Papers and Leaves the Translation Unchecked"
date: 2026-12-07 06:00:00 +0000
permalink: /:year/:month/:title/
description: "Between December 2 and 4 Google DeepMind published 42 repositories of Gemini 4-written Lean 4 formalisations — roughly 28,000 papers at a morning count, 25,051 by evening after 2,273 folders were silently deleted. Every proof compiles; whether the Lean statements are the papers' theorems is nobody's review. Four frames on a corpus that verifies its derivations and outsources its meaning."
tags: [semantic-thinking, first-principles-thinking, assumption-audit, ladder-of-abstraction, counterfactual, google-deepmind, gemini-4, lean-4, formal-verification, ai-mathematics, paperlib, open-source]
published: true
---

Between December 2 and 4, Google DeepMind's GitHub organisation filled 42 repositories — one per publication period, from `formal-papers-pre1500` to `formal-papers-2026` — with Lean 4 formalisations of published mathematics and computer-science papers, plus an index repository holding `PaperLib`, a shared library of definitions and lemmas built on Mathlib.[^1] There was no blog post and no paper; its metadata names Gemini 4 as the model, the method as "autonomous", the review as "agent-reviewed", the source authors as "not-contacted." By an independent morning count on December 5 the period repositories held 27,939 paper folders; later that day 2,273 of them — including the README's own quickstart example, arXiv 2407.14091 — were removed with no stated reason, leaving 25,051.[^2] Every proof in the collection is checked by Lean's kernel without `sorry`.[^1] Nothing checks that the proof is about the paper.

Four frames on a corpus that verifies its derivations and outsources its meaning.

## 1. First Principles: What Lean Actually Verified

**Inherited framing to question.** Coverage treated kernel acceptance as the machine having *understood* the paper — a referee's kind of verification. That imports a step the pipeline does not contain.

**What must be true.** Lean's kernel checks one proposition: that a term inhabits a stated type. It does so only because the term reduces to a structure Lean recognises as a proof of that type — and a type is a formal statement built from definitions, and the definitions came from a model reading a PDF. Its guarantee is conditional: *this derivation follows from this statement as I wrote it*.[^1] It cannot see the informal theorem, the paper's conventions, or the model's reading of either.

**Rebuilt answer.** A machine-checked formalisation is a two-part claim — a translation and a derivation — and only the derivation is machine-checked. Translation correctness is a separate proposition, checked by other means — ideally by someone who knows the paper — if at all. DeepMind's README says this plainly: proofs without `sorry` can still rest on definitions and statements that "misstate, oversimplify, specialize, or otherwise diverge from the intended informal mathematics."[^1]

**Implication.** Every use splits into what a tool confirmed and what a researcher bought on trust — that the statement encodes the theorem. That second claim must be graded paper by paper, by people: the labour the release promises to spare.

## 2. Assumption Audit: The Unstated Premise the Kernel Cannot Reach

The claim under audit is DeepMind's implicit one: a corpus of kernel-checked formalisations is a reliable reference, the way Mathlib is.

| # | Assumption | Load | Confidence | Testability |
|---|---|---|---|---|
| 1 | The Lean statement encodes the paper's theorem | Breaks the claim | Low — agent-reviewed, authors not contacted | Cheap per paper, expensive in bulk |
| 2 | Kernel acceptance implies mathematical correctness | Degrades into circularity | False by construction | Already known |
| 3 | The review ("agent-reviewed") is independent of the author | Underpins trust | Low — no reviewer named, no rubric published | Cheap to ask, not done |
| 4 | Removed folders were removed for benign reasons | Sets corpus composition | None stated | Only DeepMind can answer |
| 5 | Formalising a paper creates value for its author | Motivates adoption | Weak — the source texts were not redistributed, and many authors were never contacted | Now observable in the issue tracker |

Row 1 is the keystone; row 5 is the one the project now tests. On December 6, a co-author of a 2025 *Compositio Mathematica* paper opened issue #12 — "Missing attribution" — pleased to find his results in `PaperLib` and unable to find his name.[^3] Felipe Voloch opened issue #21 asking where a generalisation of his 1987 paper came from.[^4] Issue #4 calls a `PaperLib` module a "serious misformalisation that basically makes the whole module incorrect."[^3]

The pattern is not that mistakes exist — DeepMind predicted them. It is that the first independent reviews came from uncontacted authors, and they are about attribution, not proofs.

## 3. Ladder of Abstraction: From 25,051 Folders to a New Substrate

**Down.** A folder, `arxiv/2407.14091/`, present on December 5 morning and gone by evening. A `megatheorem` — a tagged declaration backed by a private Lean axiom, standing in for a famous theorem whose proof needs missing theory.[^1]

**Middle.** What counts as a proof has moved. In publishing, it is a persuasive document reviewed by peers holding the theorem in the same informal register. In the formal pipeline, it is a derivation a kernel accepts, judgement moves upstream into translation or downstream into axioms. The human peer sits at neither end. This is not a larger Mathlib; it moves the *review bottleneck* off the critical path and replaces it with a checkpoint at the kernel.

**Up.** Verifying derivations is not verifying understanding; the gap between them is the gap between a library and the mathematics it describes. Same shape as a monitor's miss rate being a claim about its examiner: a kernel's pass is a claim about its input. Neither is the guarantee the marketing implies.

**Best level for action.** The README's "Expect Mistakes" section is honest to the point of self-subversion, and the release ships a `/formalize` agent skill so contributors extend it in the same loop.[^1] DeepMind's bet — an imperfect, enormous, growing corpus beats nothing — is a defensible engineering bet, and a different one from "we have verified 25,000 papers."

## 4. Counterfactual: Swap the Review Step, Hold Everything Else

**Actual history.** By December 5, 25,051 papers had a Lean-checked derivation, nearly all generated autonomously by one model family, authors uncontacted, the count falling through the evening.[^2]

**Minimal intervention.** Keep the model, corpus and kernel. Change one thing: before publishing, a named human — ideally the author — checks that each Lean statement is the paper's theorem.

| Step | Consequence | Confidence |
|---|---|---|
| 1st order | The corpus shrinks and slows; some folders fail the check; attribution issues surface before launch rather than in the issue tracker | Near-certain |
| 2nd order | "Machine-checked" becomes defensible; `PaperLib` users skip re-reading 25,000 papers; authors engage instead of filing complaints | Probable |
| 3rd order | The cost curve makes the method look like a research programme rather than a product launch; other labs copy the discipline or are asked to | Speculative |

**Equilibrium.** Everything pushes back toward the unreviewed version: authors are busy, 2,273 silent deletions suggest scope was still being decided, and 25,000 beats 2,000 in a headline. The unreviewed corpus was overdetermined — but so was the complaint.

## What the Frames Converge On

First principles: the guarantee is conditional on a machine's translation. The audit: the keystone assumption cannot be checked in bulk, its cheap test was skipped, and the issues show the cost arriving anyway. The ladder: judgement moved from "does this make sense" to "does this compile". The counterfactual: the missing review is the only step that separates a verified abstraction from a verified assertion.

The release is still the most interesting thing DeepMind has done in a while: a plausible bet that a large, imperfect, public corpus of formalisations beats a small, perfect, private one. But its honest name is not "28,000 verified papers." It is "25,000 papers whose proofs have been checked against statements nobody has yet reviewed." The authors now filing issues are doing the last mile, unpaid, and calling it what it is.

---
[^1]: https://github.com/google-deepmind/formal-papers
[^2]: https://i10x.ai/news/deepmind-formal-papers-lean-4-gemini-4-27939-papers-refuted-results
[^3]: https://github.com/google-deepmind/formal-papers/issues
[^4]: https://github.com/google-deepmind/formal-papers/issues/21
