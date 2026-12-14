---
title: "Qualifying a SaaS vendor in GxP: the ten questions to ask"
description: "The cloud takes nothing away from the regulated user's responsibility. Ten questions to ask a SaaS vendor before signing, and what the texts really require."
date: 2026-12-14
rubrique: gxp
lang: en
tags: [GxP, CSV, GAMP 5, Annexe 11, Cloud]
points:
  - "The cloud moves the work, never the responsibility"
  - "Written agreement, showable documentation, data access"
  - "The decision to audit is justified by risk"
---

A business team arrives with a SaaS tool already chosen, the demo done, the budget ready. The question that then lands on IT and Quality is always the same: what do we ask the vendor, and how far does our responsibility go when the system runs on their side?

The short answer fits in one sentence: the cloud moves the work, it does not move the responsibility. Here are the ten questions I ask before signing, and the text behind each one.

## What the framework already asks for

On the European side, the applicable text is **Annex 11 of EudraLex volume 4** (*Computerised Systems*), revision of January 2011. Its **section 3** deals with suppliers and service providers: written agreements are needed with any third party that provides, configures, validates, maintains or hosts a GMP computerised system, and those agreements must spell out each party's responsibilities. The competence and reliability of a supplier are key factors when selecting a product or a service provider. The need for an audit, for its part, is decided **on the basis of a risk assessment**. And quality system and audit information relating to suppliers or developers must be made available to inspectors on request.

**Chapter 7 of EudraLex volume 4**, *Outsourced Activities* (revision 1, applicable since 31 January 2013), completes the picture for any outsourced activity. A written contract clearly establishes the duties of each party. The contract giver remains **ultimately responsible** for ensuring that processes are in place to control outsourced activities; it assesses the legality, suitability and competence of the provider before outsourcing, supplies the information needed to perform the work, monitors performance and reviews the records. The contract acceptor may not subcontract without the contract giver's prior evaluation and approval, nor introduce any unauthorised change liable to affect quality. The contract must allow the contract giver to audit the outsourced activities, including those performed by approved subcontractors.

On data integrity, the **MHRA** (*GxP Data Integrity Guidance and Definitions*, revision 1 of March 2018) is the most directly useful document on the cloud. It explicitly targets IT suppliers and service providers, cloud included (SaaS, PaaS, IaaS), and asks for attention to the service provided and to the **ownership, retrieval, retention and security** of the data. It asks that the geographic location of the data, and the impact of the laws applicable there, be considered.

On the American side, **21 CFR Part 11** is a regulation, not a guide. Its **§ 11.10(b)** requires the ability to generate accurate and complete copies of records, in human readable **and** electronic form, suitable for inspection, review and copying by the agency. Its **§ 11.10(e)** wants audit trails retained for at least as long as the records concerned and available for agency review and copying. A nuance FDA set out itself in *Part 11 — Scope and Application* (2003): it announces enforcement discretion on both points, while recalling that the predicate rules continue to apply. Enforcement discretion does not erase the requirement.

Two markers not to confuse. **GAMP 5** 2nd edition (ISPE, 2022) **recommends**: its Appendix M2 covers supplier assessment (reasons for assessment, performing and reporting the audit, acceptance or rejection, corrective actions, re-evaluation, joint and shared audits, supplier certification), and the 2nd edition extended those management appendices to the assessment of cloud service providers. The **PIC/S PI 041-1** guide, *Good Practices for Data Management and Integrity in Regulated GMP/GDP Environments*, has been in force since 1 July 2021. Finally, one status point, to write exactly as it stands: the Annex 11 revision has gone through public consultation, and the draft goes further on the oversight of service providers. No revised text is published to date; the inspectors working group's work plan targets a final text for the fourth quarter of 2026. The enforceable text remains the one of January 2011: check the status in force on health.ec.europa.eu.

## The ten questions

1. **What exactly does the written agreement cover, and who does what?** Hosting, configuration, validation, maintenance, support: Annex 11 wants responsibilities spelled out, Chapter 7 wants duties clearly established. A commercial contract that talks about uptime and licences, with no quality schedule, answers neither.

2. **What remains on my side in the validation?** Relying on the vendor's qualification is legitimate, but the contract giver remains ultimately responsible. What is never delegated: the intended use, the requirements, the tests of that use, the training, the procedures.

3. **What documentation can I show an inspector?** Not "do you have documentation", but: which documentation, in what form, within what time, and with what assistance from you during an inspection. Annex 11 asks that quality system and audit information be available on request.

4. **Where is the data physically, and under which jurisdiction?** The MHRA asks that location and applicable laws be considered. An answer along the lines of "in the European Union" deserves the next question: in which country, and what about backups and support outside the zone?

5. **Who owns the data, and how is it retrieved?** Ownership, export format, completeness, cost, lead time, and what happens at the end of the contract. Nobody looks at this point at signature; everybody discovers it three years later.

6. **Is timely access to data, metadata and audit trails guaranteed?** For you **and** for the national competent authority on request. To be compared with § 11.10(b) if the system falls within the Part 11 scope: accurate and complete copies, human readable and electronic.

7. **Who changes what, and with whose agreement?** In a SaaS, versions are imposed. Chapter 7 forbids the provider from introducing an unauthorised change liable to affect quality: translate that into notice periods, usable release notes, a test environment available before go-live, and a right of refusal for changes with GMP impact.

8. **Who are the subcontractors, and can I audit them?** Hosting provider, offshore support, managed-services subcontractor. Chapter 7 requires your prior evaluation and approval for any subcontracting, and asks that the contract allow the audit of outsourced activities, including at approved subcontractors.

9. **Backup, restore, archiving: written and tested?** The MHRA asks that business continuity arrangements be included in the contract **and** tested, and that responsibilities for archiving and continued readability of the data be defined throughout the retention period. A backup commitment without a demonstrated restore is worth nothing.

10. **Audit on documents, on site, or shared?** The decision is justified by risk, not by habit. GAMP 5 describes performing an audit, joint and shared audits and supplier certification: for a vendor that refuses an on-site audit, a documented questionnaire plus a recent third-party audit report may be enough, if the risk assessment says so and if it is written down.

## What gets in the way in practice

**The questionnaire sent after signature.** The ten questions only have value while commercial leverage remains. After signature, a refused audit or a missing export becomes your problem, not the vendor's.

**Confusing certification with qualification.** An ISO/IEC certification of the provider tells you about its management system; it is not an assessment of your use, nor a qualification of your instance. It feeds the file, it does not replace it.

**The salesperson's "it's validated".** A vendor does not validate your system: it qualifies its product and its infrastructure. Validation is fitness for your intended use, in your environment, with your data. That point belongs to your Quality unit, to be confirmed with them.

## Where to start: six weeks

Weeks 1-2: write the intended use and the GMP impact on one page, then classify the system. Without that, none of the ten questions has an expected level of answer.

Weeks 3-4: send the ten questions to the vendor, in writing, with the evidence expected. Note the missing answers, they count as information.

Weeks 5-6: settle the audit decision through the risk assessment, draft the quality schedule (responsibilities, data access, changes, subcontractors, continuity, retention, exit) and have it signed with the contract, not after.

---

*Benjamin de Bruijne is Digital Technology SME at a Belgian biopharmaceutical group. He helps Labs, Manufacturing and Quality teams frame and validate their digital projects in GxP environments. [Profile and availability](/en/biopharma/).*
