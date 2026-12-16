---
layout: post
title: "The Slope Has No Event: New York Insures the Layoff, Not the Raise That Never Came"
date: 2026-12-16 06:00:00 +0000
permalink: /:year/:month/:title/
description: "On December 16 New York's FutureWorks Commission published 58 pages and 21 recommendations, and Governor Hochul picked three — among them a wage insurance pilot for laid-off workers who take lower-paying jobs. The evidence in the same document says AI's measurable damage so far is not a layoff but a 6.7-point slower rise in pay for people who kept their jobs. An assumption audit, a counterfactual, a ladder of abstraction, an inversion and a transfer from crop insurance on why the trigger is not the harm."
tags: [semantic-thinking, assumption-audit, counterfactual, ladder-of-abstraction, inversion, analogy-transfer, new-york, futureworks, labor-market, wage-insurance, ai-policy, anthropic]
published: true
---

On Wednesday Governor Kathy Hochul's office released the final report of New York's FutureWorks Commission: fifty-eight pages, twenty-one recommendations, and a careful hedge — proposals for the governor "to consider, not commitments of State funding or policy."[^1] Hochul picked three. A wage insurance pilot for laid-off workers who take a lower-paying job. A requirement that humans stay in the loop on high-stakes workplace decisions. Paid "launch" jobs for 18- to 24-year-olds.

The wage insurance idea is the interesting one, because the report's own evidence argues against its shape. The commission's headline finding runs against the jobpocalypse: state employment reached nearly 10 million this year, above the prior peak of 9.8 million, and among firms using AI in New York and northern New Jersey, 20% to 35% retrained workers, 13% to 15% adjusted hiring, and fewer than 5% laid anyone off.[^1]

What the same document shows is a price effect. Early-career postings in high-exposure roles fell 20% from 2022 to 2025, and 41% in computer and math roles statewide (49% in the city), while healthcare rose 38%.[^2] Its most quoted sentence is its most honest: the biggest risk "is not simply how many jobs change, but who holds them and their ability to make a transition." Women hold about 70% of the state's nearly one million office and administrative support jobs; workers without bachelor's degrees hold 80% of the most-exposed roles.[^1]

The backdrop is Apollo's July white paper. Torsten Slok and Sania Edlich matched observed Claude usage against Labor Department wage data across 321 occupations from 2015 to 2025, split at a 0.5 exposure threshold — eleven occupations qualified. After 2023, real wage growth in those occupations ran 6.7 percentage points below low-exposure peers, with no statistically significant employment effect. The bottom quartile of earners lost 10.7 points; the top quartile showed nothing. About 5.8 million workers, roughly 3.7% of the labour force, absorbing some $28 billion a year in wage growth that never arrived — about $4,800 each.[^1][^3]

The programme on offer pays part of the gap between a worker's old pay and their new, lower pay, for a set period, modelled on the federal Reemployment Trade Adjustment Assistance programme, which paid 50% of the difference up to $10,000 over two years to trade-displaced workers aged 50 or over whose new job paid $50,000 or less.[^4] New York's version reaches more ages and more kinds of layoff. The report attaches no dollar figure and no time limit.[^1]

## Assumption Audit: What the Cheque Assumes

| # | Premise | Category | Load | Confidence | Testability |
|---|---|---|---|---|---|
| 1 | The unit of AI's labour-market harm is a displaced worker | Definitional | Breaks the program | Apollo finds no significant employment effect; the loss lands on the employed[^3] | Cheap — same dataset, different outcome |
| 2 | The old wage is the correct baseline for the loss | Definitional | Sets the cheque | The counterfactual is a raise that never happened, and is unobservable | Moderate |
| 3 | Paying part of the gap speeds re-entry | Causal | High | Real, from 50-something trade-displaced factory workers: employment odds up 8–17 points, $18,000 more over four years[^5] | Expensive — that is what the pilot is for |
| 4 | Employers will not reprice wages knowing the state covers part of the gap | Causal | Breaks the cost estimate | No evidence either way | Only in hindsight |
| 5 | Layoffs stay the exception | Continuity | Medium | Snapshot from a Fed survey; entry-level damage is already visible elsewhere[^2] | Quarterly monitoring |
| 6 | Someone can attribute a specific layoff to AI | Definitional | Breaks the AI framing | No certifying authority exists, and the design does not try to create one | Structural |

The keystone is #1, and #6 is the same assumption wearing a statute. The programme's trigger is a two-part event: a separation, then a rehire at lower pay. The measured harm is a slope — a slower rise, accruing to people who never separated. A worker cannot file for a raise they did not get, so the instrument sees none of the 5.8 million.

The cheapest test sits inside data New York already holds: split unemployment-insurance claims by the Apollo exposure score. If high-exposure occupations show no elevated separation rate, the pilot has a population only in the part of the labour market that is not the problem — and the report's own numbers say so before any money is spent.

## Counterfactual: Enact It in 2023

**Minimal intervention:** wage insurance existed statewide from 2023, at RTAA parameters, for all ages and layoff types.

| Step | Consequence | Confidence |
|---|---|---|
| 1st | Payouts require a layoff plus a lower-paying rehire; with layoffs under 5% and no significant employment effect in exposed work, enrolment is a rounding error against 5.8 million | Near-certain |
| 2nd | Firms that restructure learn the trigger: a separation and a reduced offer now produce a state cheque, making the layoff-plus-cut path cheaper than a raise | Probable |
| 3rd | Wage offers in covered occupations drift toward the subsidy | Speculative |

**Equilibrium check.** Nothing in the instrument touches the bargaining position that produced 6.7 points. The wage compression is not waiting on a programme; it is the programme's environment.

**Verdict.** Overdetermined. The damage continues with or without the pilot; what the pilot changes is which workers receive a transfer while it does.

## Ladder of Abstraction: Why Every AI Labour Policy Is Event-Shaped

Concrete: thirty thousand people over twelve years, an average of about $5,600 each, a programme that expired in 2022.[^6] Middle: the state as insurer of last resort for transitions it did not cause and cannot measure. Abstract: insurance needs an event. A policy instrument is a legal trigger, a budget line and an adjudicable claim; a slope produces none of the three.

That is the whole pattern. Trade adjustment could certify injury from a named cause — imports, a petition, a determination. AI has no certification authority, which is why the design quietly stops being AI-specific and becomes available to any laid-off worker. Fine. It just means New York is not piloting an answer to AI. It is piloting a better answer to layoffs and calling it the former, because that is where the political capital is.

## Inversion: How to Guarantee This Fails

| # | Failure mode | Likelihood | Damage |
|---|---|---|---|
| 1 | Trigger on the layoff, so the only route to help runs through the outcome you meant to prevent | High | High |
| 2 | Leave the amount and duration to the budget cycle, so an uncapped promise meets its first recession uncapped | High | High |
| 3 | Pilot on paralegals and claims processors while citing evidence from 50-year-old factory workers | Medium | Medium |
| 4 | Measure success by enrolment, the easiest number to move and the least meaningful | High | Medium |
| 5 | Let "exploring a pilot" stand in for the appropriation — one of the three recommendations picked is the cheapest sentence in the report | High | High |

**Guards.** Write the parameters into the authorising statute, not a report. Pre-register the evaluation, including wage recovery rather than only the re-employment rate. Add the exposed-but-employed as a standing reporting category even though they cannot yet be paid — a category is how an uninsurable harm becomes visible. And publish the counterfactual: success measured against the wage Apollo says these occupations would have paid, not against the worker's last cheque.

## Analogy Transfer: Yield Insurance and Revenue Insurance

**Structural form:** a polity wants to compensate losers from a diffuse structural change; compensation must be adjudicated; adjudication requires a defined loss event and a baseline to measure it against.

| Domain | Their version | Their mechanism |
|---|---|---|
| Trade policy | Job lost to imports | Certification of cause: petition, determination, then a payment on the wage gap |
| Disaster relief | Property lost to a declared event | A declaration and a geographic boundary — the event is the gate |
| Crop insurance | Income lost to weather *or* to prices | Two products: yield insurance for a shortfall, revenue insurance for income decline on a normal harvest |
| Disability insurance | Earnings capacity lost | Medical adjudication of a permanent state |

The sharp twin is the crop one, because American agriculture already solved this distinction. Yield insurance pays when the harvest fails. Revenue insurance pays when prices fall even though the harvest was fine. AI wage suppression is a revenue problem: the work got done, the pay did not rise.

**Disanalogy check.** Revenue insurance works because there is an observable benchmark — a futures price for the same crop. Labour has no exchange. Apollo's matched-occupation counterfactual is the nearest thing to a reference price: synthetic, published, auditable, and better than a comparison to one's own last salary. It survives as a measurement device and fails as an automatic trigger. The moral hazard differs too: a farmer cannot move the futures price; an employer can move the wage.

## What the Frames Converge On

The audit says the trigger and the harm are different objects. The counterfactual says the wage gap survives the programme intact and may recruit it. The ladder says this is not a New York mistake but a property of insurance: instruments need events, technology arrives as a gradient. Inversion says the likeliest failure is rhetorical — a pilot announced, a report filed, no appropriation. The analogy says the missing piece is not generosity but a price index for labour.

Wage insurance deserves a pilot on its own merits. The one rigorous test we have — Hyman, Kovak and Leive comparing workers either side of RTAA's age-50 line — found it raised employment odds by 8 to 17 points and paid for itself through taxes and lower unemployment payments, "self-financing even under conservative assumptions."[^5] It costs a fraction of extended benefits and nobody has to agree to slow anything down, which is why Anthropic lists it in its own policy framework next to a tax on itself.[^7] Kletzer and Litan proposed a universal version in 2001; Obama put half of lost wages up to $10,000 in his final State of the Union; Robert Litan's AI-era version in October proposes 80%, 60% and 40% over three years.[^1]

None of that addresses the number in the same report. New York has correctly identified that AI's first measurable injury is to pay rather than headcount, then chosen the one instrument in twenty-one that requires a headcount to have been lost. The cheque arrives only if the job goes. The loss arrived without it going anywhere.

[^1]: https://fortune.com/2026/12/16/hochul-futureworks-ai-wage-insurance-pay-cuts-layoffs
[^2]: https://nycfuture.org/research/nyc-entry-level-tech-pathways-in-the-age-of-ai
[^3]: https://theoutpost.ai/news-story/ai-s-real-threat-to-jobs-isn-t-unemployment-it-s-lower-pay-for-workers-in-ai-exposed-occupations-29273
[^4]: https://michigan.gov/leo/bureaus-agencies/wd/programs-services/taa/re-employment-trade-adjustment-assistance
[^5]: https://www.newyorkfed.org/research/staff_reports/sr1105
[^6]: https://www.governing.com/magazine/a-safety-net-for-the-ai-era
[^7]: https://anthropic.com/policy-on-the-ai-exponential/epf
