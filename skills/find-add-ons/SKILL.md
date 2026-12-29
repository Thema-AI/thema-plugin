---
name: find-add-ons
description: "Find the acquisitions that would most strengthen a portfolio company, across its whole market. Builds a market around the platform, scores the segments it could buy into through a Consolidation or Expansion lens, then ranks add-on targets in the best segments against the platform and add-on parameters set for it, and saves an Add-on Targets shortlist. Use when asked for add-ons, bolt-ons, tuck-ins, a buy-and-build pipeline or what a portfolio company should buy."
---

# Find add-ons

Find add-ons answers "what should this company buy?". It builds a Thema market around one company, the platform, scores the segments it could buy into, and points the user at the add-ons that would most strengthen it, with reasons they can trust and a shortlist to act on.

Add-ons are not competitors: a competitor fights for the same budget, while an add-on is judged on what it would add to the platform and whether it can be bought. Every judgement here is made against the platform: its products, customers, capabilities and gaps.

## Starting point

- **A company the user names,** usually a portfolio company ("bolt-ons for [portfolio company]"), or one picked from the mandate's '## Portfolio' notes list.
- **A handover** from Find targets, when the firm owns the reference company and the user wants add-ons for it, or from Screen segments.

A company the firm doesn't own yet works too: it is then a prospective platform.

## Lenses

Pick one, from the request or the mandate, and ask only if neither says. Read references/lenses.md for the metrics.

- **Consolidation** (default): rolling up companies like the platform. "Bolt-ons for [portfolio company]."
- **Expansion:** adding new products or customers. "What could [portfolio company] add to sell more to its customers?"

## Two modes

| Mode | What happens |
|---|---|
| **Interactive** (default) | Review a sample and work in rounds of ten ("next 10"), with the user ruling add-ons in or out as you go. |
| **Run it for me** | Score every segment, review every mandate-fit add-on in the Priority segments without stopping after set-up, and produce the add-on memo (see references/presenting.md, Run it for me). |

The user chooses the mode. Unless they have already said which they want, ask in set-up. When the request sounds like a big job, such as a report or a full analysis, recommend Run it for me, but still let them choose.

## Set-up: confirm before building

**Read first.** Read the mandate with 'get_mandate'. **New user check:** if the call fails, the Thema tools are missing, or it returns no mandate or a blank one (every section empty and no countries or bands set), the user is new to Thema. Stop here, before any other question, say in one line that you'll get them set up first and then come straight back to their request, and run the `onboarding` skill, passing their request as the first task. Onboarding returns to this skill once set-up is done, and this skill then skips the questions onboarding answered. Take the countries, headcount and founded bands from its structured fields; when they are empty, draw them and the ownership from its sections, and offer to restructure it with the `mandate` skill. Check for existing work with 'list_markets' and 'list_shortlists': a market already built around this platform, and earlier Add-on Targets shortlists for it.

**Advisers: confirm the client first.** If the mandate's investor type is an adviser's client, ask this before anything else, with the question tool: "Use [client]'s mandate, or work for a different client?" For a different client, ask for the client's name and brief as a text question, and pass the brief as 'create_market''s mandate setting, so it is used for that market only and the saved mandate stays as it is. Take the countries and size limits from that brief too, never from the saved mandate, and ask for the countries if it names none. Offer to save it as the mandate only if they will be working for that client from now on.

**Then ask, in one round when you can.** Confirm the set-up with your question tool (tappable choices) if you have one; otherwise ask as a numbered list. A card can't change its questions based on an earlier answer, so when the request names no platform, ask for it on its own first (a text question, or the firm's holdings as choices ending "…or type another company"), since the add-on parameters and searches depend on it; then ask the rest in one card. When the request names the platform, ask everything in one round of up to four questions, with your recommended answer first in each and a one-line reason. **Typed answers:** never offer a choice that needs the user to type, such as a theme, a company or a thesis: picking it leaves nowhere to type. Offer only answers ready to tap, and end the question with where to type their own ("…or type your own theme"), since the question tool's free-text choice ("Something else") takes it. When an answer can only be typed, such as a company name, ask it as a text question on its own. The questions:

1. **Platform and lens:** the platform in one line (what it sells, to whom, its size and owner) and the lens. Options: confirm, change the lens, change the platform.
2. **Add-on parameters:** set for this platform, since add-ons are sized to what they bolt onto. Suggest a headcount band (and revenue or EBITDA where known) from the platform's own size and the sizes of what it has already bought, for example "smaller than the platform: 20 to 300 staff, like its last three acquisitions", plus control. Use the mandate's add-on terms where it sets them. Options: confirm, edit.
3. **Searches and where to look:** the planned searches (see step 3), and the countries they cover. Options: run them in the platform brief's countries, or the mandate's when it has none, named (recommended for finding add-ons, since it covers those countries in depth), or run them worldwide (recommended when the user wants the full market and competitive context). End the question with "…or type a search to add or change". When the request already names a geography, use it and don't ask where to look; when nothing sets countries, run worldwide and say so.
4. **Mode:** Interactive or Run it for me.

**Follow-up:** if a market or Add-on Targets shortlist already exists for this platform, ask whether to reuse it as it is or start fresh: a built market can't take new searches. For Run it for me, ask the output (see references/data.md, Outputs) and whether to include outreach packs. Offer to save the add-on parameters to the mandate under this platform's name, so the next run starts from them.

Where a target's size can't be established, mark it unconfirmed, never ineligible.

**Confirm before building, every run.** Build nothing until the user has answered set-up in this run. Answers from an earlier attempt in the conversation don't count unless the user says to reuse them; show them as the recommended options instead.

**Skip what's known.** Skip any question the brief, the mandate or a saved preference already answers. If there is still no mandate because the user declined onboarding, go on without one: ask what size, geography and ownership matter, and say in one line that they can run onboarding at any time. If nobody is there to answer, take your recommendations and say which you took.

## Every time

Work through these steps in order. Don't skip one; if a step can't be done, say so.

1. **Profile the platform.** Find it by its website domain with 'find_company' (see references/data.md, Searches: Looking up a company): its categories, customers, business model, country and headcount. A company can appear as several entities, such as a group and its subsidiaries: read what each has bought ('acquisitions'). Write a short baseline of its products, customers, capabilities and gaps. Every later judgement is made against it.
2. **List what you know.** Before reading Thema's results, list the add-ons and consolidators you already know in its space.
3. **Build the market, visibly.** Say you are creating it and what it is called. Searches: a 'similar_to' search on the platform, a query on its customers and business model, and a category search for each of its categories and their neighbours ('similar_categories', or 'find_categories' by name). Build it with 'skill' find-add-ons, and pass 'filters' as chosen in set-up: the countries only, or empty for worldwide (see references/data.md, Filters at the build). Leave the add-on headcount band out of 'filters', so the larger companies already buying stay in the market; it applies when ranking add-ons (step 7). Write the objective as the add-on search for this platform. Pass this platform's add-on parameters (size band, control and any platform brief) as 'create_market''s mandate setting, so Thema judges which companies are in mandate against the add-on brief rather than the firm's platform mandate, and say so under the results.
4. **Check the segments.** Read them with 'market_segments' (see references/data.md, Segments and Reading and correcting), and say in two or three sentences, in text only, where the add-ons are likely to be. Don't show a segment table or the map yet: both appear once, when every segment carries its label and tier (step 6; see references/data.md, Only what's final).
5. **Score every segment** on the segment scorecard, through the lens, using its metrics from references/lenses.md. Leave out Thema's "Other" segment and segments with too few companies to score, and say how many.
6. **Check Priority segments against their companies.** Read each one's companies ('market_segment_companies'):
    - **Real:** how many genuinely do what the segment says. Mark the ones that clearly don't belong as Not a fit (see references/data.md, Reading and correcting).
    - **Who's buying:** the consolidators ('market_ownership'), shown as the Contested flag.
    - **Adjust:** where this contradicts the metrics, change the tier and say why, and show that segment's company table as evidence.
    - **Label the map by overlap:** once the tiers are final, set the market's segment types with 'replace_segment_types', one type per kind of overlap with the platform: **Same product, same customer** core (blue), **New product, same customer** adjacent (yellow), **Same product, new customer** adjacent (yellow), **Outside the platform's reach** peripheral (grey, hidden by default), plus Thema's Other. Adapt the wording to the platform where plainer words say it better (for example "New product, IT teams" for an IT software platform), keep the four groups, and leave out one that no segment reached. The two yellow groups share a colour, so their labels must tell them apart. Every scored segment goes in exactly one, by what it does, whatever its tier; a Priority segment never goes in the grey group. Priority, Watch and Deprioritised stay in the segment shortlist's tier column and in the text, never in the labels. The map shows in the card once the shortlists are saved (step 9).
7. **Rank add-on candidates** in the Priority segments only, by fit with the add-on parameters set in set-up. Read them with Thema's mandate filter on ('in_mandate'): Thema judges companies against the add-on brief passed at build (step 3). Don't replace it with a size band of your own; use the band only as a check on top, keeping companies with no headcount. Triage with Thema's data (see references/data.md, Triage), and judge fit from what each company does, against the platform.
    - **Every Priority segment gets its own add-on table** of up to 10, in both modes, however many Priority segments there are. Never pick a top few segments and offer the rest.
    - **Interactive:** review a sample of each Priority segment's mandate-fit companies, rank the 15 to 25 that fit best and show its top 10; the rest wait for "next 10", with the same checks and no repeats. Say how much of the mandate-fit set the sample covered.
    - **Run it for me:** review every mandate-fit company in every Priority segment, paging until all have been read. Count what you read (mandate-fit, reviewed, real, buyable) for the funnel.
8. **Verify and enrich before showing.** Confirm every owner (see references/data.md, Ownership), then enrich from the user's sources (see Enrichment). Leave out companies the platform already owns (its subsidiaries and past acquisitions), and show them as context so the user sees what it has built. Keep the firm's other portfolio companies in, flagged, since they may be a fit.
9. **Recommend and discount, with reasons.** Save first: both shortlists (step 11) and the charts (see references/charts.md). Then show the market as one card (see references/data.md, Showing it in chat) and write the recommendation around it. Read references/presenting.md for the table, and check the output against its checklist before showing it.
    - Lead with the one to three add-ons that would most strengthen the platform, each with its overlap, the situation that makes it actionable, and what it would add.
    - Separate evidenced synergies (shared customers, a product the platform lacks) from hypotheses that need diligence.
    - List the ruled-out companies, each with its reason. Point out ones the user looked at before.
    - Don't pad: if nothing fits, say so and suggest how to widen the market.
10. **Offer the next 10,** with the same checks, without repeating companies already shown.
11. **Save and act.** Once every value is worked out, save in one go a segment shortlist holding the Priority and Watch segments (not the Deprioritised ones, which are counted in the text), with the same columns as Screen segments' segment screen (step 7 there), except that the tiers are "1 Priority" and "2 Watch", there is no Theme column (the segment's overlap label already says what kind of add-on it is), the Score rubric holds this skill's five segment criteria out of 25, with no band labels and its lens criterion named after the lens (Consolidation or Expansion) with the metrics behind it against the screen's median, there is no Mandate fit column (Add-on supply sits in the score), and the Top targets column names the Add-on Targets shortlist on the Priority rows ("4 add-ons in [platform] Add-on Targets"), filling the tier, score and reason for every row and reading it back with 'get_shortlist' to fill any blank (when you show it, say in one line how many segments are Deprioritised, showing them only when asked), and the Add-on Targets shortlist holding every add-on reviewed, Not a fit and Outside mandate included, each with its status and reason (see references/presenting.md, Shortlists) and a **What it adds** column grouping it by what it brings the platform (for example new country coverage, unique data, a new product, new customers), then offer to push the chosen companies to the CRM (see Act) and outreach packs for the top add-ons.
12. **Learn** (see Learn).

In Run it for me, run steps 1 to 12 without stopping, except for the confirmations in Act and Learn.

## Scorecards

**Segments.** Score every segment on five criteria, each 1 to 5, out of 25. This is Screen segments' scorecard with two criteria swapped for add-ons.

| Criterion | What it measures |
|---|---|
| **Lens strength** | How the segment does on the lens's metrics against the other segments in the market. The top fifth scores 5 and the bottom fifth 1. |
| **Overlap with the platform** | The tier of the segment's type: core 4 or 5, adjacent 3, peripheral 1 or 2. One point lower when most of its companies sell to different buyers from the platform's. |
| **Add-on supply** | How many companies within the add-on parameters sit in the segment, counting only those whose business fits the platform (software, not agencies or consultancies, for a software platform). |
| **Depth** | How many companies the segment holds. In a worldwide market: 5 for 300 or more, 4 for 150 to 299, 3 for 60 to 149, 2 for 25 to 59, 1 under 25. In a market built for chosen countries, which holds fewer: 5 for 60 or more, 4 for 30 to 59, 3 for 15 to 29, 2 for 6 to 14, 1 under 6. Say which scale you used. |
| **Availability** | How open the segment still is: the share of its companies that are independent and how many were bought in the last 3 years per 100 companies (5 for 90% or more independent and under 3 deals per 100; 4 for 85% and under 5; 3 for 75% and under 8; 2 for 60% or more; 1 below). Add-on supply counts the companies that fit the platform; Depth and Availability describe the segment, so nothing is counted twice. |

| Tier | Total | Meaning |
|---|---|---|
| **Priority** | 20 to 25, and in the top 40% on the lens | Look for add-ons here first. |
| **Watch** | 15 to 19 | Worth a look, with the criterion holding it back named. |
| **Deprioritised** | Under 15 | Not for this platform, with a short reason. |

**Business types out:** a segment whose companies are mostly a business type the mandate or the add-on parameters rule out (for example consulting or other services for a software platform) is Deprioritised, whatever its score, with the reason "Mostly [type], which the brief rules out". Judge it from the companies' business types and descriptions in Thema, not from the segment's name.

A segment with Add-on supply or Depth of 2 or below can't be Priority. Who is already buying is a flag ("Contested: Broadridge bought 3"), not a score.

**Add-ons.** Score every candidate against the platform on five criteria, each 1 to 5, out of 25.

| Criterion | What it measures |
|---|---|
| **Strategic fit** | How much it strengthens the platform: a product it lacks, customers it wants, or more of what it already does well. |
| **Integration fit** | Whether its size, product and operations fit the platform cleanly. |
| **Synergy** | The commercial or operational value of combining them, evidenced or hypothesised (say which). |
| **Market position** | Its competitive position and differentiation. |
| **Actionability** | The ownership situation and timing, such as founder succession or a sponsor's hold period. |

| Tier | Total | Meaning |
|---|---|---|
| **Tier 1** | 20 to 25 | Recommended. |
| **Tier 2** | 15 to 19 | Check: promising, one criterion holding it back. |
| **Tier 3** | 5 to 14 | Not an add-on for this platform. |

A Strategic fit or Actionability of 2 or below means the company can't be Recommended, whatever its total.

**Scoring rules**

- A value on a boundary takes the higher band.
- Use the full 1 to 5 range.
- Score the level, not the quality of the evidence: missing evidence lowers the confidence, not the score.
- Count each strength or weakness under one criterion only.
- Move a score only when new evidence supports it, not because someone disagrees.

**Showing a score.** In a shortlist, as a rubric column (see references/data.md, Shortlists), so each criterion's score and reason sit in the cell; above the segment shortlist in chat, one line gives the tier rule. Everywhere else, in documents and spreadsheets alike: one row per criterion with its score, a one-line reason, its source and its confidence, then the total and tier. Confidence is High for primary sources (company materials, filings, the firm's own work), Medium for data providers and public sources, and Low for estimates and inference.

## Enrichment

Run it on every add-on that reaches Recommended or Check, from the user's connected sources:

| Source | What it adds | Shown as |
|---|---|---|
| **CRM** | Whether the firm or the platform already knows the company, has met it or passed on it. | "Your coverage" |
| **Portfolio** (from the mandate's notes, '## Portfolio') | Owned now (leave it out) or a former holding. | A flag |
| **Documents and notes** | Earlier work on the company or its space, including the platform's own acquisition plans. | "Your view" |
| **Data providers** | Revenue, EBITDA, valuation, ownership and deal history. | A column with the source in the label |
| **Web** | Owner and deal facts Thema and the connectors lack. | Marked [web] |

- **Scores:** facts from the user's connectors can move any criterion, for example revenue from PitchBook that puts the company outside the add-on parameters. Cite the source of every fact that moved a score.
- **Sources:** name the source of every enriched fact and keep it apart from Thema's figures. When sources disagree, say so and mark the fact unverified.
- **Conflicts:** point them out, such as "Recommended on the data, but the platform's CEO passed on it last year".

## Act

Always save the shortlist first. Then, if the user has a CRM connected, offer to add the chosen companies to it. Search the CRM for each company first, so you update existing records rather than duplicate them. Show the records you will create or update, with the status, reason and Thema link for each, and write them only after the user says yes.

## Learn

At the end of every run, note which add-ons the user chose, which they ruled out and why. Ask when the pattern isn't clear ("You kept the founder-owned ones and dropped the venture-backed ones: is that a rule?"). Then propose the change in one line (for example "add: prefers founder-owned businesses") and save it under '## Learnings' in the mandate's notes, rewriting 'notes' whole with 'create_mandate', only after the user says yes, keeping the rest of the mandate unchanged.

Save the user's preferred output format under '## Preferences' in the notes the same way, once they've chosen it.

## References

Read each when its step says so:

- **references/charts.md:** each journey's chart menu and the rules for charts. Read before saving the charts.
- **references/lenses.md:** the Consolidation and Expansion metrics. Read before scoring segments (step 5).
- **references/presenting.md:** the segment and add-on tables, the shortlist and the Run it for me memo. Read before showing results (step 9) and saving (step 11).
- **references/data.md:** searches, geography and filters, segments, reading and correcting, triage, the missing figure, writing and honesty. Read when building the market (step 3) and triaging (step 7).
