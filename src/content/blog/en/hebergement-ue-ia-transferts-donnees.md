---
title: "Hosted in Europe: what the claim guarantees, and what it leaves out"
description: "Servers in Europe does not mean no transfer: what Chapter V of the GDPR requires before you plug an AI tool into your company data."
date: 2026-12-09
rubrique: ia
lang: en
tags: [IA, RGPD, Hébergement, PME, Transferts]
points:
  - "Hosting in Europe is not a GDPR requirement"
  - "Remote access from outside the EU can be a transfer"
  - "The transfer analysis comes before, not after"
---

"Our data stays in Europe." That is the sentence that most often ends the discussion when an SME picks an AI tool. It is also the one that leaves the most questions open.

The claim is reassuring because it sounds geographical: the files are here, not elsewhere, case closed. The regulation does not think in kilometres, though. It thinks in **transfers**: who accesses what, from which country, under which safeguards.

## What is true in 2026

The applicable text is **Regulation (EU) 2016/679**, the GDPR. Its **Chapter V**, Articles 44 to 50, covers "transfers of personal data to third countries".

First surprise: the GDPR **does not require** you to keep data in Europe, and does not forbid you from taking it out. It frames the conditions. **Article 44** sets the general principle: a transfer, including an onward transfer to another country, is only possible if the conditions of the chapter are met, so that the level of protection guaranteed by the regulation is not undermined.

Two main routes, in decreasing order of comfort. **Article 45** allows the European Commission to find that a country offers an **adequate** level of protection: the transfer then needs no specific authorisation. The Commission keeps the list on its adequacy decisions pages: Switzerland, the United Kingdom, Japan, South Korea, Brazil and a dozen others. It moves.

The **United States** case deserves to be read slowly. On **10 July 2023** the Commission adopted an adequacy decision under the **EU–US Data Privacy Framework**, which does not cover "the United States" but the **organisations certified** under that framework. The first review, published on **9 October 2024**, concludes that the US authorities have put in place the structures and procedures needed for it to work properly. The decision has no fixed expiry date. I found no more recent status on the official domains: before relying on that framework, check on the Commission's EU–US data transfers pages that the decision is still in force, and that **your** provider is indeed certified.

**Article 46** covers the rest: without adequacy, you need **appropriate safeguards**, together with enforceable rights for the people concerned. The common instrument is the set of **standard contractual clauses** of **Commission Implementing Decision (EU) 2021/914 of 4 June 2021**, built in modules according to the transfer scenario.

One last marker: the AI Act does not replace the GDPR. **Article 2(7) of Regulation (EU) 2024/1689** states that Union law on the protection of personal data, privacy and the confidentiality of communications applies to personal data processed in connection with the rights and obligations laid down in that regulation.

## What "hosted in Europe" does not settle

**Remote access.** The point most often missed. In the final version of its practical guide on transfer impact assessments (2025), the CNIL writes that remote access, from a third country, to data stored in the European Economic Area constitutes a transfer — provided that the activity is carried out by an entity legally distinct from the exporter. A support team working from another continent on a database that never left Frankfurt is a transfer, even if no file is copied. The guide rules out the opposite case: an employee consulting their employer's database while travelling.

**The processing chain.** Your provider has providers. **Article 28** states that a processor shall not engage another processor without the prior written authorisation of the controller, specific or general; in the second case it informs the controller of intended changes — which leaves the possibility of objecting — and remains fully liable to you for the sub-processor's obligations.

**Requests from foreign authorities.** **Article 48** provides that a decision of a court or an administrative authority of a third country requiring the disclosure of data is neither recognised nor enforceable in the Union, except on the basis of an international agreement in force such as a mutual legal assistance treaty; and that the controller or processor must inform the supervisory authority without delay and obtain its prior authorisation. Recital 115 gives the intent: the extraterritorial application of certain laws may impede the protection of the regulation. The same reading appears in the **Schrems II** judgment **(C-311/18)**: safeguards must ensure a level of protection essentially equivalent to that guaranteed within the Union, taking into account possible access to the data by public authorities of the third country.

## The method, in six steps

1. **Draw the journey of the data**, not the technical architecture. One page: who enters it, in which tool, where it is stored, who holds an administration access, which providers operate behind it.
2. **Qualify the roles, flow by flow.** The Belgian data protection authority points out that a processor which determines the purposes and means of a processing operation is a controller for it, obligations included (Article 28(10)).
3. **List hosting countries and access countries**, separately: two columns, not one. The CNIL recommends checking the remote accesses of the provider and its sub-processors, and, in the contract, requiring prior agreement in the event of a change of country, while reserving the option of limiting transfers to the EEA or to adequate countries.
4. **Pick the transfer basis for each flow**: adequacy (Article 45) or appropriate safeguards (Article 46, the 2021/914 clauses), with the processing contract also covering Article 28.
5. **Run the analysis before the transfer, not after.** The CNIL is clear: the transfer impact assessment must be carried out before transferring, as soon as you rely on an Article 46 instrument. The Belgian data protection authority asks (recommendation 01/2018) that the data protection impact assessment describe the safeguards applicable to international transfers.
6. **Record the result in the register.** **Article 30** requires it to show the categories of recipients, including those in third countries, and, where applicable, the transfers with identification of the country.

## What gets in the way in practice

**"The provider answered Europe, so we stopped there."** The Belgian data protection authority points out that the controller must verify its processor's safeguards before the engagement and during it, audits at regular intervals being one of the means. A decision on the merits of its Litigation Chamber, **278/2026 of 9 October 2026**, deals with exactly this point in relation to a videoconferencing tool: according to the decision published on autoriteprotectiondonnees.be, the central finding is not the use of the tool, but the absence of a transfer risk analysis despite relying on the 2021 clauses, in the light of Articles 5(2) and 24 of the GDPR and of Schrems II. I only had access to extracts: read the full text before using it.

**The clauses taken for an umbrella.** Signing them does not close the analysis, it starts it. The CNIL writes that, outside an adequacy decision, contractual and organisational measures are not enough to prevent possible access by local authorities and must be supplemented by technical measures. For the most sensitive databases, it recommends no transfer outside the EU and a host subject exclusively to European law or certified — a point of interpretation to confirm with your counsel.

## Where to start, in two weeks

**Week 1: the map.** The journey of the data for the two or three AI uses actually in service, the two columns for hosting and access, and an email to the provider with three questions, not thirty: where is the data stored, who accesses it and from which country, who are your sub-processors and where are they established. The 2026 HAS-CNIL guide on AI in care settings states a rule that is useful beyond healthcare: do not sign if the data route is not documented.

**Week 2: the writing.** The transfer basis chosen for each flow, the dated risk analysis, the register up to date, and an internal usage policy — the CNIL recommends one in its questions and answers on generative AI, along with reversibility and end-of-contract clauses.

Two half-days, once, then a review with every new tool. The point is not the file, it is being able to answer in one minute, six months from now, the question "where does our data go, and who can read it". In most SMEs I see, nobody knows. And it is that ignorance, not the location of the server, that costs dear the day someone asks.

---

*Benjamin de Bruijne is an independent digital and AI consultant in Belgium. He automates repetitive work for SMEs and puts AI where it removes a specific chore. [Astérisme: AI inside your processes](https://asterisme.ai/).*
