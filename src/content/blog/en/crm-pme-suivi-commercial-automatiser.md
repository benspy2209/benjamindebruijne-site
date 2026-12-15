---
title: "A CRM that fills itself: automating commercial follow-up"
description: "Automating an SME's commercial follow-up without turning the CRM into an unusable file: the six-step method, the rules and the traps."
date: 2026-12-15
rubrique: automatisation
lang: en
tags: [Automatisation, CRM, RGPD, PME, Prospection]
points:
  - "A CRM fills from traces, not from typing"
  - "An objection to direct marketing is honoured, no debate"
  - "An automatic score sorts, it never decides alone"
---

An installer sums up his commercial follow-up in one sentence: the quotes are in the mailbox, the follow-ups are in his head. He signed about a dozen projects this year and he is sure three slipped away, without knowing which ones.

The reflex, at that point, is to buy a CRM — customer relationship management software — and copy everyone into it. Six weeks later the CRM is half filled, nobody updates it any more, and follow-ups still run on memory. The tool was not the problem: filling it had become one more chore, competing with billable work.

A CRM that lasts is a CRM nobody fills by hand. Here is how I get there, and what the Belgian framework imposes along the way.

## What is true in 2026

**Prospecting by email in Belgium is regulated.** The FPS Economy (economie.fgov.be), in its frequently asked questions on spamming, recalls that article XII.13, §1 of the Code of Economic Law prohibits using email for advertising without the recipient's prior, free, specific and informed consent: this is the opt-in principle. The FPS describes two exceptions. The first covers your own customers, under three cumulative conditions: the contact details were obtained directly during a sale or a service, the advertising concerns analogous products or services, and an opportunity to refuse was offered at collection. The second covers recipients that are legal persons — a message addressed to a company may not go to an employee's personal address without their consent. Two points weigh heavily here: the burden of proving consent falls on the sender, and every advertising message must carry an address allowing the recipient to object. The FPS page is a few years old; the consolidated text of Book XII should be checked with your counsel.

**The GDPR governs the record itself, not only the sending.** Regulation (EU) 2016/679, published on EUR-Lex, allows processing based on the controller's legitimate interest (article 6(1)(f)). The Court of Justice of the European Union recalls that article 6 lists the grounds of lawfulness exhaustively and must be interpreted restrictively, and that a commercial interest may in principle constitute a legitimate interest, but only within the limits of what is strictly necessary and after balancing the interests at stake. Article 13(1)(d) requires that this interest be stated at the time of collection.

**Objection to prospecting is unconditional.** Article 21(2) of the GDPR gives the right to object at any time to processing for prospecting purposes, including profiling related to it, without giving reasons. The Data Protection Authority (autoriteprotectiondonnees.be) calls this right unconditional and writes that it must be taken into account at any time, without justification from the person. Article 21(4) requires that it be brought to the person's attention at the latest at the time of the first communication, clearly and separately.

**There is an order of magnitude for retention periods.** The CNIL, in France, published a reference framework on the management of commercial activities and an associated FAQ: prospect data may be kept there for three years from collection or from the last contact coming from the prospect, a click on a link counting as contact while the mere opening of an email should not. For customers, the period runs during the relationship and then three years after it ends. The CNIL recommends keeping for at least three years the information needed to honour an objection. These periods are indicative, and a French recommendation is not a Belgian obligation: to be confirmed with your counsel.

## The method in six steps

1. **Write down the three questions the CRM must answer.** Usually: who is waiting for a quote, who has not replied for more than X days, and how much I can sign this quarter. Any field that serves none of these answers leaves the creation form. Article 5(1)(c) of the GDPR imposes minimisation, and the Court of Justice sees it as an expression of proportionality; in practice, it is what makes the record fillable.

2. **Fill from traces, never from typing.** A contact form, an email arriving on the generic address, a quote issued: each is a timestamped trace that already exists. It is the trace that creates the record, not a person. At one practice, the rule "every email from an unknown sender creates a record marked *to qualify*" was enough to make the CRM exist; qualification stays human.

3. **One person, one record.** Define a single matching key — the email address in lower case, or the company number — and have it applied on import as well as on automatic creation. Without it, the same prospect exists in three copies and gets three follow-ups. Accuracy is a principle in its own right, in article 5(1)(d).

4. **One single place for the next step.** Every active record carries two pieces of information: the next action and its date. Automation does exactly one thing — surface each morning the records whose date has passed. No email leaving on its own towards a prospect: a list, read by someone, who decides to call or to close.

5. **A score sorts, it does not decide.** Giving a record points based on age, quote amount or sector helps order the calls. But article 22 of the GDPR gives the right not to be subject to a decision based solely on automated processing producing legal effects or a similarly significant impact. In its SCHUFA judgment of 7 December 2023 (case C-634/21), the Court of Justice held that the automated establishment of a probability value may constitute such a decision where a third party draws on it in a determinative way to enter into or terminate a contractual relationship. A score that orders calls is not a score that automatically refuses an offer. If your automation drifts from the first to the second, that is a point to confirm with your counsel.

6. **Have the CRM clean the CRM.** Write a retention period per contact category, and run a task that, each month, takes dormant records out of prospecting and flags those approaching the deadline. Keep the objection list apart: it must survive any purge, otherwise a contact who had objected reappears at the next import. Article 30 of the GDPR requires a record of processing activities, and article 5(2) puts on the controller the burden of proving that it respects these principles.

## What blocks in practice

**The purchased or recovered file.** Tempting, and risky. In its decision 25/2020, the Litigation Chamber of the Data Protection Authority held that a company could not validly invoke legitimate interest to prospect a person who was not its user and whose contact details came from a third party, and concluded that article 6.1.f had been infringed. A mass import cannot be repaired afterwards.

**The objection recorded in the wrong place.** A contact unsubscribes from a newsletter; the sending tool notes it, the CRM ignores it, and six weeks later someone calls them back. Only one system took the objection into account; from the person's point of view — and that of article 21 — it was not taken into account at all. An objection lives on the record, not in the tool that received it.

**The CRM turned into a second source of truth.** If an amount exists both in invoicing and in the CRM and the two diverge, the team stops believing either. Decide which tool prevails for each piece of data, and let the information flow in one direction only.

## Where to start in two weeks

Week 1: write the three questions and the fields that answer them, then connect a single trace — the website form, or the generic address — to automatic creation of a record marked *to qualify*. While you are at it, draft the information notice of article 13 and the objection mechanism required by article 21(4).

Week 2: add the next action, its date and the morning list. Go through the last thirty contacts by hand to check that the matching key creates no duplicate. Import no old file as long as those thirty are not running cleanly. One chore at a time, with someone who validates.

---

*Benjamin de Bruijne is an independent digital and AI consultant in Belgium. He automates repetitive work for SMEs and puts AI where it removes a specific chore. [Astérisme: AI inside your processes](https://asterisme.ai/).*
