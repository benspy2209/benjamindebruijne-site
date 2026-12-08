---
title: "Tool integrations: seven rules before you connect the first flow"
description: "Connecting two tools without creating an invisible outage: seven field rules, the classic traps, and a first flow in two weeks."
date: 2026-12-08
rubrique: automatisation
lang: en
tags: [Automatisation, Intégrations, RGPD, PME, Peppol]
points:
  - "A flow with no log is an invisible outage"
  - "Replaying a flow must never create a duplicate"
  - "One contract per tool that sees your data"
---

An accounting firm connected its appointment-booking tool to its invoicing. For six weeks everything worked. In the seventh, a client received the same invoice four times, and nobody could say how long the flow had been going wrong.

That is what makes integrations special: they do not fail loudly. An email that does not go out is visible. A flow that copies the same line twice, or that stops at 3 a.m. on a network error, only becomes visible when a client or an accountant points it out. A badly built integration does not take a chore off your hands: it replaces it with a checking chore, slower and more stressful.

Here are the seven rules I apply before connecting anything at all.

## What is true in 2026

**Your first integration may already be mandatory.** The official e-invoicing portal (FPS Finance, efacture.belgium.be) states that since 1 January 2026, Belgian VAT-liable businesses must exchange structured electronic invoices, and that those invoices must be able to be sent and received over the Peppol network unless both parties agree otherwise; the reference format is Peppol BIS, which complies with the European standard EN 16931. OpenPeppol (peppol.org) describes a "four-corner" network where each party connects once, through an accredited provider, and then reaches every other participant. That is what a good integration does: standardised data moving from one piece of software to another, with nothing to re-read.

**As soon as a flow carries personal data, three GDPR articles come into play.** Regulation (EU) 2016/679, published on EUR-Lex, provides in Article 28 that processing by a processor is governed by a contract setting out the subject matter, duration, nature and purpose of the processing, the types of data and the categories of data subjects, and that a processor may not engage another processor without the controller's prior written authorisation. Through implementing decision (EU) 2021/915, the European Commission adopted standard contractual clauses for those contracts: a documented starting point rather than a contract to write from scratch.

**Article 32 calls for measures proportionate to the risk**, taking into account the state of the art and the cost of implementation; it gives as examples encryption and pseudonymisation, the ability to restore access to data after an incident, and regular testing of how effective the measures are. Article 30 requires a record of processing activities. The Belgian Data Protection Authority (autoriteprotectiondonnees.be) writes that exemptions from that obligation are very limited, recommends that all controllers and processors keep a record even when it is not strictly mandatory, and adds that for an SME with a limited number of processing activities, this is not an insurmountable task.

**For logs, there is a documented order of magnitude.** On 14 October 2021 the CNIL, the French authority, adopted a recommendation on logging measures: it recommends keeping logs of user access and actions for between six months and one year, and accepts up to three years in the most common cases where the need is documented. A French recommendation is not a Belgian obligation, but it gives a defensible order of magnitude. To be confirmed with your own adviser.

## Before connecting: three decisions

**Rule 1 — name the master system, data item by data item.** For every piece of information that will travel, one single tool holds the truth. The client's address: the CRM (the sales-tracking tool) or the invoicing system, not both. The "paid" status: accounting. The phone number: the tool where someone actually corrects it. That list fits on half a page and settles in advance most of the future disputes between two systems.

**Rule 2 — pick a stable key.** Two systems only talk to each other if they label the same thing the same way. The client's name will not do: its case changes, it gains a comma, it goes from "SPRL" to "SRL". The company registration number, or the master system's internal identifier, will. And that key has to be stored on both sides, in a field meant for it.

**Rule 3 — decide the direction and the frequency, and write them down.** One-way (A writes into B) is far easier to troubleshoot than two-way. For frequency, ask what the delay is for: if nobody looks before the next morning, a nightly run is enough, and it is easier to monitor than a trigger on every click.

## An example: quote accepted, invoice created

An installer wants an accepted quote to create the invoice, with no retyping. The master system for the quote is the sales tool; for the invoice, accounting. The key is the quote number, copied into a reference field on the invoice. The direction is one-way: sales writes into accounting, never the reverse. The trigger is a single status change, "accepted". The flow runs every hour and first checks whether an invoice already carries that quote number. If it finds one, it does nothing and writes that in its log. That last sentence is half the work.

## Once it is running: four rules

**Rule 4 — a flow must be replayable without creating duplicates.** This is idempotency: passing the same message twice gives the same result as passing it once. In practice, you search before you write, on the stable key. Every flow gets replayed one day, after an outage or a manual restart; the ones that did not plan for it are the ones that send the same invoice four times.

**Rule 5 — log every run, successes included.** Date, number of items read, created, skipped, failed, and the identifiers of the items concerned. A flow that only logs its errors will not tell you it has processed nothing for eleven days. The retention period is set against a written reference, such as the CNIL recommendation cited above.

**Rule 6 — plan for failure as much as for success.** A network drop, a tool in maintenance, a mandatory field left empty: these are normal events. Three spaced retries, then setting the item aside in an error queue, then a message to a named person. And one simple rule: in case of doubt, the flow stops, it does not improvise.

**Rule 7 — put the flow in the record, with its contract.** As soon as a third-party tool sees personal data go past, it acts as a processor: the Article 28 contract, a check on its own sub-processors, where the data is hosted, and an entry in the Article 30 record. One line per flow: what, from where, to where, which data, which tool in the middle, who owns it on your side.

## What gets in the way in practice

**Both tools think they are the master.** Each corrects the other and the data oscillates between two values, with nobody understanding why. That is Rule 1, never written down.

**The vendor changes something without telling you.** A renamed field, a withdrawn interface version: the flow breaks on a Tuesday morning. You do not avoid that, you detect it — through Rule 5, by monitoring the absence of a successful run as much as the errors.

**Nobody reads the log.** A log nobody looks at amounts to no log. A five-minute review on Monday, in someone's calendar: how many runs, how many errors, what is in the queue.

## Where to start: two weeks

Week 1: pick a single flow, the one behind the most repetitive chore, and write one page. The master system for each data item, the stable key, the direction, the trigger, the frequency, what the flow does when it fails, who gets the message. Also check your Peppol connection on efacture.belgium.be: if invoices are still going through by hand, that is the flow that deserves first place.

Week 2: run the flow in read-only mode, logging what it would have written without writing anything. Compare its log against reality on twenty or so cases, two of which you know are problematic. Then switch writing on, keep the Monday review, and do not connect the second flow until the first has run for a month without surprises. One chore at a time, with someone who validates.

---

*Benjamin de Bruijne is an independent digital and AI consultant in Belgium. He automates repetitive work for SMEs and puts AI where it removes a specific chore. [Astérisme: AI inside your processes](https://asterisme.ai/).*
