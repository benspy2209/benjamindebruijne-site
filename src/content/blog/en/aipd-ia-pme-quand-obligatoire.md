---
title: "Impact assessment: when plugging in AI makes it mandatory"
description: "Before plugging an AI assistant into your files, Article 35 GDPR may require an impact assessment. When, who does it, and what goes in it."
date: 2026-12-30
rubrique: ia
lang: en
tags: [IA, RGPD, AIPD, PME, Conformité]
points:
  - "GDPR Article 35: the assessment comes before processing"
  - "Three cases in the regulation, plus Belgium's DPA list"
  - "Four parts: processing, necessity, risks, measures"
---

A thirty-person company wants to plug an AI assistant into its client files, to find a piece of information in ten seconds instead of ten minutes. The question almost always comes in the same order: the tool first, then "are we allowed to?".

The reverse order costs less. For some processing operations, the GDPR requires an impact assessment **before** go-live, not after. Here is how I decide, and which texts I rely on.

## What is true in December 2026

The reference text is **Regulation (EU) 2016/679**, the GDPR, and specifically its **Article 35**: the data protection impact assessment, or **DPIA**. The principle, as written: where a type of processing, in particular using new technologies, is likely to result in a **high risk** to the rights and freedoms of individuals, the controller shall, **prior to the processing**, carry out an assessment of the impact of the envisaged operations. The text also states that a single assessment may address a set of similar processing operations presenting similar high risks. In other words: one DPIA per use, not one per document.

Three families of processing are named in Article 35(3) and echoed in recital 91 of the regulation:

- **systematic and extensive evaluation** of personal aspects based on automated processing, including **profiling**, on which decisions about individuals are based;
- **large-scale** processing of special categories of data (health data, opinions, beliefs, sexual orientation), **biometric** data, or data relating to criminal convictions;
- **large-scale systematic monitoring** of a publicly accessible area.

The same article, in paragraph 4, requires each supervisory authority to establish and publish the **list** of processing operations subject to a DPIA on its territory; paragraph 5 also allows it to publish a list of operations exempt from one.

In Belgium that list exists: **decision No 01/2019 of 16 January 2019** by the Secretariat General of the **Data Protection Authority**, published in the Belgian Official Gazette of 22 March 2019 and in force since 1 April 2019. It covers, among other things, unique biometric identification in publicly accessible places, collecting data from third parties in order to refuse or terminate a service contract, large-scale processing of telecommunication or location data, large-scale observation of people's behaviour (including for advertising purposes), and analysis or prediction through connected objects. The DPA also publishes a **DPIA guide** (version 4.0, 21 April 2021) and a manual for prior consultation. I found no version of the list more recent than the 2019 one: check its current status on the DPA website before relying on it.

A useful marker comes from the **CNIL**, which is not the competent authority in Belgium but publishes detailed practical sheets on AI. In its sheet on impact assessments, it takes the view that for the development of all high-risk systems covered by the European AI regulation, a DPIA is **presumed necessary** as soon as personal data is involved; for foundation models and general-purpose systems, it considers one necessary in the majority of cases.

And the AI Act itself? It does contain an assessment, but not the same one. **Article 27** of Regulation (EU) 2024/1689 provides for a fundamental rights impact assessment, and its scope is narrow: bodies governed by public law, private entities providing public services, and deployers of high-risk systems referred to in points 5(b) and (c) of Annex III. There is also a calendar question: **Regulation (EU) 2026/1744 of 8 July 2026**, published in the Official Journal on 24 July 2026, deferred Sections 1 to 3 of Chapter III of the AI Act to **2 December 2027** for Annex III systems, and to 2 August 2028 for Annex I systems. So for an ordinary SME, the obligation that bites today is Article 35 GDPR, not the AI Act.

## How to know whether this concerns you

1. **Write the processing down in one sentence.** Who uses the tool, on which data, for what purpose, and what decision comes out of it. An assistant that summarises supplier contracts and an assistant that screens job applications are not the same processing, even under the same licence.
2. **Run through the three families in Article 35(3).** Application screening that ranks people ticks the first. An assistant plugged into medical files ticks the second. An assistant that summarises your own internal procedures, with no personal data, ticks nothing.
3. **Run through the DPA list.** It is more concrete than the regulation and it catches cases you do not see coming — observing behaviour for advertising purposes, for instance.
4. **If doubt remains, go back to the general test** in paragraph 1: high risk, taking into account the nature, scope, context and purposes. And seek the advice of your data protection officer if you have one: Article 35 requires the controller to do so where a DPO is designated.

## What goes in the assessment

Article 35(7) sets a minimum content. Four parts, in this order:

- a **systematic description** of the envisaged processing operations and the purposes of the processing, including, where applicable, the legitimate interest pursued;
- an assessment of the **necessity and proportionality** of the operations in relation to the purposes;
- an assessment of the **risks to the rights and freedoms** of the data subjects;
- the **measures envisaged** to address those risks. Recital 90 describes them as the measures, safeguards and mechanisms envisaged for mitigating the risk, ensuring the protection of personal data and demonstrating compliance with the regulation.

Three additions that often get forgotten. Paragraph 9 provides that the controller shall, where appropriate, seek the views of data subjects or their representatives — inside a company, that can mean talking to the teams before plugging the tool into their work. Paragraph 11 requires, where necessary, a **review** to assess whether processing is still performed in line with the assessment, **at least when the risk changes**. And Article 36 requires **prior consultation** of the supervisory authority where the assessment reveals a high risk you cannot mitigate.

## What gets in the way in practice

**First trap: mistaking the DPIA for the vendor's security sheet.** The document the vendor sends you describes their product. The DPIA describes *your* processing: your data, your purpose, your recipients, your retention period. The first feeds the second; it does not replace it.

**Second trap: doing it afterwards.** "Let's test first and sort out the paperwork later" is comfortable and contrary to the text, which says "prior to the processing". A pilot on real client data is already processing.

**Third trap: believing it is done once and for all.** AI tools change fast: a new model version, a new feature that sends documents somewhere else, a scope that goes from three files to four thousand. Each of those changes can alter the risk, and that is exactly the trigger in paragraph 11.

## Where to start

**Week 1.** One page, not ten. The processing in one sentence, the data involved, the purpose, the decision produced. Then the three families of Article 35(3) and the DPA list, ticked or not. Verdict at the bottom of the page: DPIA needed, or not.

**Week 2.** If it is needed, the four parts of paragraph 7 in a single document, with the measures you actually take — restricted access, no sensitive data in the tool, human review before any decision. If it is not needed, write down why, date it, file it. The day the question comes back, you have the answer and the reasoning behind it.

As soon as legal interpretation, health data or decisions affecting people are involved, have it confirmed by your counsel or your DPO. The framework is public and readable; the judgement call is the part someone has to sign.

---

*Benjamin de Bruijne is an independent digital and AI consultant in Belgium. He automates repetitive work for SMEs and puts AI where it removes a specific chore. [Astérisme: AI inside your processes](https://asterisme.ai/).*
