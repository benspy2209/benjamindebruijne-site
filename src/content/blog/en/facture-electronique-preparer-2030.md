---
title: "E-invoicing: getting ready for 2030 without a second project"
description: "Belgium's mandate has applied since January 2026. What the European ViDA directive adds in 2030, and the decisions to make right now."
date: 2026-12-29
rubrique: automatisation
lang: en
tags: [Automatisation, Facturation, Peppol, TVA, Belgique]
points:
  - "Since 2026, structured invoices travel over Peppol"
  - "In 2030, the EU adds per-transaction reporting"
  - "What matters now is the quality of your data"
---

Since January, a Belgian VAT-registered business has been sending and receiving its business-to-business invoices in a structured format. Many owners consider the matter closed: the software was updated, invoices go out, end of story.

It is closed for the Belgian mandate. It is not closed for what comes next. In March 2025 the European Union adopted a package that adds, around 2030, per-transaction reporting for cross-border operations. The decisions made now — which route invoices take, what data leaves the software, where the file is archived — determine whether that deadline is a non-event or a second project.

## What is true in 2026

**The Belgian mandate took effect on 1 January 2026.** The official e-invoicing portal (efacture.belgium.be) states that since that date, Belgian VAT-registered businesses must use structured electronic invoices between themselves. Invoicing to the public sector (B2G) has applied since 1 March 2024.

**An electronic invoice is not a PDF.** The same portal describes the expected format: a structured invoice, exchangeable over the Peppol network, in Peppol BIS format, which follows the European standard EN 16931. An invoice emailed as a PDF does not meet that definition. Departing from the Peppol network remains possible, but only if both parties agree.

**Not everything is covered.** Invoices to consumers (B2C) are not, nor is international invoicing: PDF remains valid there. Some categories are also exempt from the duty to send — the portal names taxpayers in bankruptcy, non-established taxpayers without a fixed establishment in Belgium, and taxpayers under the flat-rate scheme of Article 56 of the VAT Code — with an announced end date no later than 1 January 2028.

**The network has precise mechanics.** OpenPeppol (peppol.org) describes a four-corner model: each business goes through a certified access point, and one is enough to send and receive. The sending access point queries the network directories to find the recipient's provider and check what it is able to receive, then transmits the document over the AS4 protocol. Peppol BIS Billing 3.0 is the version every receiver must support as a minimum, and the sending access point validates outgoing messages before dispatch.

**The European package is adopted, not a draft.** Council Directive (EU) 2025/516 of 11 March 2025 amends VAT Directive 2006/112/EC "as regards VAT rules for the digital age". It was published in the Official Journal on 25 March 2025, together with Regulation 2025/517 and Implementing Regulation 2025/518. The Commission (taxation-customs.ec.europa.eu) estimates the package could help Member States collect up to EUR 18 billion more in VAT per year over ten years, EUR 11 billion of which is attributed to anti-fraud measures.

**One consequence already applies.** The rewritten Article 232 provides that issuing an electronic invoice that complies with the European standard, addressed to a taxable person or a non-taxable legal person, is no longer subject to acceptance by the recipient. Recital 12 gives the reason: the electronic invoice cannot become the default method if the recipient can refuse it. Non-compliant formats and paper do remain subject to acceptance, unless the Member State decides otherwise.

## What digital reporting will add

From 1 July 2030, according to the Commission's ViDA page, cross-border business-to-business transactions move to near real-time digital reporting, built on the electronic invoice.

Three concrete changes, as the texts describe them:

- **Recapitulative statements disappear.** The intra-Community listing, filed per period, gives way to transaction-by-transaction data transmission, which the directive presents as more detailed and more timely.
- **The issuing deadline tightens.** Recital 10 sets the invoice issuing deadline for cross-border transactions at ten days after the chargeable event. The new Article 263 adds a data transmission deadline, in the order of a few days according to the text consulted on EUR-Lex.
- **More data is requested.** The directive requires additional data, including bank details, so that financial flows can be followed as well as the movement of goods.

Two caveats worth keeping in mind. First, the calendar is staged, and some article amendments are listed under 1 July 2029 in the EUR-Lex concordance tables and others under 1 July 2030: check the date applicable to your case in the published text. Second, 1 January 2035 is not a general switchover date, but the deadline by which Member States that already run a national real-time reporting system must align it with the European model. From 1 July 2030, the directive also allows Member States to make the deduction of input VAT conditional on holding an electronic invoice.

## The method, in six steps

1. **Know which route your invoices take.** Name your access point, who holds the contract, and what you get back if you change software. Many SMEs cannot answer: the provider was activated by the accountant, and nobody wrote down which one.
2. **Clean up identifiers before automating.** A valid VAT number, the customer's Peppol identifier, the order reference when the buyer requires it. A structured invoice is rejected over one missing field, where a PDF would have gone through.
3. **Handle receiving, not just sending.** Appoint the person who opens the incoming flow each morning and decide what they do with a rejection. An installer who invoices correctly but never looks at incoming purchase invoices has moved the problem, not solved it.
4. **Automate matching, keep human approval.** Structured incoming invoice, matching against the order, a bookkeeping entry proposed, approval by a person. That is where the structured format pays off: there is nothing left to retype.
5. **Take the cross-border case now.** If you invoice customers established in other Member States, list them, check that you can issue within a short deadline, and that your bank details are correct in the software. That is exactly what 2030 will ask for.
6. **Archive the structured file.** The document of record is the file, not its readable preview. Check that your tool keeps the original and that it can be exported without the subscription.

## What gets in the way in practice

**Confusing "we send PDFs" with "we are compliant".** This is the most common misunderstanding. Departing from the Peppol network is possible, but it requires both parties to agree; it is not the default regime.

**The access point is nobody's subject.** As long as everything works, no one knows who it is. The day a batch of invoices is rejected, or the software changes, the question becomes urgent. Write it down once, on one page.

**Believing an exemption is permanent.** The categories exempt from sending are exempt for a time, with an end date announced for early 2028 at the latest. Building your organisation on an exemption simply schedules the project two years later.

## Where to start, in two weeks

Week 1: write one page answering four questions — which software issues invoices, which access point carries them, who watches the incoming invoices, where the structured files are stored. Test one invoice to a customer and one received from a supplier, end to end.

Week 2: take the list of your VAT-registered customers in other EU countries and check, for each one, that the identification data is complete. Then automate a single thing: matching incoming purchase invoices against your orders, human approval included. The rest will follow; this particular point is the one that saves hours every month, and it is also the one that will put you in a position to absorb 2030 without redoing anything.

For any question of interpretation — the exact scope of the mandate, which exemption applies, the regime of a cross-border transaction — have the text in force confirmed by your accountant or your legal adviser.

---

*Benjamin de Bruijne is an independent digital and AI consultant in Belgium. He automates repetitive work for SMEs and puts AI where it removes a specific chore. [Astérisme: AI inside your processes](https://asterisme.ai/).*
