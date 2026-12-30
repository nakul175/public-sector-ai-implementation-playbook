# Before a pilot starts

Nakul Jain. Draft v0.2, 30 December 2026. Not published.

A pilot in a public system often starts before anyone has answered the questions that decide whether it can continue afterwards. I wrote about this on LinkedIn in April 2026. The questions I think should be answered before launch are:

- If this works, who institutionalises it?
- How will users actually adopt it?
- What programmatic action has to happen after the AI produces an output?
- How will success be defined beyond model accuracy?

These are design questions, not questions for later, at the scaling stage. They get skipped because a pilot feels low-risk. The funding is small and the commitment feels reversible, so there is little pressure to think through what it would take for the system to absorb it. A pilot that runs, but was never built to land anywhere, can teach the wrong lesson. It can create false confidence in something that was never tested properly, or false rejection of something that was never given the conditions to work.

## Three things to write down first

In a speech to electronics manufacturers in November 2026, I called this a prenup: the terms you agree before the work starts, not after. I have seen the same pattern in government work. The speech was about factories, and the three points below are the ones I use for government programmes as well.

1. **Ownership.** Name one person who is accountable for the result. Put the experienced person who already does the work in the room when the system is being built and tested. Write down who at the vendor will respond, and how fast, when performance drops.
2. **The baseline.** Write down the number you want to move, what it is today, and what the problem is costing. Without a baseline, later nobody can prove whether it worked. In public health work I have often found that baselines are not there at the start. Sometimes the options are a proxy baseline, a baseline based on what the stakeholder expects, or a field study to establish one.
3. **The stop rule.** Decide upfront what result means you continue, and what means you stop. In the government programmes we design, we write this rule before anyone trains a model. If you write it later, the pilot just becomes a subscription.

This is the leaders' job. It is not the vendor's, and it is not only the IT team's.

There is a template for this in [templates/pilot-prenup.md](../templates/pilot-prenup.md).

## Targets and kill thresholds

Most pilots publish targets. A target does not work as accountability. When the date arrives and the number is short, the usual response is that progress was made, just not at the speed hoped, and the pilot continues.

A kill threshold is the floor below which the pilot pauses, is restructured, or ends. When it is breached, it should trigger a response that was written down in advance. If you are funding a pilot, ask for the thresholds. If you are running one, set them.

## Look at the institution and the data first

A lot of AI conversations in government start at the use case: the model, the pilot, the tool. A more basic question comes first. Does the institution have the data infrastructure, the ownership, the internal capability and the decision-making habits to sustain this beyond the initial effort? Often the honest answer is not yet. That does not mean waiting. It means starting with an honest look at where the institution actually is, not where the pitch deck assumes it is.

The same applies to data. Governments collect a lot of it, but it often sits in departments that were never designed to share it, in systems that do not talk to each other, recorded inconsistently by people working under pressure. Before an AI initiative, look at what the data actually looks like when you open the records. In my own public health work, data quality has been the biggest challenge in building the models. Some data is not stored at all. And where there are no clear data sharing policies, decisions get delayed, or data that exists does not get shared.

Approval pathways can also be unclear: who approves, who accredits, and what applies when government-collected data is used to build a model, sometimes with support from a foreign donor.

## Spend time where the work happens

On a product podcast in April 2026, I said that people building products in this sector should spend more time in the field than in offices. Sitting through one interview is not enough. The way things work on the field changes, so you have to build along with the users, which means more time with them.

I have also written that the deployments I have seen survive are usually run by people who are comfortable spending months in a district learning the workflow before designing anything. The ones that struggle are often the ones where the team moved before it should have.

## Involve the people who influence adoption

At AI Village in September 2026, I said that in India, community leaders such as village elders, and cultural or religious leaders rather than political or administrative ones, often play a big role in whether a technology gets adopted and keeps being used. Getting their buy-in at the design stage matters. I also said that one policy or one system for everyone usually does not work across a country as varied as India, or across Africa, because things change every few kilometres. Solutions and policies need to be adapted locally.

## Public sources

- LinkedIn, 6 April 2026, on "fail fast" and pilots without a path to institutionalisation.
- LinkedIn, 18 May 2026, on kill thresholds.
- LinkedIn, 22 April 2026, on institutional readiness.
- LinkedIn, 20 April 2026, on the data reality.
- LinkedIn, 25 May 2026, on what makes a deployment take hold.
- Product Talk with Malthi SS, "Product Management in Social Good sector", 10 April 2026. https://www.youtube.com/watch?v=NCqB3A4qcLs
- ELCINA Industry Meet speech, New Delhi, 2 November 2026.
- AI Village, 9th edition, panel, 23 September 2026.
