---
title: "Incoming documents: extract the data instead of retyping it"
description: "Supplier invoices, delivery notes, statements: what to extract, how to check it, and what Peppol already takes off your hands since 2026."
date: 2026-12-01
rubrique: automatisation
lang: en
tags: [Automatisation, Documents, Peppol, RGPD, PME]
points:
  - "Peppol removes invoice retyping, not the rest"
  - "Six fields per document type, not twenty"
  - "A confidence threshold, a review queue, a human"
---

An installer receives around thirty documents a week: wholesaler invoices, delivery notes signed on site, statements from the card terminal. It all ends up in a binder, then in a spreadsheet, retyped by hand on Sunday evening.

Retyping is the easiest chore to automate, and the one where a mistake is least visible. A misread amount crashes nothing: it goes into the books and resurfaces three months later in a bank reconciliation that does not add up. So an extraction flow is judged less on what it reads than on what it refuses to let through unattended.

## What is true in 2026

**Part of the retyping has disappeared by law.** The official e-invoicing portal (FPS Finance, efacture.belgium.be) states it: since 1 January 2026, Belgian VAT-liable companies must exchange structured electronic invoices, which move directly from one piece of software to another. A PDF sent by e-mail is no longer enough. The format is Peppol BIS, compliant with the European standard EN 16931. The same portal specifies that outgoing invoices to private customers are not covered by the obligation, but that you must be able to **receive** structured invoices from your suppliers. Special regimes exist, in particular operations exempted under article 44 of the VAT Code; a targeted tolerance remains in force for self-billing until 30 June 2026 included. Check your own case on efacture.belgium.be.

**What the network does for you.** OpenPeppol (peppol.org) describes a "four-corner" network: buyers and suppliers connect once, through any accredited service provider, and then exchange standardised business documents with everyone else on the network. In field terms: a structured invoice arrives in your software as **data**, not as a picture. There is nothing to read and nothing to correct.

**What it does not cover.** Everything else: delivery notes, expense claims, contracts, statements, invoices from foreign suppliers, documents still received as PDFs because they fall outside the scope. And archiving does not move. The e-invoicing portal writes that archiving rules do not change, and reminds readers that the authenticity of the origin, the integrity of the content and the legibility of an invoice must be ensured from the moment it is issued until the end of its retention period. On the exact **duration**, I found no explicit confirmation on the official pages I could consult: an FPS Finance presentation mentions seven years for supporting documents, without referring to article 60 of the VAT Code. To be confirmed with your accountant.

## Sort before you extract: three piles

Before connecting any tool, I spread a month of incoming documents on a table, in three piles.

**Pile 1 — already structured.** Invoices that arrived through Peppol. Nothing to extract: a connection to verify. If this pile is empty while your suppliers are Belgian and VAT-liable, the job is not extraction, it is reception.

**Pile 2 — repetitive and stable.** The same wholesaler, the same layout, every week. This is where extraction pays off: the volume is there, the shape does not move, and you know what the document normally looks like.

**Pile 3 — rare or one-off.** A contract, a letter from a lawyer, a dispute file. Two a month. Automating costs more than the chore, and this is where a misreading does the most damage. This pile stays human.

In the cases I see, pile 2 carries most of the volume across three or four document types. That is the whole scope of the first project.

## Six fields, not twenty

The classic mistake is extracting everything because the tool offers it. For a purchase invoice, six fields are enough to make the retyping disappear: supplier and its VAT number, invoice number, date, total excluding VAT, VAT amount, total payable. Plus an order reference when one exists.

Line items, product codes, discounts: later. They multiply the edge cases and move the chore rather than removing it. Once the six fields have run without surprises for two months, we can discuss it again.

## The method, step by step

1. **One single entry point.** A dedicated e-mail address, or a single folder. As long as documents land in three personal mailboxes, no automation will hold.
2. **Classify before extracting.** Which document type, from which supplier? A misclassified document produces a perfect extraction in the wrong place: the hardest error to spot afterwards.
3. **Extract the chosen fields, with a confidence score per field.** A tool that cannot say "this amount, I read it at 60%" cannot be controlled.
4. **Reconcile against what you already know.** Does the supplier exist in your list? Does the total match the purchase order? Is the VAT consistent with the net amount? A good reconciliation beats a perfect reading.
5. **A review queue, not an alert.** Whatever fails a threshold or a consistency test goes into a list that someone empties every morning. An alert e-mail gets lost; a queue gets emptied.
6. **Write to the accounting system after the check**, keeping the original document linked to the entry, legible and intact.
7. **Measure three numbers**: the share that went through untouched, the share corrected in the queue, and the errors that reached the books. Only the third one really counts.

## Personal data goes through here

A delivery note carries a signatory's name; an expense claim a name, a date, a place. The GDPR (Regulation (EU) 2016/679, EUR-Lex) applies, and two articles are enough to frame the subject.

Article 5(1)(c) sets out minimisation: data must be adequate, relevant and limited to what is necessary in relation to the purposes. That is one more argument for the six fields — what you do not extract, you do not keep.

Article 28 governs the use of a service provider. An external extraction tool is a processor: you need a contract setting out the subject matter, duration, nature and purpose of the processing, the types of data and the categories of data subjects, processing on documented instructions, deletion or return of the data at the end of the service, and the information needed for audits. The Belgian Data Protection Authority (APD) adds three useful points: the contractual obligation falls on both parties, the provider's guarantees must be verified before the processing arrangement is put in place and while it runs, and a processor may not engage a sub-processor without your prior written authorisation — worth re-reading in the tool's terms.

## What gets in the way

**Too much, too early.** Twenty fields in the first week, and a review queue longer than manual entry. The flow is abandoned after a month, and the conclusion that sticks is the wrong one: "it doesn't work".

**There is no review queue.** The tool writes straight into the accounting system, with a very high claimed reading rate. A few percent of silent errors inside accounting entries is worse than retyping: you no longer know which ones.

**The link to the original is lost.** The data is in the system, the PDF in a dated folder nobody can find again. On the day of an audit, it is the document that counts.

## Where to start, in two weeks

Week 1: spread out a month of documents, make the three piles, count them. First check that Peppol reception works: pile 1 needs no development at all. Choose **one** document type from pile 2 and write its six fields on a sheet of paper.

Week 2: run thirty already-processed documents, for which you know the correct values, and compare field by field. Set the threshold above which a document goes through on its own, install the review queue, and let it run before adding the second type. One chore at a time, with someone who validates.

---

*Benjamin de Bruijne is an independent digital and AI consultant in Belgium. He automates repetitive work for SMEs and puts AI where it removes a specific chore. [Astérisme: AI inside your processes](https://asterisme.ai/).*
