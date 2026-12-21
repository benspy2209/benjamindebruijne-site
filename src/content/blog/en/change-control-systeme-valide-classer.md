---
title: "Change control on a validated system: classify before you act"
description: "What Annex 11 and Annex 15 ask of changes, how to assess impact, size the re-testing, and the three traps that cost the most."
date: 2026-12-21
rubrique: gxp
lang: en
tags: [GxP, CSV, Change control, Annexe 11, GAMP 5]
points:
  - "Classify the change before sizing the re-testing"
  - "Annex 15 asks for impact assessment, not a full redo"
  - "A stale traceability matrix cancels the work"
---

A supplier announces a version upgrade for next quarter. The system is validated, used in production in a GxP environment (*Good x Practice*, the regulated good practices: manufacturing, laboratory, distribution), and the first question in the meeting is always the same: "do we have to revalidate everything?"

The answer is no, almost always. But it is not "we do nothing" either. In between sits a classification step that many teams skip, and it determines the rest: the volume of tests, the documents to reopen, the time spent.

## The framework already exists, and it says "controlled", not "redo everything"

The European obligation comes from **Annex 11** of EudraLex Volume 4 (*Computerised Systems*), January 2011 revision, the text in force published by the European Commission. Its **section 10, "Change and Configuration Management"**, fits in one sentence: any changes to a computerised system, including system configurations, should only be made in a controlled manner in accordance with a defined procedure. Controlled and proceduralised. Not revalidated.

**Annex 15** of the same Volume 4 (*Qualification and Validation*, October 2015 version) goes further on method. Its **section 11, "Change Control"**, requires planned changes that may affect product quality to be formally documented and their **impact on the validated status or control strategy to be assessed**. Section 11.4 names the tool: quality risk management is used to evaluate a planned change to determine its potential impact on product quality, the pharmaceutical quality system, documentation, validation, regulatory status, calibration and maintenance — and to **plan for any necessary process validation, verification or requalification efforts**. Section 11.6 adds that supporting data is reviewed to confirm that the impact has been demonstrated prior to final approval.

**Chapter 1** of the same Volume 4 (*Pharmaceutical Quality System*, revision 3 of 2013) frames both ends: its point 1.4(xii) calls for the **prospective evaluation of planned changes and their approval prior to implementation**, including regulatory notification where required; its point 1.4(xiii) calls for an **evaluation after implementation** to confirm the quality objectives were met and that there was no unintended harmful effect on product quality.

On the US side, **21 CFR 11.10(k)(2)** is a regulation, not a guide: it requires revision and change control procedures maintaining an audit trail that documents time-sequenced development and modification of systems documentation. One nuance: the FDA guidance *Part 11 — Scope and Application* announces enforcement discretion for certain requirements, including 11.10(e) and 11.10(k)(2). That does not erase the CFR text, and the position in force is to be checked on fda.gov.

Guides, for their part, recommend. **ICH Q10** (*Pharmaceutical Quality System*, Step 5 text hosted by the EMA) makes change management one of its four elements; its section 3.2.3 starts from risk, with a depth of evaluation proportionate to it, cross-functional teams, criteria defined in advance and a post-implementation review. **GAMP 5** Second Edition (ISPE, 2022) separates two moments: Appendix M8 for the project, Appendix O6 for the operational phase, which covers among other things changes at a cloud service provider and the relationship with IT and service-provider processes. **PIC/S PI 041-1** (*Good Practices for Data Management and Integrity*, adopted 1 June 2021, in force since 1 July 2021) expects modifications to systems to be restricted and subject to change control.

One calendar point, not to be confused with the text in force. The European Commission has put a revision of Annex 11 and Chapter 4 out for consultation, plus a new Annex 22 on artificial intelligence; the consultation page announces enhanced requirements for lifecycle management. The draft broadens the wording on changes (configuration, hardware, software, platform, operating system) and provides that a significant change which may impact product quality, patient safety or data integrity should be subject to requalification and validation. Its numbering differs from the 2011 one. No procedure is built on a draft: the status in force is to be checked on the EudraLex pages.

## The method in six steps

1. **Describe the change, not the intention.** "Version upgrade" is not a description. What helps: which components move, which functions are touched, which interfaces, which data, and what does not move. A form that cannot answer that cannot support an impact assessment.
2. **Assess impact in three directions.** GxP first: does the function touched serve to decide on the quality of a batch, a result, a release? Data next: electronic records, signatures, audit trails, reports. Interfaces last, the ones people forget: a change of output format is paid for next door.
3. **Classify, and own the class.** Three classes are enough in most quality systems: minor (no GxP or data impact, documentation updated and that is all), major (GxP or data impact, targeted re-testing, Quality approval before implementation), emergency (a fix needed right away, with written justification and the file regularised within a deadline set by the procedure). Classification is a traced, signed decision, not a ticked box.
4. **Size the re-testing on risk, not on habit.** Annex 15 asks that *necessary* validation, verification or requalification efforts be planned — necessary is the word. In practice: the functions touched, the critical functions downstream, and a regression sample on the rest. What is not touched is not re-tested, and that decision is written down with its justification.
5. **Update the documentation and the traceability matrix.** This is the step that gets postponed and costs the most at inspection. Specifications, configuration, user procedures, the matrix linking requirement, specification, test and result: if the matrix no longer reflects the system, the re-testing is no longer demonstrable.
6. **Close with a post-implementation review.** Point 1.4(xiii) asks for it. A week or a month later, depending on risk, with a look at the incidents since.

## What blocks in practice

**The emergency that short-circuits the procedure.** A fix goes in on a Friday evening, the file follows "later", and later never comes. The answer is not to ban emergencies, it is to plan for them: who authorises, what justification, what deadline for regularisation, and a review of those cases at the next committee.

**The change that comes from the supplier.** On a hosted system, the supplier updates its environment on its own calendar. If the quality agreement does not provide for prior notification of impacting changes and a right to postpone, internal change control discovers them after the fact. That is as much a contract point as a procedure point.

**The cumulative effect.** Ten minor changes, each correctly classified, can move the system far from its documented state. This is what periodic review is for: Annex 11 asks that systems be periodically evaluated to confirm that they remain in a validated state, and the history of updates is one of the inputs to cover. The review is the safety net of change control.

## Where to start, in six weeks

Week 1: list, over the last twelve months, the changes made to one validated system. Week 2: reclassify them retrospectively against the three-class grid and count those with no trace of an impact assessment. Weeks 3 and 4: write a one-page impact grid (GxP, data, interfaces, documentation to reopen, proposed re-testing) and test it on two real changes. Week 5: check the system's traceability matrix against its current configuration. Week 6: review the grid and the gaps with Quality, and settle the handling of emergency changes.

The gain is not writing more. It is deciding faster, with a file that stands up when an inspector asks why that particular change was not re-tested. On points of interpretation — what counts as significant — your Quality unit decides, with the applicable text in hand.

---

*Benjamin de Bruijne is Digital Technology SME at a Belgian biopharmaceutical group. He helps Labs, Manufacturing and Quality teams frame and validate their digital projects in GxP environments. [Profile and availability](/en/biopharma/).*
