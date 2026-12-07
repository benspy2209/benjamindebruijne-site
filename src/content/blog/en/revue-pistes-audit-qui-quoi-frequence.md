---
title: "Audit trail review: who, what, how often"
description: "What Annex 11, 21 CFR Part 11 and PIC/S expect from an audit trail review: who performs it, on what, at what rhythm, and how to record it."
date: 2026-12-07
rubrique: gxp
lang: en
tags: [GxP, CSV, Intégrité des données, Annexe 11, GAMP 5]
points:
  - "Annex 11 §9: trails available, legible, regularly reviewed"
  - "Frequency and roles are justified by the risk assessment"
  - "Review by exception rather than thousands of lines read"
---

"We have the audit trails." The sentence comes up at every internal audit, and it is often true: the system generates them. The next question makes far less noise: who looks at them, on what exactly, at what rhythm, and where is the evidence that the review took place?

This is the requirement everyone quotes and few sites can demonstrate. Here is what the texts say, and the method I apply so that a review fits inside the week instead of turning into a project.

## What the framework already asks for

On the European side, the applicable text is **Annex 11 of EudraLex volume 4** (*Computerised Systems*), revision 1 of January 2011. Its **section 9** says three things, and only three: consideration should be given, based on a risk assessment, to the system recording GMP-relevant changes and deletions (that is the audit trail); the reason for a change or a deletion must be documented; and audit trails need to be available, convertible to a generally intelligible form, and **regularly reviewed**. Note what is not there: no figure, no frequency, no job title. "Regularly" is something to justify, not to guess.

On the US side, **21 CFR Part 11** is a regulation, not a guide. Its **§ 11.10(e)** requires secure, computer-generated, time-stamped audit trails that independently record the date and time of actions that create, modify or delete an electronic record; record changes must not obscure previously recorded information; and that documentation is retained at least as long as the records concerned. Here too, the text mandates the **trail**, not a review cadence. With a nuance FDA set out itself in *Part 11 — Scope and Application* (2003): it announces enforcement discretion regarding the computer-generated audit trail requirements of § 11.10(e), while recalling that the underlying regulations (*predicate rules*) continue to apply. Enforcement discretion is not the removal of a requirement.

The "who, what, how often" comes from inspectors' documents. The guide **PIC/S PI 041-1**, *Good Practices for Data Management and Integrity in Regulated GMP/GDP Environments*, in force since 1 July 2021, asks for procedures defining which data belong in audit trails and how those trails are reviewed, in accordance with risk management principles. It states that **the frequency, roles and responsibilities of the review are based on a risk assessment**, according to the GMP/GDP value of the data. It expects the trails for an operation to be reviewed together with the other records of that operation and **before it is completed** (for example before batch release), the audit trail function to remain enabled and locked, and any deactivation or modification by an administrator to generate an entry of its own. It also places in self-inspection the review, by the quality unit, of a risk-based sample of logs.

The **MHRA**, in *GxP Data Integrity Guidance and Definitions*, revision 1 of March 2018, adds the two most useful elements in practice. First, the audit trail review is **documented** and forms part of routine data review where a risk assessment has identified it as necessary; its record carries an explicit statement as to whether issues were found or not. Second, it can be done by reading a list of relevant data **or** through an **exception report**: a validated search tool that identifies and documents predetermined "abnormal" data or actions.

Do not mix up the registers: **GAMP 5** 2nd edition (ISPE, 2022) recommends, it does not regulate. It distinguishes data audit trails from system logs and points towards review by exception. One last point of status, to be written as it stands: the revision of Annex 11 went through public consultation and the draft goes further on this subject, but no revised text has been published to date. The enforceable text remains the one from January 2011; check the current status on health.ec.europa.eu.

## The method, in five steps

1. **List the data, not the screens.** Start from the GxP records the system produces (analytical results, recipes, critical parameters, batch statuses) and not from its menu tree. For each one: who can create it, modify it, delete it, and by which route. This list is the only defensible basis for deciding what deserves a review.
2. **Name who reviews, at two levels.** First line: the department that generated the data, the only one able to judge whether a modification is plausible. Second line: the quality unit, which verifies that the review took place and takes a risk-based sample, typically through self-inspection. Both roles appear in the procedure, with their read access.
3. **Choose the frequency by risk, and write it down.** Two rhythms coexist without contradiction: an **event-driven** rhythm, where the trail is reviewed with the other records of the operation before that operation is closed, and a **periodic** rhythm for systems with no operation to close (document management, a ticketing tool, the configuration of a supervisory system). The choice is justified by the GMP value of the data, and the justification lives in the risk assessment, not in an email.
4. **Define what to look for.** A review without a search list turns into a reading exercise. The entries that almost always deserve attention: record deletions; result modifications after first entry; changes to critical parameters, alarm limits or the system clock; deactivation of the audit trail function; actions under a generic or shared account; aborted runs or results excluded from final processing, which the reviewer must be able to see as protection against selective reporting.
5. **Document the review itself.** Date, scope reviewed, query used, a positive statement ("no anomaly" or the list of discrepancies), signature, link to open deviations. Without that record, the review may well have happened; it is not demonstrable, and in an inspection that amounts to the same thing.

## What gets in the way in practice

**The 40,000-line export.** A system that can only export its trail in full makes manual review impossible, and an impossible review becomes a fictional one. The way out is not more people on it: it is the exception report, with a query tested and version-controlled like a validation deliverable. As long as the tool does not allow it, the workaround is documented — the questions and answers published on the European side accept that a printed audit trail report be manually linked to the record supporting release, as long as the functionality is not supported by the supplier.

**Confusing two different reviews.** The audit trail review looks at data and at user actions. The periodic review of the validated system looks at the state of the system: patches, deviations, changes, training, access rights. Both are necessary, at different rhythms, and folding the first into the second produces an annual data review: hard to defend on a system with a direct impact on quality.

**Access rights that drain the review of meaning.** If shared accounts persist, or if a business user keeps administrative rights allowing them to modify data outside the procedure, the trail records actions that cannot be attributed to anyone. The fix is then not in the review: it is in access management, and the review will prove nothing before that.

## Where to start, in six weeks

Weeks 1 and 2: a single system, the one whose data supports a release, and the list of GxP records it produces. Week 3: test the trail — what it captures, what it misses, what it can export, whether it can be switched off. Gaps get documented, not hidden. Week 4: the search list from step 4, then a dry-run review over a month of data; within an hour you will know whether direct reading holds up or whether an exception report is needed. Week 5: frequency and roles, attached to the existing risk assessment. Week 6: a short procedure, a review record form, and a first real signed review.

One point of interpretation will remain: how far down to go into system logs, and what belongs to batch release rather than to a periodic review. To be confirmed with your Quality unit, not in a guide.

---

*Benjamin de Bruijne is Digital Technology SME at a Belgian biopharmaceutical group. He helps Labs, Manufacturing and Quality teams frame and validate their digital projects in GxP environments. [Profile and availability](/en/biopharma/).*
