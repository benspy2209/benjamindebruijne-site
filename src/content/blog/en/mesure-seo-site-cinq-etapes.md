---
title: "Measurement and SEO for a website: five steps before a redesign"
description: "Consent, Search Console, sitemaps, hreflang, conversions: the five-step base for measuring a company website and making it findable."
date: 2026-12-03
rubrique: construire
lang: en
tags: [Construire, SEO, Mesure, RGPD, Belgique]
points:
  - "No consent means no audience measurement"
  - "Search Console shows what no analytics tool sees"
  - "One conversion counted beats a hundred visits watched"
---

"The site is live, but nobody knows whether it does anything." I hear that sentence every time I take over a project, and the cause is almost always the same: a measurement tool was plugged in before anyone decided what needed measuring.

The classic reaction is to redo the design: the most visible spend, and the least informed. Before touching it, there is a base of five steps that can be set up in two weeks and then holds on its own. Here is the one I install, with its sources at each step.

## What is true in 2026

**A website is equipment now, not a project.** Statbel (statbel.fgov.be, survey on ICT usage and e-commerce in enterprises) reports that in 2025, nine Belgian enterprises out of ten have a website to present their activities and services. The share of those with ten employees or more that receive orders through a website or an application sits around a quarter, with recent surveys putting it between 24 and 27 % depending on the year. Having a website no longer sets anyone apart. Knowing what it produces does.

**Audience measurement runs through consent.** Article 5(3) of Directive 2002/58/EC (EUR-Lex, consolidated version after Directive 2009/136/EC) allows the storing of information, or the gaining of access to information already stored, in a user's terminal equipment only with that person's consent, given after clear and comprehensive information. The only thing outside the rule is storage strictly necessary to provide a service explicitly requested by the user. In the Planet49 judgment (C-673/17), the Court of Justice of the European Union states that a pre-ticked checkbox is not valid consent, and that the protection covers any information stored on the equipment, whether or not it is personal data.

**In Belgium, analytics is not exempt.** The Data Protection Authority (autoriteprotectiondonnees.be, cookies FAQ) writes that there is no consent exemption for audience-measurement cookies, even first-party ones, and itself notes that authorities in other member states take the opposite view under strict conditions. The CNIL (cnil.fr) publishes those conditions: measurement for the publisher's sole account, no tracking of people across several sites, no cross-referencing and no transmission to third parties, information and the ability to object, the last byte of the IP address truncated, a tracker lifetime capped at thirteen months and data kept twenty-five months at most. The two positions coexist and do not say the same thing: this is a point of interpretation, to be confirmed with your own counsel. In the meantime, I set sites up to work under the stricter assumption.

## Step 1 — Decide what you measure

A visit decides nothing. Three numbers are enough, chosen before the tool: contact requests sent, appointments booked, quotes requested. For a shop, orders. For an installer, the click on the phone number.

Write the three names on one sheet, each with the exact place on the site where the event happens. Those ten lines are worth more than a dashboard: they will tell you, six months from now, whether the services page does anything.

## Step 2 — Set up consent before installing the tool

In order: the banner first, the measurement script second. Three rules, drawn from the texts quoted above: nothing fires before the person has chosen; refusing is as easy as accepting, with no pre-ticked box; the choice is kept so it can be proven.

One consequence to accept right away: your audience figures become partial, sometimes markedly so. That is not a traffic loss, it is the end of counting the people who said no. What stays complete are the step 1 numbers, measured server-side, and Search Console.

## Step 3 — Connect Search Console

It is the only source that gives you the queries visitors typed. No analytics tool sees them. Search Console Help (support.google.com) defines its four metrics: an impression is counted when a link to the site was seen in the results, a click when it was clicked, CTR is the ratio of the two, and position is the topmost position the link occupied, averaged across the queries where it appeared.

Two limits to know. Some queries are anonymised and do not appear as rows: the sum of the table rows can therefore be lower than the total shown by the chart, as the Google Search Central blog (developers.google.com) explains. And the most recent data is preliminary: it still moves for a few hours.

## Step 4 — Make the site readable by a crawler

Four settings, all documented by Google Search Central (developers.google.com).

1. **The sitemap.** Declare it with a line in `robots.txt`, or submit it through the Sitemaps report in Search Console, which tells you in return when it was read and which errors came up. Limits shared by all formats: 50 MB uncompressed and 50,000 URLs.
2. **`robots.txt` controls crawling, not indexing.** A blocked URL can still show up in the results, without a snippet.
3. **`noindex` does not go in `robots.txt`**: Google does not support the rule in that place. It goes in a meta tag or an HTTP header, and the page must not be blocked by `robots.txt`, otherwise the rule is never read. Same logic for removed pages: don't block them, let the crawler see the 404 or 410 status code.
4. **Titles and snippets.** Google builds the title link from several sources, including the `title` element and the headings visible on the page, and may pick different text if it detects an inconsistency. The snippet shown comes first from the page content; the `meta description` tag is only used in some situations.

On one of my products, Service-Volée, the sitemap covers more than 76,000 indexed players: at that scale, the question becomes "which pages deserve to be in it". On a thirty-page company site, everything goes in.

## Step 5 — FR and EN are two pages, not two copies

A bilingual site almost always breaks here. Google's documentation is explicit: versions in different languages are treated as duplicates only if the main content stays in the same language. Two genuinely translated pages are therefore two indexable pages.

Two practical consequences. Don't use `rel="canonical"` to point from the English version to the French one: language annotations are not used for canonicalisation. And `hreflang` annotations must be reciprocal — if the FR page points to the EN page, the EN page must point back to the FR page, or they risk being ignored.

## What blocks this in practice

**The banner arrives last.** It is added after go-live, on a site where scripts fire on load. The banner is compliant, the site is not. What needs reworking is the loading order, not the banner text.

**You measure what the tool offers.** Visits and time on page come for free; the three numbers from step 1 take ten minutes of configuration that nobody does. A year later: curves, and no decision possible.

**"Missing from Google" gets confused with "blocked".** The two most frequent causes I find: a page left on `noindex` since acceptance testing, and a `robots.txt` rule that keeps the crawler from reading that `noindex` or a 404. The Search Console indexing report tells the two cases apart in a minute.

## Where to start: two weeks

**Week 1.** Write down the three conversions and where they happen. Check the order: banner, choice, then scripts. Claim ownership in Search Console and declare the sitemap.

**Week 2.** Look for a forgotten `noindex`. Check that every page has a title matching its visible content. If the site is bilingual, verify that the `hreflang` annotations are reciprocal. Then set a fifteen-minute monthly slot: the three conversions, and the queries that gained clicks.

The design can be discussed afterwards, with facts.

---

*Benjamin de Bruijne is an independent digital and AI consultant in Belgium. He builds websites, business applications and products, and delivers them to production. [Astérisme: design and deploy](https://asterisme.ai/).*
