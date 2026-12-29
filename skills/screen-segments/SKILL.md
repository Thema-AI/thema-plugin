---
name: screen-segments
description: "See which parts of a market are worth your time, ranked by growth, consolidation, deal activity, quality or AI disruption. Builds one Thema market per chosen vertical or theme, scores every segment across them through one lens (consolidation, growth, deal activity, quality, AI disruption or AI durability) or on mandate fit alone, saves a segment screen shortlist of the Priority, Outside mandate and Watch segments, and saves and scores the top mandate-fit companies in each Priority one. Use for sector screens, market identification, buy-and-build themes, breakout or emerging markets, AI disruption or resilience screens, and whenever the user asks where to look."
---

# Screen segments

Screen segments answers "where should we look?". It builds a Thema market for each vertical or theme in scope, scores every segment across them through one lens, and points the user at the few segments worth a pipeline, with the companies that make each one real. Find targets then works one segment in depth.

Thema is the map, the lens is the question, and the mandate decides which companies surface inside each segment. The mandate checks what the screen finds; it doesn't decide where the screen looks. A screen that only ranks the firm's own verticals finds nothing new, so the user first chooses between Our verticals and New ideas (see Two paths), and segments are scored on how attractive they are before mandate fit is applied.

## Scope and themes

**Scope.** The user picks one or more verticals or themes. Decide how they group into markets by judgement, not by Thema's subsectors, which are too coarse: build one market per industry theme, and keep themes as separate markets only when they are fundamentally distinct (different products, different buyers, little overlap). Otherwise keep them in one market and group its segments into themes. Score the segments of all the markets together, so a Priority in one is comparable to a Priority in another.

**Themes.** Within each market, group its segments into themes: segments that share an end customer or product closely enough to be one investment idea, usually two to six segments, each theme named in plain words (for example "Investment and wealth operations"). Only make a theme when it groups two or more segments: a segment that stands alone keeps its own name, with the theme column left blank, rather than a theme that just repeats it. Every table reads **Subsector > Theme > Segment**, so the user always sees where they are looking: Thema's subsector, your theme, then Thema's segment (its category).

## Two paths: Our verticals or New ideas

The screen does one of two jobs, and the user chooses which first, in set-up:

| Path | The job | Where it looks | How the mandate applies |
|---|---|---|---|
| **Our verticals** | Rank and refresh areas the firm already knows. | The firm's own verticals, picked from a table. | Strictly: Priority needs mandate fit, and the report leads with Priority segments and their companies. |
| **New ideas** | Find areas the firm isn't in yet. | Verticals where the firm holds nothing, ranked by what the user says they should have in common with it, picked from cards. | As a check only: attractive segments outside the mandate go to Outside mandate, and the report leads with Outside mandate. |

There is no "both": run Our verticals first and offer New ideas as a follow-up once its results are in, or the other way round.

**New to us** is a flag, not a score: a segment where the firm has no holding, no exit and no CRM coverage. Every segment on the New ideas path carries it; show it as a column and in the 2x2.

## Lenses

The user picks one main lens, which ranks the segments, and may add one secondary lens, which only adds a column and a flag: **Consolidation** (buy-and-build and platform themes), **Growth** (breakout and emerging markets), **Deal activity** (where buyers are active and what they pay), **Quality** (durable, well-priced businesses), **AI disruption** (where young companies are winning) and **AI durability** (where the leaders hold on). Before scoring, read references/lenses.md for each lens's metrics and rules.

**Mandate fit only.** The user can choose no lens and rank on mandate fit alone. The scorecard then drops Lens strength and is out of 20 (see Scorecard).

## Two modes

| Mode | What happens |
|---|---|
| **Interactive** (default) | Show every segment, scored, with the market maps; review a sample of each Priority segment's mandate-fit companies, show 10 and offer "next 10"; the user re-ranks or moves tiers before the types and shortlist are saved. |
| **Run it for me** | Score every segment across all the markets without stopping after set-up, review every mandate-fit company in every Priority segment, and produce the segment screen report (see references/presenting.md, Run it for me). |

The user chooses the mode. Unless they have already said which they want, ask in set-up. When the request sounds like a big job, such as a report or a full analysis, recommend Run it for me, but still let them choose.

## Set-up: confirm before building

**Read first.** Read the mandate with 'get_mandate'. **New user check:** if the call fails, the Thema tools are missing, or it returns no mandate or a blank one (every section empty and no countries or bands set), the user is new to Thema. Stop here, before any other question, say in one line that you'll get them set up first and then come straight back to their request, and run the `onboarding` skill, passing their request as the first task. Onboarding returns to this skill once set-up is done, and this skill then skips the questions onboarding answered. Take the countries, headcount and founded bands from its structured fields; when they are empty, draw them and the ownership from its sections, and offer to restructure it with the `mandate` skill. Check for existing work with 'list_markets' and 'list_shortlists': markets on the same verticals or themes, and earlier segment screen shortlists that cover them.

**Advisers: confirm the client first.** If the mandate's investor type is an adviser's client, ask this before anything else, with the question tool: "Use [client]'s mandate, or work for a different client?" For a different client, ask for the client's name and brief as a text question, and pass the brief as 'create_market''s mandate setting, so it is used for that market only and the saved mandate stays as it is. Offer to save it as the mandate only if they will be working for that client from now on.

**Then set up in three steps,** all in your question tool (tappable choices) if you have one, otherwise as short numbered lists. Never show more than four choices at once: pick the strongest few yourself and let the user ask for more, rather than showing a long list. Give your recommended answer first and a one-line reason. **Typed answers:** never offer a choice that needs the user to type, such as a theme, a company or a thesis: picking it leaves nowhere to type. Offer only answers ready to tap, and end the question with where to type their own ("…or type your own theme"), since the question tool's free-text choice ("Something else") takes it. When an answer can only be typed, such as a company name, ask it as a text question on its own.

**Step 1: the path.** Ask "What do you want to look at?": **Our verticals** (rank and refresh areas we already know) or **New ideas** (find areas we're not in yet). See Two paths.

**Step 2: what to screen,** as one card with one question (on the New ideas path, after one steering card: see below). Work out the full list first, silently, then show it three at a time, best first, as one multi-select question with four choices: the three verticals, then **Show three more (keeps what you tick)**, whose description names the next three. Keep it to that one question: a card shows its questions one page at a time, so a "see more" choice on a second question is never seen on the first. Ticking verticals alone means screen them; ticking Show three more, with or without verticals, means show the next three and keep the ones ticked. Carry the picks over: say in the next card's question which are already kept. After the third card, say how many are left and offer to name them.
- **Our verticals:** the verticals or themes the firm already operates in, drawn from the categories in the mandate's sectors and themes and its holdings, including holdings Thema couldn't find, placed by the kind of business their line in the mandate's Portfolio notes gives, or the web. Check that every category in the mandate lands in one. Show them as cards, the same widget as New ideas when Thema offers it: each card names the vertical in plain words, with its holdings, when it was last screened (from the earlier market, 'list_markets'), its size and growth from Thema, and one line on what changed since then (the largest rounds and the buyers since that date, from 'funding' and 'exits'). Below the cards, name the holdings Thema couldn't place and ask what they do. Show the ones not screened lately first. Without the widget, use the question card, each choice carrying the same facts ("[Category]. [Holding]. Screened 17 Dec; 2 rounds over $50m since").
- **New ideas:** first ask what the ideas should have in common, then find them, then show them.
    - **Steer first.** Before the ideas cards, ask one multi-select card: "What should new ideas have in common with [firm]?" **Same buyers** (sold to customers the firm's companies already serve, naming two, such as labs or police forces), **Same kind of product** (the kind of business it backs, named from its holdings, such as sticky, regulated workflow software like SAI360), and **Fastest growing** (wherever growth is strongest, near the firm or not), with the question ending "…or type your own thesis", so the user can type one, such as "AI-native compliance", in the free-text choice. Recommend from the mandate's thesis. **Preview each option:** find the candidate ideas first (next bullet), rank them each way, and give each option the idea it would put first, with its size and funding growth ("Puts first: AI voice and phone agents · 243 companies · funding +79% a year"), so the user sees what the steer does before choosing. The answer is the ranking rule for the ideas, so the same answer gives the same first card.
    - **Find them across the whole portfolio.** Run 'similar_categories' on the biggest categories of each of the firm's verticals, and keep the categories outside them: no holding, not in the categories in the mandate's sectors and themes, and not already covered by a market from an earlier screen ('list_markets', read their objectives). Keep only the firm's kind of business: a software investor sees software and data neighbours, not lab services or distributors next to its lab software; use the mandate's sectors and themes to judge. For Fastest growing or a typed thesis, also run a query search on it across the wider sector.
    - **Rank them by the steer.** Group the categories into new verticals named in plain words. Same buyers: rank by how many of the firm's customer types they sell to. Same kind of product: by how closely their companies' business model matches the holdings'. Fastest growing: by headcount growth, then funding growth. A typed thesis: by how well the descriptions match it. Break ties with deal activity.
    - **Give each idea enough to decide.** Each choice carries, in its description: what it sits next to and two example companies; **why [firm]**, one line tying it to a named holding ("Same buyer as [holding]: compliance teams in regulated firms, so sticky"); and **who's buying**, a deal signal from Thema ('market_distribution' or 'acquisitions' on its categories, such as "4 sponsor buyouts since 2024", or "no sponsor deals yet"), with its size ("430 companies"). Growth goes in only when it separates the ideas, as a range.
    - **Show the ideas as cards when you can.** If Thema offers the idea-picker widget, show the ideas with it instead of the question card: three at a time, ranked by the steer, each card with the idea, what it does, three example companies, three numbers, a small chart, a "Why [firm]" line tied to a named holding, and a bottom line, all from Thema data. The user ticks cards and presses Screen these; the picks come back as the answer, and Show three more keeps the ticks. Without the widget, use the question card as above, with the same numbers in each description. What fills the card follows the mandate's investor type, so each firm sees the evidence it decides on:

        | Investor type | Three numbers | Chart | Bottom line |
        |---|---|---|---|
        | Venture capital | Companies · share founded in 3 years · funding growth a year | Private funding by year | Who's investing: repeat lead investors |
        | Growth equity | Companies with 50 to 500 staff · headcount growth · listed peers' revenue growth | Headcount by year | Who's investing at Series B and later |
        | Buyout, family office | Independents in the size band · top-5 share · median deal EV/EBITDA | Deals by year, sponsor against strategic | Who's buying: named consolidators |
        | Corporate development, adviser's client | Companies · overlap with the company's customers · deals by strategics | Deals by year | Who's buying, rivals named |
        | Hedge fund and public markets | Listed companies · listed revenue growth · median EV/revenue | Listed peers' revenue growth | Largest listed names |
        | Credit | Sponsor-backed companies · deals in 3 years · median deal size | Sponsor deals by year | Which sponsors are active |

        A steer can lead: "Fastest growing" puts the growth figure first for any type. Label every number with its period ("funding growth a year, over 3 years"), and leave out a number Thema doesn't hold rather than show a blank.

**Step 3: how to run it,** in two cards:
1. **Lens,** a card of its own: one main lens plus an optional secondary lens, recommended from the path: Growth for New ideas (breakout and emerging areas), and for Our verticals the lens the mandate suggests (for example Consolidation for a buy-and-build fund) or "Mandate fit only" for the segments with the most companies the firm could buy now. Mandate fit only isn't offered on the New ideas path. **Preview each lens:** under each option, name the category in the picked areas it would put on top and the number that wins it ("Puts on top: AI voice agent platforms · 23% founded in 3 years · funding +130% a year"), from Thema's category data for the picked areas ('search_categories', 'similar_categories'), since no market is built yet. Leave out a lens's preview when its numbers aren't there rather than guess.
2. **Mode and sources,** together in one plain card, with the defaults ticked and no data:
    - **Mode:** Interactive or Run it for me.
    - **Sources:** which of the user's connectors to read for enrichment (CRM, documents and notes, data providers). Ask once. This only adds sources: owners are always validated against filings and the web (step 6), whatever the answer.

Then say how many markets the choices mean, and confirm before building. If the picks would mean more than four new markets, build the four strongest and fold the rest into the nearest market as themes, and say so.

**Run it for me follow-up:** the output (see references/data.md, Outputs; recommend Doc and Dashboard). If a matching market exists, ask whether to reuse it as it is or start fresh: a built market can't take new searches.

**Confirm before building, every run.** Build nothing until the user has answered set-up in this run. Answers from an earlier attempt in the conversation don't count unless the user says to reuse them; show them as the recommended options instead.

**Skip what's known.** Skip any question the brief, the mandate or a saved preference already answers. If there is still no mandate because the user declined onboarding, go on without one: ask what size, geography and ownership matter, and say in one line that they can run onboarding at any time. If nobody is there to answer, take your recommendations and say which you took.

## Every time

Work through these steps in order. Don't skip one; if a step can't be done, say so.

1. **Build the markets, visibly.** Say how many markets you are creating and what each is called. One per vertical or theme, with category searches from the scope's categories, plus at least one query search describing the market's thesis, with 'skill' screen-segments and empty 'filters', so segment metrics describe the whole market: apply the mandate's countries when reading companies (see references/data.md, Filters at the build). On the New ideas path, build from the new verticals picked (with the user's steer, and any thesis they typed, in each market's query search), and flag every segment New to us. Without a query search, Thema returns only the searched categories as segments and none of their neighbours. Group the scope into markets as Scope describes.
2. **Check the segments** of each market: read them with 'market_segments' (see references/data.md, Reading and correcting). Thema's own core, adjacent and peripheral marks say how central each segment is, which gives Fit to brief. Don't set segment types or show the market map yet: in this journey the types are the tiers, set once scoring is done (step 7). If those searches return nothing, build from categories (see references/data.md, Searches).
3. **Drop or split markets.** A quick check, not a clean-up: on the Our verticals path, drop a market that fails the mandate, keeping it in the results with a one-line reason; on the New ideas path, keep it, since its best segments may belong in Outside mandate; and split one that turns out to hold two fundamentally different businesses. Company-level clean-up happens in steps 6 and 8, on Priority candidates only.
4. **Group the segments into themes.** Group each market's segments into themes (see Scope and themes; themes group segments into investment ideas, and a theme's segments can land in different tiers), and say in two or three sentences how each market breaks down by theme, naming for each theme two or three example companies and its latest deal ("Luminance, Spellbook; latest deal: X bought by Y, Mar 2026") from 'market_companies' and 'exits', so the reader can picture what is in it. Every segment goes in a theme: one that fits none goes in the nearest theme if it is close. Group what is left by what it is, and give each group of three or more segments its own plain name (for example "Field service and facilities" or "General business software"), since a leftover group can still be a lead. Put the last few, fewer than three, under **Outside the vertical** (or **Outside the theme** when the screen started from a theme). Never use "No theme", and never name a theme "Core", "Adjacent" or "Peripheral", which are Thema's tier words. Say it in text only: no segment table, map or shortlist yet, since the tiers aren't set (see references/data.md, Only what's final). Don't set segment types: the first segment table and the map appear in step 8, when every segment carries its tier.
5. **Score every segment** across all the markets on the scorecard, through the main lens, using its metrics from references/lenses.md. Leave out Thema's "Other" segment and segments with too few companies to score, and say how many.
6. **Check Priority candidates against their companies.** The metrics say where to look; the companies say whether it's real. Before calling a segment Priority, read its companies ('market_segment_companies'):
    - **Start from Thema's mandate filter, then review.** Read with 'in_mandate' on: Thema's filter puts forward the candidates, as a first pass rather than an exact cut. Then triage them with Thema's data (see references/data.md, Triage) and remove those that break the mandate's hard limits (size, stage and age floors and caps, business types out), geography or ownership. Apply them on top of Thema's filter, never instead of it.
    - **Priority segments only:** look inside the Priority candidates, the segments the screen says to pursue. Don't review the companies of Outside mandate, Watch or Deprioritised segments; their tiers rest on the metrics and the mandate-fit counts.
    - **How many to read:** in Run it for me, every mandate-fit company in every Priority candidate, paging until all have been read. In Interactive, a sample (the first 10 by Thema's order, plus a few from the middle and end), enough to judge whether the segment is real, then "next 10" when the user asks (step 8). The same model runs in every Thema journey.
    - **Count what you read:** per Priority segment and in total, the mandate-fit companies, how many you reviewed, how many are real and how many are buyable. In Run it for me these go in the funnel; in Interactive, say how much of the mandate-fit set the sample covered.
    - **Real:** how many genuinely do what the segment says. Mark the ones that clearly don't belong as Not a fit (see references/data.md, Reading and correcting), and count mandate fit only after removing them and the companies triage puts outside the mandate.
    - **Revenue model:** recurring, repeat or project-based, from their descriptions.
    - **Who's buying:** the consolidators, since when and how often ('market_ownership', 'exits', 'acquisitions'), and whether one is the firm's own portfolio company.
    - **Priced deals:** when Thema has too few priced deals for a median multiple, pull the actual deals with 'transaction_comparables' on one of the segment's companies and show them as a list with a range ("3 deals, 2.1 to 4.5x revenue"), not a blank.
    - **Owners:** validate the owners of the companies you will show against filings and the web, as well as the user's connectors (see references/data.md, Ownership and Validating key data). This always runs, whatever sources the user chose in set-up. Ownership changes often: a company taken private, or an independent bought last year, changes the segment's availability.
    - **Adjust:** where this contradicts the metrics, change the score and say why, for example "looks fragmented on paper, but two buyers have taken 15 companies in three years". Rescore Mandate fit and Availability from the reviewed counts. A candidate that falls below the Priority bar moves to Watch, with its company table as the evidence.
7. **Save the segment screen.** First enrich the Priority, Outside mandate and Watch segments from the sources the user chose (see Enrichment). Once the tiers are settled:
    - **Save** one shortlist per market, only once every segment's tier, score, theme and reason is worked out, then in one go: 'create_shortlist' with segment items, named after the screen (for example "Vertical software screen: Construction"). It holds the Priority, Outside mandate and Watch segments only, in that order: Deprioritised segments are not saved, since Thema shows every row of a shortlist when it opens; they stay grey on the map, and the chat says how many there are and why. Record everything in AI columns (see references/data.md, Shortlists), in this order: **Theme**, exactly as named in step 4, including "Outside the vertical"; **Tier**, numbered so it sorts: "1 Priority", "2 Outside mandate", "3 Watch"; **Score (out of 20)**, a rubric column with the four attractiveness criteria, each 1 to 5 with what each score means and no band labels (the Tier column carries the verdict, so a word on the score must never contradict it), left blank for segments too small to score (for Mandate fit only, the rubric holds that lens's four criteria instead):
        - **[Lens name] (the lens)**, for example "Growth (the lens)": its 1 to 5 scale described in that lens's metrics, and each segment's reason giving its metric values against the screen's median, for example "New companies 23% (median 5%) · headcount +15% (+6%) · funding +130%/yr (+27%)";
        - **Fit to brief**, with what the segment does in a few words;
        - **Depth (how many companies)**, with the count;
        - **Availability (how open)**, with the independent share and deals per 100 companies in 3 years;
    then **Mandate fit (out of 5)**, an integer column labelled Strong 4 to 5 (green), Some 3 (amber) and Low 1 to 2 (red), whose reason gives the count of companies the firm could back after checks and the count Thema marks in mandate ("72 seed-stage companies you could back (of 139 Thema marks in mandate)"; left out for Mandate fit only, where it is in the score); **Who's buying (since 2024)**, the named acquirers with repeat counts ("Salesforce (2), Zendesk, Google") or "No repeat buyer" / "No deals since 2024", from 'exits' on the segment, with the deal count as its reason; **Why**, one sentence of 12 to 20 words: the deciding fact with its number, and what it means for the firm, naming one or two example companies on Priority rows ("Fastest-growing segment in the screen, and 72 seed-stage companies you could co-invest in, e.g. [Company A] and [Company B]."). Add **Top targets** on Priority rows once step 8 has saved them, and data-provider figures only when the user chose those sources, with the source in the column name. Leave out what Thema already shows or what never varies: subsector, confidence, and New to us on the New ideas path. Check the list against references/presenting.md (Columns) before saving. Fill every column for every segment on it, then read the shortlist back with 'get_shortlist' and fill any row left blank; segments too small to score are Deprioritised, so they aren't saved; say how many there were.
    - **Don't pad:** if nothing reaches Priority, say so and suggest how to widen the scope. When one market has no Priority segment, say so in one line and suggest the lens that would rank it better (for example Consolidation for a mature market with active buyers).
    - **Type by tier:** set each market's segment types with 'replace_segment_types', one type per tier and nothing else: **Priority** and **Outside mandate** are core (blue), since both are the attractive segments and the legend tells them apart, **Watch** is adjacent (yellow) and **Deprioritised** peripheral (grey), so the legend has four entries plus Thema's Other. Leave out a tier no segment reached. Themes stay in the shortlist's Theme column and in the step 4 summary, never in the labels. Each description gives the tier's score range. Every scored segment goes in exactly one; segments too small to score go in Deprioritised, and Thema's Other stays Other.
    - **Save the charts:** pick and save this screen's charts (see references/charts.md), grouped by tier, with the market's name in every title. Always include the lens chart, since it shows how close the segments are on the lens that ranked them.
8. **Save the companies and show the card,** as evidence for the tiers, straight after step 7 and without asking first, in both modes:
    - **Demoted segments:** when the check in step 6 demoted a segment, name the companies behind it with the reason.
    - **Outside mandate segments:** say in one line each what about the mandate would have to change for it to fit (for example "fits if you'd go down to 50 staff" or "fits with carve-outs"). Don't list, show or save their companies unless the user asks; when they do, start with the ones in the mandate's countries that come closest to fitting, and name the limit each one misses.
    - **Priority segments:** every Priority segment gets its own top 10 mandate-fit companies, saved as a company shortlist named "Top targets: [segment]" ('create_shortlist' with company items, filled and read back like the segment screen) and shown as a chip under the card's Shortlists tab, in both modes, however many there are: one if there is one, eight if there are eight; never a separate card per segment. Never pick a top few and offer the rest, and never merge two segments into one tab. Draw them from the companies Thema marks in mandate ('in_mandate' on), never a headcount or ownership range of your own. Every company name links to its Thema record ('company_links'). Triage them first, as Find targets does (see references/data.md, Triage): companies the firm could buy come first; ones that pass the mandate but score below the bar are "3 Not a fit", and ones that break a limit are at the bottom marked "4 Outside mandate", each with the reason. Status follows the score's tier, as in Find targets: "1 Recommended" (Tier 1), "2 Check" (Tier 2), "3 Not a fit" (Tier 3). Add the same columns as Find targets (see references/data.md, Shortlists): status, **Score**, a rubric of Find targets' five criteria out of 25 (Fit, Market position, Scale and growth, Business quality, Actionability, each 1 to 5) with its tiers as the bands (Tier 1 20 to 25 green, Tier 2 15 to 19 amber, Tier 3 under 15 grey), scored from what steps 6 and 8 checked, each criterion with a one-line reason, and left blank only for Outside mandate companies, so they sort to the bottom; who owns it (validated in step 6, with its source tag); last round and total raised as currency; and why it matters. Find targets firms up the same score later rather than starting a new one.
    - **Light enrichment:** add from the user's connectors: revenue or valuation from a data provider where one is connected, with the source in the column label. Facts from the connectors can move a company's status in the triage. Score from what you have; deeper enrichment is Find targets' job.
    - **Show it as one card:** check the output against references/presenting.md first. Once the types, both kinds of shortlist (with the segment shortlist's Top targets column filled) and the charts are saved, show the strongest market as one card with a single 'visualize_market' call, after every market's charts are saved (see references/data.md, Showing it in chat): the segment screen and the Top targets lists under Shortlists, the charts under Charts, and the map. Follow it with one line on the rest: "39 segments are Deprioritised (grey on the map), 4 of them too small to score; ask to see them". Show the Deprioritised ones, with their reasons, only when the user asks, from the market's segments rather than from a shortlist. Point out segments in an earlier segment screen ("in your Public Sector screen on 15 Dec"). With more than one market, the card's brief chip switches between them: say in one line what the others hold. Don't draw your own combined table.
    - **Say where the company lists are:** after the card, one line naming every Top targets shortlist saved and how many companies each holds ("Saved 4 company shortlists: Top targets: Construction Site Intelligence (10), …").
    - In Interactive mode, let the user re-rank or move segments between tiers, then update the types and the shortlist.
    - **Next 10:** after the card, ask whether the user wants the next 10 for any Priority segment. When they do, add them to that segment's Top targets shortlist and show the next 10 from the same segment with the same triage and columns, without repeating companies already shown. After the second round, suggest moving to Find targets to firm up their scores with full checks, since the screen scores from a first read.
9. **Present the results.** Don't present a market whose segments have no themes: group them first (step 4). Never show a market map before its segments carry their tiers.
10. **Go deeper.** In Run it for me, write the deliverable (see references/presenting.md, Run it for me). Then ask which segment the user wants to screen companies in, recommending the strongest Priority segment. Show that segment's top 10 companies by mandate fit, as Find targets does, and hand over to Find targets with that market and segment.
11. **Learn** (see Learn).

In Run it for me, run steps 1 to 11 without stopping, except for the confirmations in Learn.

## Scorecard

Score every segment in two steps. First **attractiveness**: four criteria, each 1 to 5, out of 20, none of them using the mandate. Then **mandate fit**, 1 to 5, shown as its own column and used only to decide between Priority and Outside mandate. A segment the firm can't buy today can still be the best idea in the screen.

| Criterion | What it measures |
|---|---|
| **Lens strength** | How the segment does on the main lens's metrics against every segment in the screen, across all its markets. The top fifth scores 5 and the bottom fifth 1. Name the criterion after the lens ("Growth (the lens)") and give each segment's metric values against the screen's median as its reason. |
| **Fit to brief** | How well the segment fits the screen's thesis and lens, from Thema's own marks: core 4 or 5, adjacent 3, peripheral 1 or 2. On the New ideas path, score on how well the segment fits the thesis, not on how far it sits from the firm's current categories. A segment holding one of the firm's companies scores the same as any other: flag it instead (see Enrichment); one new to the firm is flagged New to us. |
| **Depth** | How many companies the segment holds, worldwide: 5 for 300 or more, 4 for 150 to 299, 3 for 60 to 149, 2 for 25 to 59, 1 under 25. |
| **Availability** | How open the segment still is: the share of its companies that are independent and how many have been bought in the last 3 years per 100 companies. 5 for 90% or more independent and under 3 deals per 100; 4 for 85% and under 5; 3 for 75% and under 8; 2 for 60% or more; 1 below. Depth counts how many there are, Availability how many are still free, so a big segment doesn't score twice for its size. |

**Mandate fit,** scored apart from the total: how many of the segment's companies fit the mandate: those Thema marks as fitting ('in_mandate' on), less those that break the mandate's hard limits, geography or ownership in triage. For Priority segments, use the count after the company review in step 6. Apply the hard limits on top of Thema's filter, never instead of it.

| Tier | Attractiveness | Meaning |
|---|---|---|
| **Priority** | 16 to 20, top 40% on the lens, and mandate fit 3 or more | Worth building a pipeline in now. |
| **Outside mandate** | 16 to 20, top 40% on the lens, but mandate fit 2 or below | Attractive, but outside the mandate today. Name what would have to change for it to fit: size band, geography, ownership or carve-outs. |
| **Watch** | 12 to 15 | Promising, with the criterion holding it back named. |
| **Deprioritised** | Under 12 | Not for this brief, with a short reason: "already rolled up", "too few companies", "outside the mandate" or "weak on the lens". |

**Contested is a flag, not a score.** Show who is already buying as a column (for example "Constellation and Harris hold 15"), from the consolidators and 'market_ownership', since how busy a segment is already counts in the Deal activity lens.

**Business types out:** a segment whose companies are mostly a business type the mandate rules out (for example consulting or other services for a firm that excludes service businesses) is Deprioritised, whatever its score, with the reason "Mostly [type], which the mandate rules out". Judge it from the companies' business types and descriptions in Thema, not from the segment's name.

**Gate:** Depth of 2 or below means the segment can't be Priority or Outside mandate, whatever its total; mandate fit of 2 or below sends it to Outside mandate, not Priority. A segment must also score 4 or 5 on Lens strength to be Priority, so size alone can't carry a segment the lens doesn't favour.

**Mandate fit only.** The user wants the segments with the most companies they could buy now, so mandate fit is scored in the total: Fit to brief, Mandate fit, Depth and Availability (in the mandate's size band), out of 20: Priority 16 to 20, Watch 12 to 15, Deprioritised under 12. There is no Outside mandate tier. A Mandate fit or Depth of 2 or below means the segment can't be Priority.

**Scoring rules**

- A value on a boundary takes the higher band.
- Use the full 1 to 5 range.
- Score the level, not the quality of the evidence: missing evidence lowers the confidence, not the score.
- Count each strength or weakness under one criterion only.
- Move a score only when new evidence supports it, not because someone disagrees.

**Showing a score.** In a shortlist, as a rubric column (see step 7), so each criterion's score and reason sit in the cell. Above the segment shortlist in chat, one line gives the tier rule ("Priority: 16 or more out of 20, strong on the lens, and a mandate fit of 3 or more out of 5"). Everywhere else, in documents and spreadsheets alike: one row per criterion with its score, a one-line reason, its source and its confidence, then the total and tier. Confidence is High for primary sources (company materials, filings, the firm's own work), Medium for data providers and public sources, and Low for estimates and inference.

## Enrichment

Run it after scoring, on Priority, Outside mandate and Watch segments only, from the sources the user chose:

| Source | What it adds | Shown as |
|---|---|---|
| **CRM** | How many of the segment's companies the firm knows, has met or has passed on, and any live deals. | "Your coverage", e.g. "12 in CRM, 3 met, 1 live" |
| **Portfolio** (from the mandate's notes, '## Portfolio') | Current holdings and exits in the segment. A holding can make it an add-on space rather than a new platform space. | A flag |
| **Documents and notes** (Drive, Notion, Granola, Slack) | Earlier theses, IC memos or discussions. | "Your view": one line on what the team concluded and when |
| **Data providers** (PitchBook, Capital IQ) | Deal and multiple data that fills Thema's gaps. | Labelled with its source |
| **Web** | Owner and deal facts Thema lacks. | Marked [web] |

Facts from the user's connectors can move a segment's scores, for example deal data that shows a segment is already rolled up, with the source of every fact that moved a score cited. Name the source of every enriched fact, keep it apart from Thema's figures, and point out conflicts, such as "Priority on the data, but the team passed on it in 2025: here's why".

## Learn

At the end of every run, note which segments the user chose, which they ruled out and why. Ask when the pattern isn't clear ("You kept the founder-owned ones and dropped the venture-backed ones: is that a rule?"). Then propose the change in one line (for example "add: prefers founder-owned businesses") and save it under '## Learnings' in the mandate's notes, rewriting 'notes' whole with 'create_mandate', only after the user says yes, keeping the rest of the mandate unchanged.

Save the user's preferred output format under '## Preferences' in the notes the same way, once they've chosen it.


## References

Read each when its step says so:

- **references/charts.md:** each journey's chart menu and the rules for charts. Read before saving the charts.
- **references/lenses.md:** each lens's metrics and the AI lens rules. Read before scoring (step 5).
- **references/presenting.md:** the tables, columns, Deprioritised table and the Run it for me report. Read before saving the segment screen (step 7), showing the card (step 8) and writing the report (step 10).
- **references/data.md:** searches, geography and filters, segments, reading and correcting, triage, the missing figure, writing and honesty. Read when building markets (step 1), checking companies and owners (step 6) and triaging companies (step 8).
