---
name: find-targets
description: "Find the companies to pursue in a theme, a segment or around a company, checked against your mandate. Starts from a theme, a company or a segment from a screen. Builds a Thema market, screens it against the user's mandate, and recommends targets with reasons, checked against the user's other sources. Use for theme deep dives, buy-and-build or platform targets, carve-out, take-private and exit-window targets, and company look-alikes."
---

# Find targets

Find targets answers "who should we call?". Read references/data.md first and follow it throughout. Build each market to hold every company in the space, not only the likely targets.

## Set-up

Read the mandate with 'get_mandate'. If the call fails, the Thema tools are missing or the mandate is blank, run the `onboarding` skill before asking anything else, passing the user's request as the first task, then return here. If they decline, ask what size, geography and ownership matter. If only the countries and size fields are empty, take them from the mandate's text. Look for related work with 'list_markets' and 'list_shortlists'.

If the mandate's investor type is an adviser's client, first ask whether to use that client's mandate or work for a different client. For a different client, ask for their name, brief, countries and size range.

Whenever a brief differs from the saved mandate, pass it as the mandate setting in 'create_market', so that it covers this market only. Offer to save it only if the user will keep working to it.

Then confirm these with your question tool, in one round, with your recommendation first. Skip anything already answered. If there is no brief, ask for it and the mode first. Offer only choices the user can tap, and tell them where to type their own.

1. **Brief and lens:** how you read the request and which lens you will use. With no brief, offer two or three from the mandate.
2. **Searches and countries:** the planned searches, in the mandate's countries (recommended for finding targets) or worldwide (recommended for the full market and its competitors). If no countries are set, search worldwide and say so.
3. **Existing work:** reuse a matching market or shortlist, or start fresh.
4. **Mode:** Interactive (default), which works in rounds of ten with the user, or Run it for me, which finishes a deliverable without stopping. Recommend Run it for me for big jobs. If they choose it, also ask about the output and outreach packs, and say roughly how many companies you will cover.

Build nothing until the user has answered in this run. If nobody is there to answer, use your recommendations and say which.

## Lenses

Use **Thematic** by default for a theme, **Look-alike** for a company, **Consolidation** for buy-and-build and platforms, and **Ownership** for carve-outs, take-privates and exit windows. Read references/lenses.md before ranking.

## Starting points

- **Theme:** build from category and query searches.
- **Company:** build from a "similar to" search first, then its categories. List the comparables you know before reading the results, and look up any that are missing. If the firm already owns the company, ask whether the user wants similar platforms or add-ons for it. For add-ons, switch to the Find add-ons journey, or stay here with the Consolidation lens and the add-on size in the mandate's deal terms. If there is none, suggest a headcount range smaller than the platform's in your next message, and ask the user to confirm it.
- **Segment from a screen:** reuse its market, company review and scores, and go deeper on the companies it found real. An Interactive screen only reviewed a sample, so read the rest of the segment too. Consolidation keeps its lens; Growth, Quality, AI disruption and AI durability become Thematic. For Deal activity, ask whether the user wants platforms (Consolidation) or exit-window targets (Ownership). If the segment was Outside mandate, confirm what would have to change, and say in every output that you used a wider mandate.

## Steps

1. Build the market with 'skill' set to find-targets, telling the user its name.
2. Set the segment types, then describe the market in three short sentences: which types matter, two or three key companies in each, and what that means for the brief.
3. Triage the companies through the lens. In Interactive mode, rank the best 15 to 25 from your sample, show ten and say how much the sample covered. In Run it for me, count the companies that are in mandate, reviewed, real and buyable.
4. Check the data for each candidate, skipping companies that were recently acquired, are sponsor-owned or are clearly above the mandate's range. Search the user's CRM, documents and notes for "Your coverage" (whether the firm has met it, passed on it or has a live deal) and "Your view" (what the team concluded and when). Point out where these conflict with your recommendation.
5. Score the companies and save every one you read to the Targets shortlist, including those you ruled out, with a **Portfolio** column naming any holding it competes with. Then save four to seven charts, chosen from references/charts.md.
6. Read references/presenting.md, then show the results. Lead with the one to three companies that fit best and the situation that makes each actionable. Mark each as a platform or an add-on by the mandate's size criteria, using headcount if revenue isn't known, and list those ruled out with reasons. Leave out companies the firm owns, and flag former holdings, companies in earlier shortlists and companies new to the firm. If nothing fits, say so and suggest how to widen the market.
7. Offer the next ten, treating what the user ruled out as part of the brief.
8. Offer outreach packs for the top targets, and to add the chosen companies to the CRM. Search for existing records first, show what you will create or update, and write only after the user says yes.
9. Propose a one-line addition to the mandate based on what the user chose and ruled out, asking if the pattern is unclear. After a yes, save it under '## Learnings' by rewriting the whole of 'notes' with 'create_mandate', leaving everything else unchanged.

## Scorecard

Score each company from 1 to 5 on five criteria, for a total out of 25:

- **Fit:** its match to the brief, thesis and lens, or to the platform for an add-on.
- **Market position:** its competitive position and differentiation.
- **Scale and growth:** its size against the mandate's range, headcount growth and headroom.
- **Business quality:** recurring revenue, unit economics and the mandate's own tests.
- **Actionability:** its ownership situation and timing.

Tier 1 (20 to 25) is "1 Recommended", Tier 2 (15 to 19) is "2 Check" and Tier 3 (5 to 14) is "3 Not a fit". Companies outside the mandate are "4 Outside mandate". A company scoring 2 or below on Fit or Actionability can't be Recommended.

A value on a boundary takes the higher score. Count each strength or weakness once, and change a score only for new evidence. Missing evidence lowers confidence, not the score. Confidence is High for company materials, filings and the firm's own work, Medium for data providers and public sources, and Low for estimates. Outside shortlists, show one row per criterion with its score, reason, source and confidence, then the total and tier.
