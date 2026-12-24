---
title: "Website backups: what matters is the restore"
description: "Scope, offline copies, recovery targets, restore test: the six-step method that makes a backup useful on the day the incident happens."
date: 2026-12-24
rubrique: construire
lang: en
tags: [Construire, Sauvegardes, RGPD, PME, Belgique]
points:
  - "A backup never restored is not a backup"
  - "The GDPR asks you to restore access and to test"
  - "Scope, copies, offline, restore test, targets, proof"
---

On a Friday afternoon, an update goes wrong on a company website. The contact form no longer records anything, and the table holding this month's enquiries is empty. Nobody knows for how long.

The question put to the hosting provider always comes in the same order: "you do have backups, right?". Almost everywhere, the answer is yes. The useful question comes next: what exactly is backed up, how far back can we go, who starts the restore, and how long does it take. That is where projects split into two categories.

## What is true in 2026

**The GDPR does not talk about "backups", it talks about restoring access.** Regulation (EU) 2016/679, Article 32 (official text on eur-lex.europa.eu), requires the controller and its processor to put in place measures appropriate to the risk, including "the ability to restore the availability and access to personal data in a timely manner in the event of a physical or technical incident". The same article requires, under point d, "a process for regularly testing, assessing and evaluating the effectiveness of the measures". In other words: the copy is not enough, the test is part of the obligation.

**This obligation does not depend on the size of the site.** Article 32 applies as soon as personal data is involved — and a contact form, a customer list or a members' area contain some. The text scales the means according to the state of the art, the costs and the risks, not the principle.

**If data leaves, a clock starts.** Article 33 of the GDPR provides for notifying the breach to the supervisory authority without undue delay and, where feasible, not later than 72 hours after becoming aware of it, unless the breach is unlikely to result in a risk to the rights and freedoms of individuals. In Belgium, the Data Protection Authority (autoriteprotectiondonnees.be) provides electronic notification forms together with a user manual; forms filled in by hand are not accepted by its web portal. A useful nuance: one page of the Authority mentions a recommended deadline shorter than the legal 72 hours, while stating that it is a recommendation and not a legal obligation. The dates of those pages vary, so check the current form and deadline on autoriteprotectiondonnees.be before turning it into an internal procedure.

**There is a written state of the art, and it is public.** The CNIL (cnil.fr), in its practical guide to personal data security, devotes a sheet to backups. It advises frequent backups, a combination of daily incremental backups and full backups at regular intervals, at least one copy on a geographically separate site, at least one copy offline and disconnected from the network, protection of the copies at the same level as production servers, and regular tests of both the integrity of the backups and the ability to restore them. It presents the so-called "3-2-1" rule — three copies, on two different media, one of them offline — as the state of the art. It is a guide: it recommends, it does not impose. The obligation itself comes from Article 32.

**Your hosting provider is a processor.** Article 28 of the GDPR requires a written contract setting out the subject matter, duration, nature and purpose of the processing, the types of data and the categories of data subjects, and providing that the processor acts only on documented instructions from the controller and makes available the information needed to demonstrate compliance, audits included. At the end of the service, the data is returned or deleted at the controller's choice, unless there is a legal obligation to keep it — this is what the European Commission's standard contractual clauses restate (Implementing Decision (EU) 2021/915, on eur-lex.europa.eu). Which means, very concretely, that "the host takes care of it" is a statement that should be readable in a document, not in a sales e-mail.

## The method in six steps

1. **List what has to come back to life.** A website is not a single block. There is the database, the files uploaded by users (attachments, images, PDFs), the code, the configuration and the secrets (API keys, environment variables), the DNS zone, and the accounts that give access to all of it. Many backups cover the database and forget the uploaded files. Write the list before discussing tools: it is the list that defines the scope.

2. **Set two numbers, in plain words.** How much data the company accepts to lose (one hour? one day?) and how long it accepts to be down (two hours? one working day?). These two numbers decide the frequency of the copies and the type of restore, and they are decided with the manager, not with the technician. Without them, a backup option gets bought at random.

3. **Apply 3-2-1.** Three copies, two different media, one offline, and at least one on a geographically separate site, as the CNIL advises. For a company website, that often looks like: the host's automatic copy, a copy in a separate storage space with its own credentials, and a periodic copy pulled elsewhere and disconnected.

4. **Protect the copies like production.** Encryption of the backups, storage in a secure place, encryption of the transfer when the copy leaves the organisation: these are the measures listed in the CNIL guide. And a copy that lives in the same account, on the same server and behind the same password as the site is not a copy: it is the same risk, twice.

5. **Restore for real, stopwatch in hand.** This is the only step that proves anything. Take the latest backup, bring it up on a separate environment, open the site, log in, check three recent records and one uploaded file. Write down how long it took. In my own products (BibliPulse, Service-Volée, Observatory), that test is what taught me what was missing: the uploaded files, once, and the environment variables, another time. No documentation would have told me.

6. **Write the proof and the plan.** One page is enough: date of the test, actual duration of the restore, what was missing, what was fixed. The CNIL also recommends writing a business continuity and disaster recovery plan, even a brief one, with the list of the people involved. That document is the one people look for at 5 p.m. on a Friday, and the one you show if the authority asks.

## What gets in the way

**"The host does backups."** Often true, and often not enough. The points to check in writing: what is included (database only, or files too), how far back retention goes, who can trigger a restore, the stated turnaround, and whether the restore overwrites what exists or creates a copy. A backup designed to protect the provider's infrastructure does not necessarily protect the company from a human error made in-house.

**The false comfort against ransomware.** The CNIL explicitly advises against keeping backups on the same systems as the data, because a threat such as ransomware would attack both the data and its copies. That is why the offline copy is part of the 3-2-1 rule. A disk permanently plugged into the same network is not offline.

**The test done once, at delivery.** A project changes: new fields, new file storage, a hosting migration. A successful restore in January says nothing about November. Two tests a year, booked in the calendar, are enough for most company websites.

## Where to start: two weeks

Week 1: write the list of what has to come back to life, ask the host or the provider what is backed up, how often and how far back a restore can go, and set the two numbers (acceptable loss, acceptable downtime) with the management.

Week 2: run a full restore on a separate environment, stopwatch in hand, and write the result on one page. Add the missing copy — almost always the one that is offline or outside the main account. Put two reminders in the calendar for the year.

This is not an infrastructure programme. It is half a day that turns a ticked box into a real capability, and the rest of the time it is useless. That is exactly the point.

---

*Benjamin de Bruijne is an independent digital and AI consultant in Belgium. He builds websites, business applications and products, and delivers them to production. [Astérisme: design and deploy](https://asterisme.ai/).*
