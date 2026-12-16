---
title: "Choosing an LLM for your company: six questions before the demo"
description: "Before comparing AI tools: frame the task, the data, your AI Act role, the GDPR contract and the way out. Six questions to ask first."
date: 2026-12-16
rubrique: ia
lang: en
tags: [IA, LLM, AI Act, RGPD, PME]
points:
  - "Frame the task before you look at any tool at all"
  - "Deployer or provider: the role changes your duties"
  - "The GDPR contract says what the tool does with your data"
---

The request almost always arrives in the same order: "we'd like an AI tool, which one should we take?" And the meeting turns to model names before anyone has said what they will be used for.

That is the reverse of the order that works. An **LLM** (large language model: a model trained to produce text) is not a purchase, it is a process step handed over to a machine. As long as the step has not been described, no demonstration can be conclusive, because there is nothing to conclude.

Here are the six questions I ask before opening any tool at all. They name no vendor, and that is deliberate: what decides is your task and your contract, not a brand.

## What is true in 2026

Three markers before we start.

**Use has become common.** In the **Statbel** survey on ICT usage in enterprises, more than one enterprise in three — **34.5%** — used at least one artificial intelligence technology in 2025, and technologies performing analysis of written language concerned almost a quarter of enterprises (23%). Statbel's release calendar announces for **3 December 2026** a publication titled "Now one Belgian enterprise in two uses artificial intelligence"; I could not confirm its figures on the site, so I quote the 2025 ones and point you to statbel.fgov.be for the most recent edition.

**The regulation has roles, and you hold one.** **Regulation (EU) 2024/1689** (the AI Act) distinguishes, in its **Article 3**, the **provider**, who develops an AI system or a general-purpose AI model and places it on the market or puts it into service under its own name or trademark, and the **deployer**, who uses a system under its own authority — except for personal non-professional use. If you buy a subscription and use it to work, you are a deployer. **Article 25** does provide, however, that a deployer may be treated as the provider of a high-risk system in certain circumstances, in particular where it puts its name or trademark on a system already placed on the market.

**The calendar is moving.** **Regulation (EU) 2026/1744 of 8 July 2026**, published in the Official Journal of 24 July 2026 and known as the "digital omnibus" on AI, amended the AI Act. The rewritten **Article 4** asks providers and deployers to take measures to support the development of AI literacy among their staff, without requiring them to guarantee any specific level for any given individual. The transparency obligations of **Article 50** have applied since 2 August 2026, and the rules on the high-risk systems of Annex III have been postponed to **2 December 2027**. Check the version in force on eur-lex.europa.eu before quoting an article in an internal procedure.

And the AI Act does not replace the **GDPR**, Regulation (EU) 2016/679: as soon as personal data is involved, both apply.

## The three framing questions

**1. Which step exactly, and what is the deliverable?** Not "write our emails" but "produce a first draft reply to incoming quote requests, from the email received and our service price grid". One step, one input, one output. If you cannot write it in two lines, the problem is not the tool: it is that the step is not stabilised, and a machine will not stabilise what a human cannot describe.

**2. How will we know it works?** Write the criterion before the demonstration, otherwise the demonstration will manufacture it. A usable criterion is observable and dated: "on thirty real requests from last week, the first draft is usable after review in at least twenty cases, and the review takes less than three minutes". You will notice that this criterion says nothing about the model. It talks about your Monday morning.

**3. Which data goes in, and which will never go in?** Make two lists, short ones. What goes in: the text of the email, the service price grid. What does not: personnel files, medical records, contracts under a confidentiality clause. That second list is the more useful of the two, because it is the one you will be asked about later.

## The three contract questions

**4. Which role do we hold, and what does that imply?** Deployer, in almost every case. On the GDPR side, the **CNIL** states that in the deployment of an AI system, the deployer is in the majority of cases the controller for the personal data processing linked to its use. Controller means: you answer for the purpose and the means, not the provider. And under Article 4 of the AI Act, it is for you to take measures so that the people using it know what they are dealing with.

**5. What does the contract say about what happens to our data?** **Article 28 of the GDPR** gives the list of questions, and it is a short one. The processor processes the data only on **documented instructions** from the controller (paragraph 3, point a). It may not engage **another processor** without prior written authorisation, specific or general, and must flag any intended addition so that you can object (paragraph 2). It must make available to you all the information necessary to demonstrate compliance with its obligations and allow for audits, including inspections. The European Commission has published a set of standard controller-to-processor contractual clauses in **Implementing Decision (EU) 2021/915 of 4 June 2021**: referring to it saves rewriting what already exists. An important point on training: the reuse of data by a processor for its own purposes requires, in principle, the prior written agreement of the controller, as the guide published jointly by the HAS and the CNIL on AI in care settings recalls. In other words, this is not a checkbox in an interface: it is a clause.

**6. How do we get out?** Three things to check before signing, not after: are your contents exportable in a format readable elsewhere; are your usage instructions (the prompts your teams have written) kept outside the tool; and does the task remain doable by hand for a week if the tool goes down. If the answer to the third is no, you have not automated a chore, you have created a dependency.

## What gets stuck in practice

**People compare models instead of framing tasks.** This is the main trap, and it costs weeks. Two tools look equivalent on a demonstration and diverge completely on your thirty real files. The selection work is the preparation of the test set, not the reading of product sheets.

**Personal accounts bypass the contract.** While management negotiates, teams are already pasting document extracts into free accounts opened in their own name. All the contractual work of question 5 becomes decorative. The answer is not a ban alone: it is to provide a properly framed tool quickly enough, and to say clearly, in writing, what does not leave the house.

**Nobody is named to review.** An unreviewed first draft is an uncontrolled output. Name the person who reviews, and give them time: if the review is not in their workload, it will not happen, and the criterion of question 2 is the first thing to collapse.

## Where to start, in two weeks

Week 1: write down the step, the success criterion and the two data lists (questions 1 to 3), on one page. Build the test set: thirty real cases, anonymised, already handled, with the answer you consider correct.

Week 2: run the test set, read the contract and the sub-processing clauses (questions 4 to 6), and decide — including "no, not this step". A reasoned no in two weeks is worth more than a twelve-month subscription decided in a meeting.

On points of legal interpretation, and as soon as sensitive data enters the equation, have it confirmed by your counsel or your DPO.

---

*Benjamin de Bruijne is an independent digital and AI consultant in Belgium. He automates repetitive work for SMEs and puts AI where it removes a specific chore. [Astérisme: AI inside your processes](https://asterisme.ai/).*
