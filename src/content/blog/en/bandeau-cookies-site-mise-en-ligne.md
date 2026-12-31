---
title: "Cookie banner: what to settle before you go live"
description: "Prior consent, refusing as easy as accepting, audience measurement in Belgium: the six-step method to settle before a website opens."
date: 2026-12-31
rubrique: construire
lang: en
tags: [Construire, Cookies, RGPD, PME, Belgique]
points:
  - "Consent is asked before the tracker is placed"
  - "Refusing must be as easy as accepting, purpose by purpose"
  - "In Belgium, audience measurement is not exempt"
---

A company website is ready to ship. All that is left is "plugging in the cookie banner", and everyone has understood the same thing: a module to install, ten minutes, the day before going live.

It is not a module. It is a decision about what the site places in its visitors' browsers, and it is taken before the banner's code is written. I have seen sites that were impeccable in the window on screen and non-compliant three lines higher up, because a script fired before the choice was made. Here is what I settle, in order.

## What is true in 2026

**The rule does not come from the GDPR, but from the ePrivacy Directive.** Directive 2002/58/EC, Article 5(3), as amended in 2009 (official text on eur-lex.europa.eu), provides that storing information in a user's terminal equipment, or gaining access to information already stored, is only allowed if the user has given consent, having been provided with clear and comprehensive information, in particular about the purposes of the processing. The same provision excepts storage or access strictly necessary for the transmission of a communication, or for an information society service explicitly requested by the user.

**The text covers information, not only personal data.** In the Planet49 judgment (case C-673/17, 1 October 2019, on eur-lex.europa.eu), the Court of Justice held that a pre-ticked box does not collect valid consent: it must result from active behaviour by the user. The Court also made clear that the protection targets the interference with the private sphere, whether or not the stored information is personal data. In other words, "these are not personal data" does not take a tracker out of scope.

**In Belgium, the rule sits in the law on electronic communications.** The Data Protection Authority (autoriteprotectiondonnees.be) bases its decisions on the law of 13 June 2005: the prior consent rule used to appear in Article 129, and recent decisions of its Litigation Chamber cite it under Article 125. The numbering has moved: if you need to cite the article, check the consolidated text in force.

**The GDPR provides the symmetry of withdrawal.** Regulation (EU) 2016/679, Article 7(3) (eur-lex.europa.eu), provides that a person may withdraw consent at any time, that they are informed of this right before giving consent, and that "it shall be as easy to withdraw as to give consent". Article 13 requires that, at the time the data are obtained, the controller provides its identity, the purposes and the legal basis. These two articles decide the banner's ergonomics more than any design guide does.

**What the DPA puts in writing.** On its cookie pages, the Authority states that continuing to browse does not amount to consent, that a "cookie wall" blocking access to the site when the user refuses is not allowed, that the choice must be granular by purpose, that withdrawal must be as easy as consent, and that a cookie policy must detail purposes, retention periods and rights, including the right to lodge a complaint. Even for exempt cookies, it asks for clear information about their purpose.

**The point that surprises people most: audience measurement.** The Belgian DPA states that there is no exemption for audience measurement cookies, including first-party ones. In France, the CNIL (cnil.fr) has provided for an exemption, but under strict conditions: trackers used solely to measure audience on behalf of the publisher alone, no overall tracking of browsing, no cross-matching with other processing and no transfer to third parties, a limited lifetime (the example given is thirteen months) and data kept for twenty-five months at most. Two authorities, two readings: for a Belgian site, plan for consent on your statistics, or for a solution that places nothing at all.

**Refusing as easy as accepting.** In its recommendation adopted in 2020, the CNIL proposes two buttons presented at the same level and in the same format, for instance "accept all" and "refuse all", and in May 2021 it issued formal notices to around twenty organisations on that ground. This is a recommendation from a French authority, not Belgian law; the requirement that consent be freely given and unambiguous, however, comes from the GDPR.

**The framework is moving, but the law that applies is still the 2009 one.** The European Commission withdrew its proposal for an ePrivacy Regulation; its staff working document SWD(2025) 836 notes that this withdrawal leaves in force the 2009 rules on storing and accessing information on a device. The "digital omnibus" package (COM(2025) 837) proposes moving the cookie rules into the GDPR framework, with certain low-risk purposes considered lawful and machine-readable preference signals set in the browser. The artificial intelligence part of that package was adopted — Regulation (EU) 2026/1744 of 8 July 2026 — but I could not confirm the status of the data and cookies part: check file 2025/0360 (COD) on eur-lex.europa.eu before basing a decision on it.

## The method in six steps

1. **Inventory what the site places.** Open the site in a private window and list the cookies and local storage created on a first visit. For each entry: who places it, what for, for how long. The sources are few and always the same — an embedded video, a map, a font loaded from another domain, a chat widget, an advertising pixel, the analytics tool.

2. **Sort by purpose, not by technical name.** Three families are enough: strictly necessary for the service requested (session, basket, security), audience measurement, advertising and sharing. The visitor decides family by family. A cookie name tells nobody anything; a purpose does.

3. **Remove before you ask.** The best banner is the one with little to ask for. An embedded video replaced by a clickable image, fonts served from your own domain, a chat widget loaded only on click: every removal takes away a checkbox, a line of policy and a risk. It is the step with the best return and the one most often skipped.

4. **Write the banner as a question, not as a wall.** Clear information about purposes at the first level, two actions with the same visual weight to accept and to refuse, a setting per purpose, no access blocked when the user refuses, and above all: nothing non-essential placed before the choice.

5. **Keep the record and make withdrawal possible.** Store the record of the choice, and put a permanent link in the footer that reopens the settings. Publish the cookie policy the Belgian DPA asks for: list, purposes, durations, third parties, rights, complaints. Without the withdrawal link, the rest does not hold.

6. **Test, do not assume.** Three checks, browser open: nothing non-essential is placed before acceptance; refusing places nothing; withdrawal deletes what had been accepted. I run this test again after every script that gets added, because it is always an addition that breaks the whole thing.

## What gets in the way in practice

**The script that loads too early.** The window itself is impeccable, but the analytics tag is hard-coded into the template and fires when the page loads. It is the most frequent and the most invisible defect: it only shows up in the network tab, never on screen.

**Settings copied from elsewhere.** Reusing the settings of a French site brings over the audience measurement exemption to a place where the Belgian DPA says there is none. On that particular point, copy-paste does not cross the border.

**Nobody owns the list.** Six months after go-live, a marketing tool is added and the inventory does not move. Name someone responsible and put a quarterly review in the calendar, ten minutes. Several of these points are matters of interpretation: have them confirmed by your legal adviser if the site handles sensitive data.

## Where to start, in two weeks

Week 1: the inventory, then the removals. By the end of the week you will know how many trackers are genuinely necessary. Week 2: the two-action banner, the cookie policy, the three tests, the withdrawal link in the footer and the quarterly review in the calendar.

This is not a legal project. It is half a day of technical housekeeping followed by half a day of writing, done before going live rather than after a complaint.

---

*Benjamin de Bruijne is an independent digital and AI consultant in Belgium. He builds websites, business applications and products, and delivers them to production. [Astérisme: design and deploy](https://asterisme.ai/).*
