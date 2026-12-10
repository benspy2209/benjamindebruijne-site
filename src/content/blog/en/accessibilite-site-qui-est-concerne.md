---
title: "Website accessibility: who is in scope, and what to do first"
description: "E-commerce, exceptions, the EN 301 549 standard: what the EU accessibility directive changes for a website, and a six-step method."
date: 2026-12-10
rubrique: construire
lang: en
tags: [Construire, Accessibilité, Site web, PME, Belgique]
points:
  - "E-commerce has been in scope since June 2025"
  - "An exception exists, but it is assessed and documented"
  - "Six keyboard tests beat an eighty-page audit"
---

The question almost always arrives the wrong way round. A site is finished, live, paid for — and someone asks whether it is "accessible", two months after go-live.

At that stage the answer is expensive: you reopen templates, form components, a checkout flow. Asked during framing, the same question costs a few lines in the specification. Here is what actually applies, to whom, and in what order to get to work.

## What is true in 2026

**The reference text exists and it has entered into application.** Directive (EU) 2019/882, known as the *European Accessibility Act*, published in the Official Journal of the European Union (text on eur-lex.europa.eu), sets accessibility requirements for a closed list of products and services, and it has applied since **28 June 2025**. On the services side, the list includes telephony, access to audiovisual media services, consumer banking services, e-books, certain transport information services and **e-commerce**.

**So it is not "every website".** It is a list of services. A site that presents an activity and offers a contact form is not, by that fact alone, an e-commerce service. A site where a consumer orders and pays is.

**What the text asks for e-commerce.** Article 4(3) points to Annex I, Section IV: provide information about the accessibility of the goods and services being sold, make identification, security and payment functions accessible when they are part of the service, and ensure that identification methods, electronic signatures and payment services are **perceivable, operable, understandable and robust**. Recital 40 gives the reasoning: those functions are needed to complete the purchase.

**There is an exception, and it is not a checkbox.** Article 14(1) provides that the requirements apply only to the extent that compliance does not impose a fundamental alteration of the service, nor a **disproportionate burden** on the operator. Paragraph 2 points to the criteria in Annex VI and requires the assessment to be documented by the economic operator. Paragraph 5 adds that it is renewed for each category of service, when the service is modified, at the request of the competent authority, and at least every five years.

**Microenterprises: a point to verify, not to settle here.** Article 4(5) exempts microenterprises providing services from the requirements of Article 4(3) and from any obligations relating to compliance with them; recital 70 justifies that choice by saying the assessment would itself be a disproportionate burden for them. For its part, the Belgian FPS Economy (economie.fgov.be) describes, for Belgium, an **additional transitional period until 28 June 2030** for microenterprises, defined as employing fewer than ten people with an annual turnover or balance sheet total not exceeding 2 million euros. The two wordings do not say the same thing. The nuance, written as it stands: check your own situation on economie.fgov.be and with your counsel.

**In Belgium, there is a named enforcer.** The FPS Economy states that the Economic Inspectorate checks compliance with these requirements for e-commerce services and consumer banking services, with the BIPT competent for self-service terminals and e-readers. It specifies that the two exceptions must be notified to the Inspectorate beforehand, and that administrative penalties are provided for, up to 200,000 euros or 6% of annual turnover for the most serious infringements.

**The technical standard is moving.** The directive provides a presumption of conformity for what complies with harmonised standards, insofar as those standards cover the requirements. The European Commission (digital-strategy.ec.europa.eu) states that the harmonised version of EN 301 549 is **v3.2.1 (2021)**, harmonised on 18 August 2021, which builds on the *Web Content Accessibility Guidelines* (WCAG) 2.1 level AA. A **v4.1.1** published in September 2026 moves the web reference to WCAG 2.2, but it is not yet cited in the Official Journal. So: aim at WCAG 2.1 AA, and check the status in force before writing it into a contract.

**The public sector is another text.** If you are building for a public sector body, Directive (EU) 2016/2102 applies to its websites and mobile applications, with a detailed, up-to-date **accessibility statement** published on the site, whose model format is set by Implementing Decision (EU) 2018/1523. Those deadlines have passed: 2019 and 2020 for websites, June 2021 for mobile applications.

## The method in six steps

1. **Qualify the service before qualifying the site.** Write one sentence: "this site lets a consumer do what?". Order and pay, check an account, read an e-book: you are on the list. Read a page and send a message: not as e-commerce. That sentence goes into the file, dated.

2. **Put the requirement in the specification, not in acceptance testing.** One acceptance criterion per critical journey, not a paragraph of intent. "The checkout flow can be completed with the keyboard" is a criterion. "The site is accessible" is not.

3. **Take journeys, not pages.** Three are enough to start: find a product, order and pay, contact support. Annex I, Section IV insists on identification, security and payment: that is where it breaks, and where an abandoned journey costs a sale.

4. **Test with six simple moves.** Navigate a journey using the keyboard only; zoom to 200% and check that nothing disappears; switch images off and read what is left; listen to a page with the screen reader shipped with the system; submit an empty form and check that the error is announced in text, not in colour; check that every field keeps its label visible once filled in.

5. **If you invoke an exception, document it as a deliverable.** The service concerned, the Annex VI criteria, the reasoning, the date, the author, the review date, and in Belgium the prior notification to the Economic Inspectorate. An unwritten exception is not an exception, it is an oversight.

6. **Put the review in the calendar.** The directive asks for the assessment to be renewed at least every five years and whenever the service is modified. In practice, run the six moves from step 4 again at every rework of the checkout flow.

## What blocks in practice

**The audit report with no owner.** Eighty pages, nobody to decide the order. An audit is only useful with a named owner and three prioritised journeys. Otherwise it ages in a shared folder.

**The bought component that decides for you.** A date picker, a video player, an embedded payment module: you inherit their keyboard behaviour. Ask for the accessibility information **before** integrating it. Afterwards the choice is made, and changing it costs a sprint.

**Confusing the visible layer with the service.** A module that promises to "make the site accessible" acts on the display. The Annex I requirements are about the information provided and about the identification, security and payment functions. These are not the same thing, and it is the second one that gets checked.

## Where to start

**Week 1.** Write the sentence that qualifies the service, and file it. List your three critical journeys. Run "order and pay" entirely with the keyboard and note where you get stuck: it is often a single step, and often the payment.

**Week 2.** Apply the six moves to the other two journeys. Fix what can be fixed in a day: form labels, tab order, alternative text on images that carry information, error messages in text. For the rest, one backlog line per item, with a journey and a date. If your situation turns on an exception or on microenterprise status, this is the week you go and find the answer on economie.fgov.be, not the week you assume it.

After two weeks you will not have a certified site. You will have three tested journeys, a dated fix list and a written sentence saying why this text concerns you or not. That is the difference between a project that builds accessibility in and a project that discovers it in acceptance testing.

---

*Benjamin de Bruijne is an independent digital and AI consultant in Belgium. He builds websites, business applications and products, and delivers them to production. [Astérisme: design and deploy](https://asterisme.ai/).*
