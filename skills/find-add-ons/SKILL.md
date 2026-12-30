---
name: find-add-ons
description: "Find the acquisitions that would most strengthen a portfolio company, across its whole market. Builds a market around the platform, scores the segments it could buy into through a Consolidation or Expansion lens, then ranks add-on targets in the best segments against the platform and add-on parameters set for it, and saves an Add-on Targets shortlist. Use when asked for add-ons, bolt-ons, tuck-ins, a buy-and-build pipeline or what a portfolio company should buy."
---

# Find add-ons

Find the companies that a platform, owned or prospective, should buy. Judge everything against the platform's products, customers, capabilities and gaps. Add-ons are not competitors: judge them on what they would add and whether they can be bought. Read references/data.md first and follow it throughout.

## Set-up

Read the mandate with 'get_mandate'. If it is missing or blank, or the Thema tools are unavailable, run the `onboarding` skill first, passing on the user's request, then return here. If the user declines onboarding, ask what size, geography and ownership matter. Check 'list_markets' and 'list_shortlists' for earlier work on this platform.

If the mandate belongs to an adviser's client, first ask "Use [client]'s mandate, or work for a different client?" For a different client, ask for their name, brief and countries, and leave the saved mandate as it is.

If the platform isn't named, ask for it on its own. Then ask the rest in one round of up to four questions, with your recommended answer first, skipping anything already answered. Offer only choices that need no typing, and say where users can type their own.

1. **Platform and lens:** always confirm the platform in one line: what it sells, to whom, its size and its owner. Consolidation (the default) buys companies like the platform. Expansion adds new products or customers.
2. **Add-on parameters:** suggest headcount, revenue or EBITDA, and control, from the mandate's add-on terms, or else the platform's size and past acquisitions.
3. **Searches and countries:** recommend the brief's or mandate's countries for finding add-ons, or worldwide for the full competitive picture.
4. **Mode:** Interactive (the default) works in rounds of ten. Run it for me reviews everything without stopping and produces the add-on memo. Recommend it for big jobs.

If a market or shortlist already exists for this platform, ask whether to reuse it or start fresh. In Run it for me, also ask whether to include outreach packs. Offer to save the add-on parameters to the mandate under the platform's name.

Build nothing until the user has answered in this run. If nobody is there to answer, use your recommendations and say which you took.

## Steps

1. **Profile the platform.** Write a short baseline of its products, customers, capabilities and gaps. It may appear as several entities, so read what each has bought with 'acquisitions'. List the add-ons and consolidators you already know before reading Thema's results.
2. **Build the market.** Search for companies similar to the platform, its customers and business model, and its categories and their neighbours. Set 'skill' to find-add-ons, and pass the add-on parameters and any client brief as the mandate setting in 'create_market', so that Thema judges companies against them.
3. **Score every segment** through the lens, using references/lenses.md. Leave out Other and segments with too few companies to score, and say how many.
4. **Check the Priority segments** by reading their companies. Confirm that they do what the segment says, and find who is already buying with 'market_ownership'. Show buyers as a flag, such as "Contested: Broadridge bought 3", not in the score. Change the tier if the companies contradict the metrics, and say why.
5. **Set the segment types** by overlap with the platform: "Same product, same customer" (core), "New product, same customer" and "Same product, new customer" (both adjacent), and "Outside the platform's reach" (peripheral). Adapt the wording to the platform, and never put a Priority segment in the last type.
6. **Rank add-ons in every Priority segment,** showing up to 10 for each. In Interactive mode, rank the 15 to 25 that fit best in each and say how much of the set you reviewed. In Run it for me, count the companies that fit the mandate, were reviewed, are real and can be bought.
7. **Check and enrich** every Recommended or Check add-on from the user's connected sources: whether the firm or platform knows it, met it or passed on it, and any earlier work. Point out conflicts with your recommendation. Show companies the platform already owns only as context, and flag the firm's other holdings from the mandate's '## Portfolio' notes.
8. **Save, then recommend.** Read references/presenting.md and save both shortlists and four to seven charts chosen from references/charts.md before showing results. Lead with the one to three add-ons that would most strengthen the platform, with each one's overlap, what makes it actionable and what it would add. Separate evidenced synergies from hypotheses. List the companies you ruled out, with reasons. If nothing fits, say so and suggest how to widen the market.

## Scoring

Score each criterion from 1 to 5, for a total out of 25. Use the full range, and take the higher band on a boundary. Missing evidence lowers confidence, not the score. Count each strength or weakness once. Change a score only for new evidence, not because someone disagrees. Outside shortlists, show each criterion's score, reason, source and confidence: High for primary sources, Medium for data providers and public sources, Low for estimates.

**Segments**

- **Lens strength:** the top fifth of segments on the lens's metrics scores 5, and the bottom fifth 1.
- **Overlap with the platform:** core 4 or 5, adjacent 3, peripheral 1 or 2. Take off one point if most companies sell to different buyers.
- **Add-on supply:** how many companies fit the add-on parameters and the platform's kind of business.
- **Depth:** the number of companies. Worldwide, 300 scores 5, 150 scores 4, 60 scores 3 and 25 scores 2. For chosen countries, use 60, 30, 15 and 6. Say which scale you used.
- **Availability:** the share of companies that are independent, and deals in the last 3 years per 100 companies. 90% and under 3 deals scores 5, 85% and under 5 scores 4, 75% and under 8 scores 3, and 60% scores 2.

Priority is 20 or more and in the top 40% on the lens, with Add-on supply and Depth both at least 3. Watch is 15 to 19, naming the criterion holding it back. Anything lower is Deprioritised, as is any segment made up mostly of a business type the brief rules out. Judge that from the companies' descriptions, not the segment's name.

**Add-ons**

- **Strategic fit:** the products, customers or strengths it adds.
- **Integration fit:** how cleanly its size, product and operations fit.
- **Synergy:** the commercial or operational value of combining them.
- **Market position:** its competitive position and differentiation.
- **Actionability:** ownership and timing, such as founder succession or a sponsor's hold period.

Tier 1 (20 to 25) is Recommended, with the status "1 Add-on". Tier 2 (15 to 19) is "2 Check" and Tier 3 (below 15) is "3 Not a fit". Companies outside the add-on brief are "4 Outside mandate". A company scoring 2 or below on Strategic fit or Actionability can't be Recommended.

## Shortlists

- **Segments:** the Priority and Watch segments, with Screen segments' columns, but without Theme and Mandate fit. The tiers are "1 Priority" and "2 Watch", and Top targets names the Add-on Targets shortlist. Say how many segments are Deprioritised.
- **Add-on Targets:** every add-on reviewed, including those ruled out, with a "What it adds" column grouping them by what they bring.

## Afterwards

Offer the next 10, outreach packs for the top add-ons, and adding the chosen companies to the user's CRM. Search the CRM first to avoid duplicates, show the records you will create or update, and write them only after the user says yes.

Note which add-ons the user chose or ruled out and why, asking if the pattern isn't clear. Propose any lesson in one line, and after the user says yes, save it under '## Learnings' in the mandate's notes with 'create_mandate', which rewrites 'notes' whole, so keep everything else unchanged.
