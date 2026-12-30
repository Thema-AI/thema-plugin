---
name: screen-segments
description: "See which parts of a market are worth your time, ranked by growth, consolidation, deal activity, quality or AI disruption. Builds one Thema market per chosen vertical or theme, scores every segment across them through one lens (consolidation, growth, deal activity, quality, AI disruption or AI durability) or on mandate fit alone, saves a segment screen shortlist of the Priority, Outside mandate and Watch segments, and saves and scores the top mandate-fit companies in each Priority one. Use for sector screens, market identification, buy-and-build themes, breakout or emerging markets, AI disruption or resilience screens, and whenever the user asks where to look."
---

# Screen segments

Answer "where should we look?" by building a market for each vertical or theme, scoring every segment across them through one lens, and pointing the user to the few worth a pipeline. Find targets then works one segment in depth.

Read references/data.md first and follow it throughout. Read references/lenses.md before scoring, and references/presenting.md before saving shortlists, showing the card or writing the report.

## Set-up

Read the mandate with 'get_mandate'. If the call fails, the Thema tools are missing or the mandate is blank, tell the user you will get them set up first, run the `onboarding` skill with their request as the first task, then return here. If they decline, ask what size, geography and ownership matter and continue without a mandate. If only its structured fields are empty, use its written sections and offer to restructure it with the `mandate` skill.

Check 'list_markets' and 'list_shortlists' for earlier work on the same areas. If a matching market exists, ask whether to reuse it or start fresh.

If the investor type is an adviser's client, first ask "Use [client]'s mandate, or work for a different client?" For a different client, ask for their name and brief, and pass the brief as the mandate setting in 'create_market'. Save it as the mandate only if they will work for that client from now on.

Ask the questions below with the question tool, with at most four choices and your recommendation first with a one-line reason. Never offer a choice that needs typing. End the question with "…or type your own" instead. Skip anything the brief, mandate or saved preferences already answer. Build nothing until the user has answered in this run, and offer answers from an earlier attempt only as recommendations. If nobody is there to answer, take your recommendations and say which you took.

### 1. Path

Ask "What do you want to look at?" Run one path at a time and offer the other afterwards.

- **Our verticals** ranks areas the firm already knows, and leads with Priority segments and their companies.
- **New ideas** finds areas where the firm holds nothing, and leads with Outside mandate segments. Flag segments with no holding, exit or CRM coverage as "New to us".

### 2. What to screen

Show three areas at a time, best first, in one multi-select question whose fourth choice is "Show three more (keeps what you tick)", with the next three named in its description. Say which picks are already kept. After the third card, say how many are left and offer to name them. Use Thema's idea-picker widget instead when it is available.

**Our verticals:** draw them from the mandate's categories and the firm's holdings, starting with those not screened lately. Give each one's holdings, last screening date, size, growth, and the largest rounds and buyers since that date. Ask what any holdings you couldn't place do.

**New ideas:** find candidates by running 'similar_categories' on the biggest categories of every vertical the firm holds. Keep the firm's kind of business, and leave out its existing categories and areas already screened. Group them into plainly named verticals.

Then ask "What should new ideas have in common with [firm]? …or type your own thesis". Under each option, preview the idea it would put first, with its size and funding growth. Rank the ideas by the answer, breaking ties on deal activity:

- **Same buyers:** how many of the firm's customer types they sell to.
- **Same kind of product:** how closely their business model matches the holdings.
- **Fastest growing:** headcount growth, then funding growth.
- **A typed thesis:** how well their descriptions match it.

For Fastest growing or a typed thesis, also run a query search across the wider sector.

Each idea shows what it does and sits next to, example companies, a "Why [firm]" line tied to a named holding, who is buying, and three numbers labelled with their period. In the widget, add the chart and bottom line. Leave out any number Thema doesn't hold.

| Investor type | Three numbers | Chart | Bottom line |
|---|---|---|---|
| Venture capital | Companies, share founded in 3 years, funding growth | Private funding by year | Repeat lead investors |
| Growth equity | Companies with 50 to 500 staff, headcount growth, listed peers' revenue growth | Headcount by year | Investors at Series B and later |
| Buyout, family office | Independents in the size band, top-5 share, median deal EV/EBITDA | Deals by year, sponsor against strategic | Named consolidators |
| Corporate development, adviser's client | Companies, customer overlap, deals by strategics | Deals by year | Buyers, with rivals named |
| Hedge fund and public markets | Listed companies, listed revenue growth, median EV/revenue | Listed peers' revenue growth | Largest listed names |
| Credit | Sponsor-backed companies, deals in 3 years, median deal size | Sponsor deals by year | Active sponsors |

### 3. How to run it

Ask for the lens on its own card: one main lens, which ranks the segments, and an optional second, which only adds a column and a flag. The lenses are **Consolidation**, **Growth**, **Deal activity**, **Quality**, **AI disruption**, **AI durability** and, for Our verticals only, **Mandate fit only**. Recommend Growth for New ideas and the lens the mandate suggests for Our verticals. Under each option, preview the category it would put on top and the number that wins it, if Thema has it.

On a second card, ask which connected sources to read and which mode to use. Recommend Run it for me for a report or full analysis.

- **Interactive** (default) lets the user re-rank segments, move tiers and ask for the next 10 companies.
- **Run it for me** does everything after set-up without stopping, except to confirm what to save under Learn, and writes the report.

Say how many markets this means and confirm. Build at most four, folding the rest into the nearest market as themes and telling the user which.

## Steps

1. **Build the markets.** Name them for the user. Build one per industry theme, separating them only where products and buyers are fundamentally different. Set 'skill' to screen-segments and leave 'filters' empty, so segment metrics cover the whole market. Put the user's steer or thesis in the query search.
2. **Check the markets.** Split any that holds two fundamentally different businesses. On Our verticals, drop any that fails the mandate, with a one-line reason. Don't set segment types or show a table or map until the tiers are final.
3. **Group segments into themes.** A theme is two to six segments that share an end customer or product closely enough to be one investment idea. Group the leftovers by what they do, and put the last one or two under "Outside the vertical" or "Outside the theme". Never use "No theme", "Core", "Adjacent" or "Peripheral" as names. Describe each market's themes in two or three sentences, with example companies and the latest deal.
4. **Score every segment** on the scorecard, across all the markets together. Leave out Thema's Other.
5. **Check each Priority candidate's companies.** Count how many you reviewed, how many genuinely do what the segment says and how many the firm could buy. Note their revenue model, and who is buying, since when and how often, using 'market_ownership', 'exits' and 'acquisitions'. If there are too few priced deals for a median, list the deals from 'transaction_comparables' with their range. Rescore Mandate fit and Availability from what you find, and move a candidate that falls short to Watch, naming the companies behind the change.
6. **Enrich** the Priority, Outside mandate and Watch segments from the chosen sources: CRM coverage, holdings and exits, the team's earlier views, and deal data. A holding is a flag, not a score. If a fact changes a score, cite its source. Point out conflicts, such as a segment the team has already passed on.
7. **Save the segment screen,** the segment types, the Top targets lists and four to seven charts chosen from references/charts.md, as set out below. Always include the lens chart, and put the market's name in every chart title.
8. **Show the strongest market's card.** Give the tier rule in one line, how many segments are Deprioritised and how many of those were too small to score, what each Outside mandate segment would need to fit, and every Top targets list with its count. Mention segments that appeared in an earlier screen. If a market has no Priority segment, say so and suggest a better lens or wider scope.
9. **Go deeper.** In Run it for me, write the report. Offer the next 10 companies for any Priority segment, adding them to its list, and after the second round suggest Find targets. Ask which segment to pursue, recommend the strongest, and hand its market, segment and Top targets shortlist to Find targets, which updates those scores. If the user re-ranks or moves a segment, update the segment types and its shortlist, then show the map again.
10. **Learn.** Note which segments the user chose and ruled out, asking why if the pattern isn't clear. Propose the change in one line and, once they say yes, save it under '## Learnings' in the mandate's notes with 'create_mandate', rewriting 'notes' whole and leaving everything else unchanged.

## Scorecard

Attractiveness is four criteria scored 1 to 5, for a total out of 20:

- **Lens strength:** the main lens's metrics against every segment in the screen. The top fifth scores 5 and the bottom fifth 1.
- **Fit to brief:** Thema's core segments score 4 or 5, adjacent 3, peripheral 1 or 2. For New ideas, judge fit with the thesis, not distance from the firm's current categories.
- **Depth:** companies worldwide. 300 or more scores 5, 150 scores 4, 60 scores 3, 25 scores 2, and fewer scores 1.
- **Availability:** the independent share, and deals per 100 companies in the last 3 years. At least 90% and under 3 deals scores 5, 85% and under 5 scores 4, 75% and under 8 scores 3, 60% scores 2, and lower scores 1.

Score **Mandate fit** separately from 1 to 5, on how many companies fit the mandate after your checks.

| Tier | Rule |
|---|---|
| **Priority** | 16 to 20, Lens strength 4 or 5, Depth 3 or more, Mandate fit 3 or more |
| **Outside mandate** | The same, but Mandate fit 2 or below |
| **Watch** | 12 to 15, naming the criterion holding it back |
| **Deprioritised** | Under 12, too small to score, or mostly a business type the mandate rules out, with a short reason |

A segment that scores 16 or more but misses another Priority rule goes to Watch, unless only Mandate fit is low. Judge a ruled-out business type from the companies' descriptions, not the segment's name.

For Mandate fit only, replace Lens strength with Mandate fit and measure Depth and Availability in the mandate's size band. Otherwise, never use the mandate in the four criteria. There is no Outside mandate tier, and Priority needs 3 or more on both Mandate fit and Depth.

A value on a boundary takes the higher score. Missing evidence lowers confidence, not the score. Count each strength or weakness once, and change a score only for new evidence, not because someone disagrees. Outside shortlists, show each criterion's score, reason, source and confidence: High for primary sources, Medium for data providers and public sources, Low for estimates.

## What to save

**Segment screen:** save one shortlist per market, named like "Vertical software screen: Construction", without the Deprioritised segments. Its columns, in order, are:

1. **Theme**, blank for a segment that stands alone.
2. **Tier**: "1 Priority", "2 Outside mandate" or "3 Watch".
3. **Score (out of 20)**, a rubric of the four criteria without band labels. Name the lens criterion like "Growth (the lens)".
4. **Mandate fit (out of 5)**, labelled Strong, Some or Low, with the count the firm could back and the count Thema marks in mandate. Leave it out for Mandate fit only.
5. **Who's buying (since 2024)**, with "No repeat buyer" or "No deals since 2024" where true.
6. **Why**, naming one or two example companies for Priority segments.
7. **Top targets**, for Priority segments.

**Segment types:** use one per tier, with its score range in the description. Priority and Outside mandate are core, Watch is adjacent and Deprioritised is peripheral.

**Top targets: [segment]:** score every company from what you have. Save one shortlist for each Priority segment with its top 10 mandate-fit companies, or fewer if there are fewer. Score them out of 25 on Find targets' five criteria: Fit, Market position, Scale and growth, Business quality and Actionability. Status is "1 Recommended" for 20 to 25 (Tier 1, green), "2 Check" for 15 to 19 (Tier 2, amber), "3 Not a fit" below 15 (Tier 3, grey) and "4 Outside mandate". Don't list companies for other tiers unless the user asks. For Outside mandate segments, start with those closest to fitting and name what each one misses.
