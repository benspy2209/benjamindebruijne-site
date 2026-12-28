---
title: "Training the users of a GxP system: what must stay documented"
description: "What Annex 11, GMP Chapter 2 and 21 CFR 211.25 ask about training the users of a validated system, and how to keep the evidence."
date: 2026-12-28
rubrique: gxp
lang: en
tags: [GxP, CSV, GAMP 5, Annexe 11, Formation]
points:
  - "Annex 11 wants qualifications, not just a signature sheet"
  - "Chapter 2 asks you to assess training effectiveness"
  - "Train on the system, not on the paper procedure alone"
---

The system is validated, the test scripts are signed, go-live has happened. Three weeks later a user enters a result in the wrong field, and the question in the meeting becomes: "had they been trained?"

This is the item handled at the end of a project, fastest, and with the least evidence: a signature sheet, a list of names, a 40-slide deck. During an inspection that is rarely enough, and the texts have said so for a long time.

## The framework already exists, and it talks about qualification before training

The European requirement on computerised systems comes from **Annex 11** of EudraLex Volume 4 (*Computerised Systems*), January 2011 revision, the text published by the European Commission. Its **Personnel** section holds two ideas: **all personnel should have appropriate qualifications, level of access and defined responsibilities** to carry out their assigned duties, and there should be close cooperation between the relevant people — Process Owner, System Owner, Qualified Persons and IT.

Notice what Annex 11 does not say: no content, no frequency, no format. It ties qualification, **level of access** and responsibilities together. If a user holds an approval right in the system, they must be qualified to approve; if nobody can demonstrate it, the problem is the access right, not the training.

The detail sits elsewhere in the same Volume 4. **Chapter 2 (*Personnel*)**, in the version published by the Commission (dated March 2014), asks the manufacturer to train all personnel whose duties take them into production, storage areas or control laboratories — technical, maintenance and cleaning staff included — with **programmes approved** by either the head of Production or the head of Quality Control, as appropriate. And it adds the sentence that changes the work: **continuing training should also be given, and its practical effectiveness should be periodically assessed**. Paragraph numbering varies between versions of the chapter; check the one in force on the EudraLex pages before quoting it in a procedure.

The documentation chapter of the same volume lists, among the records a manufacturer keeps, **verification of the effectiveness of training**. So the assessment is not an optional good practice: it is an expected record.

## What regulation requires, what guidance recommends

On the US side, **21 CFR 211.25(a)** is a regulation. It requires training in current good manufacturing practice to be **conducted by qualified individuals, on a continuing basis and with sufficient frequency** so that employees remain familiar with the requirements applicable to them. The text sets **no interval**: no annual obligation, no mandated refresher every two years. Justifying the frequency you choose is on you.

**21 CFR 11.10(i)** targets systems directly: it calls for a **determination that persons who develop, maintain or use** electronic record and electronic signature systems have the education, training and experience to perform their assigned tasks. The FDA guidance *Part 11 — Scope and Application* announces enforcement discretion on some Part 11 requirements, but states that it intends to enforce the other provisions, including controls in section 11.10; 11.10(i) is among them. Current status to be checked on fda.gov.

Guidance, on the other hand, recommends. **PIC/S PI 041-1** (*Good Practices for Data Management and Integrity*, adopted 1 June 2021, in force since 1 July 2021) lists **training of staff** among the controls of data governance, and offers a sentence worth quoting in a project meeting: validation alone is not enough, systems also need administrative and physical controls **and** training of users. The **MHRA** guidance *GXP Data Integrity Guidance and Definitions*, revision 1 of March 2018, asks that data governance include training in data integrity principles and create an environment that **actively encourages reporting** of errors and undesirable results, under the accountability of senior management. Status to be checked on gov.uk: the site also hosts withdrawn versions. **GAMP 5** second edition (ISPE, 2022) remains the method reference: its framework and its ICH Q9 aligned risk approach are unchanged since the first edition.

One timing point, not to be confused with the text in force. The Commission has put a **revision of Annex 11** out for consultation, which handles training in a dedicated section: **system-specific** training matching assigned responsibilities and access privileges, and recurrent security awareness training whose effectiveness would be evaluated, for instance through simulated tests. This is a **draft**: the applicable text remains the 2011 one until the EudraLex pages say otherwise.

## The method: six steps

1. **Start from the role matrix, not the user list.** For each system role (entry, review, approval, administration), write down what the person can do and what they must know how to do. That is the link Annex 11 establishes between qualification and level of access.
2. **Define the need by difference.** An operator who knows the process needs training on the system; an IT administrator, the opposite. Train the gap, not the catalogue.
3. **Train in the environment, not on slides.** A useful session takes place in a training environment, with representative data and the real gestures: create, correct, justify the correction, approve, find the entry in the audit trail.
4. **Assess effectiveness, and choose how.** Scored exercise in the training environment, observation at the workstation, a quiz focused on the critical points: the forms vary. What matters is that the pass criterion is written before the session.
5. **Tie access to qualification.** The most effective rule: no active productive account until the training record is closed. It avoids the hardest situation to defend, access granted "in the meantime".
6. **Plan for maintenance.** Write down what triggers new training: a version change with user impact, a role change, an observed deviation, and a justified periodicity. The FDA aseptic processing guidance recommends that written procedures state when retraining or requalification is required.

## What an inspector looks at

Three consistencies. Between the **list of active accounts** and the training records: an account with no record is an easy observation. Between the **assigned role** and the training received: an approval right without training on approval raises the same question. And between **deviations** and training: when an investigation concludes "human error", a training action with no effectiveness assessment is a weak action.

## What gets in the way in practice

**The end-of-project peak.** Training a hundred people in two weeks before go-live guarantees sessions that are too short and incomplete records. Training is planned at the same time as the tests, not after.

**"Procedure" training replacing "system" training.** Having people read and sign a procedure proves reading, not competence.

**Temporary staff, contractors and support accounts.** These are the ones missing from the records, and often the ones with the broadest rights. The point is handled in the contract or the technical agreement, with the same logic as in-house.

## Where to start: six weeks

Weeks 1 and 2: build the roles / rights / expected competences matrix for **one** system, and compare it with the real list of active accounts. Week 3: write the programme per role, with the pass criterion of each assessment, and have it approved as Chapter 2 asks. Week 4: build the assessment exercise. Week 5: handle the gaps from step 1 in risk order, starting with approval rights. Week 6: write the maintenance rule into the procedure and its trigger into change control.

This is not a training project, it is an alignment between what your systems allow and what you can demonstrate. The interpretation points — the form of the assessment, the periodicity chosen, how contractors are handled — are to be confirmed with your Quality unit.

---

*Benjamin de Bruijne is Digital Technology SME at a Belgian biopharmaceutical group. He helps Labs, Manufacturing and Quality teams frame and validate their digital projects in GxP environments. [Profile and availability](/en/biopharma/).*
