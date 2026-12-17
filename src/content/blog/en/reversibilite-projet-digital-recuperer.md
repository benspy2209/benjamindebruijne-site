---
title: "Reversibility: what you must be able to recover before you need it"
description: "Domain, hosting, code, data, contracts, documentation: the six accesses to hold so you can leave a provider or a tool without losing your product."
date: 2026-12-17
rubrique: construire
lang: en
tags: [Construire, Réversibilité, RGPD, PME, Belgique]
points:
  - "Domain and hosting in the company's own name"
  - "An export never reloaded proves nothing"
  - "The exit clause is written before signing"
---

A company director calls me because his provider has not answered in six weeks. The website runs, the quoting application runs, and nobody on his side knows where the domain name, the backups or the code are.

It is almost never a dispute. It is a mailbox that became unreachable, a freelancer who changed careers, a tool that shut down its offering. The question is not whether to distrust someone: it is knowing what you could recover tomorrow morning, with nobody's help.

## What is true in 2026

**Dependency has become the norm.** Statbel (statbel.fgov.be, ICT survey of enterprises) reports for its 2025 edition that three Belgian enterprises out of five buy cloud computing services, and nine out of ten among those with more than 250 employees. In other words: most websites and business applications run at someone else's place, under a contract.

**Switching cloud service provider is now regulated.** Regulation (EU) 2023/2854, the Data Act (official text on eur-lex.europa.eu), has applied since **12 September 2025**. Its Chapter VI covers switching between data processing services: it requires providers to remove the obstacles, contractual ones included, that prevent a customer from leaving. Article 25 sets time limits worth knowing: a notice period to start the migration **capped at two months**, a transition period of at most **30 calendar days** during which the contract still applies and the provider must assist the customer, and a data retrieval period of at least 30 calendar days after the transition. If those 30 days are technically impossible, the provider must notify the customer within 14 working days of the request, justify it, and propose an alternative period of up to seven months.

**Exit charges are on their way out.** The same regulation provides for their gradual withdrawal: from **12 January 2027**, no switching charge may be imposed for the migration process, outbound data transfer (egress) charges included. Standard service fees remain payable. A nuance to write as is: a proposal to amend the regulation has been presented by the Commission (reference COM(2025) 837 on eur-lex.europa.eu) and I could not confirm its status or final content; check the text in force on eur-lex.europa.eu before relying on any exemption.

**The end of a data processing operation, on the other hand, has been settled since 2018.** Regulation (EU) 2016/679 (GDPR) requires, in its Article 28, a written contract with every processor — and your host, your provider and the vendor of your online tool are processors. The Belgian Data Protection Authority (autoriteprotectiondonnees.be) points out that this contract is always mandatory, that the Article 28(3) items must appear in the contract itself and not in an annex of uncertain legal value, that a processor may not engage another one without your prior authorisation, and that you remain accountable whatever happens. On the way out, recital 81 is explicit: once the processing is finished, the processor returns or deletes the data **at the controller's choice**, unless a legal retention obligation applies.

## The six accesses, in order

1. **The domain name and its DNS zone.** It is the asset worth the most and costing the least. The FPS Economy (economie.fgov.be) points out that Belgian extensions are registered through an accredited registrar, for a term of one to ten years, with priority for the holder at renewal and a quarantine period before the name returns to the public pool. The advice it gives and nobody follows: check that the domain is indeed registered **in the company's name** and not in an intermediary's. Also check who can change the DNS zone: that is the key that moves your website and your email.

2. **The infrastructure accounts.** Hosting, database, storage, email sending, domain name: each account must be opened with a company address, paid by the company, and protected by two-factor authentication whose recovery codes do not live in a single phone. The provider gets access; it does not own the account. If the account is theirs, you are not renting a service: you are a tenant of your own product.

3. **The code and its history.** The code repository (Git) belongs to the organisation, not to the developer. Ask it for three things: the full history, the example configuration files, and the deployment procedure in writing. Code without the command that deploys it is a folder of drawings without the site address. On rights, the assignment of economic rights over bespoke development is written into the contract — a point of interpretation to confirm with your counsel.

4. **The data and an export actually tested.** Require a full export in an open format (CSV, JSON, SQL dump), attachments included. Then run the only test that counts: reload that export somewhere else and open it. The CNIL (cnil.fr, guide to personal data security) recommends regularly testing the integrity of backups and the ability to restore them — not just their existence. An export never reloaded is a hypothesis, not a backup.

5. **The exit clauses.** The CNIL, in its recommendations for companies considering cloud computing services, spells out what a reversibility clause must contain: the items covered, the formats and arrangements for returning them, the schedule and deadlines, the provider's assistance during the transition, how residual data is deleted, the costs, and the proof of deletion at the provider. Add the scope of that deletion: live database, backups, intermediate archives and logs. That is the item most often forgotten.

6. **The operations documentation.** Two pages are enough: what runs where, who invoices what and when, how to redeploy, who to call when it breaks. I keep it for my own products (BibliPulse, Service-Volée, Observatory) because on the day I need it, I will have neither the time nor the calm to write it from memory.

## What gets in the way

**The accesses go through an address that is not yours.** Account creation emails, reset links and two-factor codes land at the provider's. As long as the recovery mailbox is not a company address, read by two people, you do not have the accesses: you have a promise.

**The export exists, nobody has ever reloaded it.** Partial exports are the rule: records come out, attachments stay behind. You find out on migration day, which is to say too late.

**The contract speaks of delivery, never of departure.** A redesign quote describes what will be built. It rarely says what happens at the end: within what deadline the data comes out, in which format, with what assistance, at what cost. That clause is negotiated before signing, while everyone is in a good mood — never during a break-up.

## Where to start: two weeks

Week 1, the inventory. A table of six rows: domain, hosting, code repository, data, contracts, documentation. For each one, three columns: in whose name, who has access, where the proof is. The empty rows are your to-do list.

Week 2, two actions only. Transfer the domain name and the infrastructure accounts into the company's name. Then ask for a full export, reload it somewhere else, and write the date of that test in the table. The rest — clauses, documentation, rights — gets added at the next contract renewal.

Reversibility is not declared on the day you leave. It is put in place while everything is fine, in half a day a year.

---

*Benjamin de Bruijne is an independent digital and AI consultant in Belgium. He builds websites, business applications and products, and delivers them to production. [Astérisme: design and deploy](https://asterisme.ai/).*
