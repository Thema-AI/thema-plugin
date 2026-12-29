---
name: assess-company
description: "Understand one company in its market: who threatens it, what peers are worth, and what earnings calls mean for it. Three journeys - competitive threats (through the lens the user chooses: competitive position, AI disruption or both), direct and adjacent comparables with a range for each (alone or with competitors), and earnings call insights: for a private company, how a listed company's call affects it; for a listed company, what its own call means beyond what it said. Use when asked to assess, profile, value or look into a company, or for its competitors, rivals, competitive landscape, AI disruption risk, comparables, comps, multiples, precedent transactions, or what listed players' earnings calls and reports say about its market, whether the company is a target or already owned."
---

# Assess a company

Assess a company answers questions about one company, a target or one the firm already owns, through three journeys. Whether to pursue a company is Find targets' job, not this one's.

| Journey | The question it answers | What the user gets |
|---|---|---|
| **Competitive threats** | Who is coming for its customers, and how strong is it against them? | Competitors as direct, indirect and future threats in one table with the company itself, every company priced where a price exists, seen through the lens the user chooses: competitive position (every company scored), AI disruption, or both. |
| **Comparables** | What would a buyer price it against, and what could it be priced at? | Direct and adjacent comparables, a range for each, and the differences in offering that explain the gap. Runs alone or together with Competitive threats, on the same market. |
| **Earnings call insights** | For a private company: how does a listed company's call affect it? For a listed company: what does its own call mean beyond what it said? | The version that fits the company (see that journey): what the call said, mapped in Thema, and what it means for the company. A journey of its own, not combined with the others. |

Competitors are not comparables. A competitor fights for the same customers' budget and needs no price. A comparable is a company a buyer would price the company against, chosen on business model, scale, growth and margins, and it must carry a price: a listed company in another vertical can be a good comparable and no competitor at all. Keep the two as separate sets and separate tables, even when a company sits in both.

## Starting point

- **A company the user names,** such as "look into [company]".
- **A handover** from Find targets or Find add-ons, on a Recommended target.

## Two modes

| Mode | What happens |
|---|---|
| **Interactive** (default) | Walk through the journey step by step, with the user steering what to look at next. Review a sample of competitors or comparables, show the first 10 in each group or ring, and offer "next 10". |
| **Run it for me** | Run the journey without stopping after set-up, review every competitor or comparable Thema returns, and produce the assessment memo (see references/presenting.md, Run it for me). |

**How many companies to review, the same in every Thema journey:** in Interactive, review a sample (enough to judge the answer), show the first 10, and work through the rest in rounds with "next 10" when the user asks, without repeating companies already shown; in Run it for me, review every company in scope, paging until all have been read, and give the counts (in scope, reviewed, kept, dropped) in the funnel.

The user chooses the mode. Unless they have already said which they want, ask in set-up. When the request sounds like a big job, such as a report or a full analysis, recommend Run it for me, but still let them choose.

## Set-up: confirm before building

**Company first.** When the request names no company, ask for it on its own (a free-text question) before anything else: the journey options depend on it.

**Read first.** Read the mandate with 'get_mandate'. **New user check:** if the call fails, the Thema tools are missing, or it returns no mandate or a blank one (every section empty and no countries or bands set), the user is new to Thema. Stop here, before any other question, say in one line that you'll get them set up first and then come straight back to their request, and run the `onboarding` skill, passing their request as the first task. Onboarding returns to this skill once set-up is done, and this skill then skips the questions onboarding answered. Find the company by its website domain with 'find_company' (see references/data.md, Searches: Looking up a company). Check for existing work with 'list_markets' and 'list_shortlists': a market already built around this company or its field, and shortlists that already hold it. Work out whether the company is listed, from Thema's ownership data and its owner, checking the web if unclear; never ask the user. **Check for a sale:** read Thema's last acquired date and search the web for the company's name with "acquired", "to acquire" and "agrees to buy", since Thema can still mark a company as independent after a sale is announced. If it has been bought or a sale is pending, say so in card 1's opening line (buyer, date, whether the price was disclosed), and frame Comparables as the range that brackets the price paid. This decides which version of Earnings call insights to offer. Note the listed companies around it, such as its peers, parent, customers, suppliers and partners, from 'competitors' and 'company_investors' (a listed parent or investor) and what you know: you will offer them as options if the user chooses Earnings call insights.

**Advisers: confirm the client first.** If the mandate's investor type is an adviser's client, ask this before anything else, with the question tool: "Use [client]'s mandate, or work for a different client?" For a different client, ask for the client's name and brief as a text question, and pass the brief as 'create_market''s mandate setting, so it is used for that market only and the saved mandate stays as it is. Offer to save it as the mandate only if they will be working for that client from now on.

**Then ask, step by step.** Use your question tool (tappable choices) if you have one; otherwise ask as a numbered list. A card can't change its questions based on an earlier answer, so ask the journey on its own first, then that journey's steps in the order below. Give each question a recommended answer, marked as such, with a one-line reason. Ask each card in your very next message, with nothing run in between. **Typed answers:** never offer a choice that needs the user to type, such as a theme, a company or a thesis: picking it leaves nowhere to type. Offer only answers ready to tap, and end the question with where to type their own ("…or type your own theme"), since the question tool's free-text choice ("Something else") takes it. When an answer can only be typed, such as a company name, ask it as a text question on its own.

**Card 1, the journey.** Start with the company in one line: what it sells, to whom, its size, its owner and whether it is listed. Then offer the journeys, always in this order, marking the one the request points to as recommended. Each option previews what comes next:

- **A. Competitive threats:** "Who is coming for its customers. Next you choose the lens: competitive position, AI disruption or both."
- **B. Comparables:** "Direct and adjacent comparables, a range for each, and what drives the gap."
- **C. Earnings call insights,** worded for the company and naming the calls you would offer:
    - **Private company:** "See how a listed company's call affects [Company]: for example [two or three of the listed companies from Read first]."
    - **Listed company:** "Go beyond what [Company] said on its [latest quarter] call."
- **D. Competitive threats and Comparables:** "Both on the same market. Next you choose the lens for the competitors."

Recommend from the request:

| The request mentions | Recommend |
|---|---|
| "competitors", "rivals", "landscape" | Competitive threats |
| "AI disruption" | Competitive threats, with the AI disruption lens recommended |
| "value", "comps", "multiples", "what's it worth" | Comparables |
| "assess", "profile", "look into" | Competitive threats and Comparables |
| a named call or report, "what are peers saying" | Earnings call insights |

**Then the journey's steps, in this order:**

| Journey | Steps after the journey |
|---|---|
| **A. Competitive threats** | Lens, then existing market, then mode. One card. |
| **B. Comparables** | Existing market, then mode. One card. |
| **C. Earnings call insights** | Company to read, in one card. Then call and mode, in a second card, because the calls depend on the company chosen. |
| **D. Competitive threats and Comparables** | Lens, then existing market, then mode. One card. |

**With Run it for me, one more card: the output,** asked straight after, as the other Thema skills do. Skip it when a saved preference already answers it.

The questions:

- **Lens:** "Which lens do you want on the competitors?"
    - **Competitive position:** recommended, unless the request mentions AI.
    - **AI disruption:** recommended when the request mentions AI.
    - **Both.**

    The user can switch lens once the competitors are shown.
- **Existing market:** the closest existing market or shortlist, with its size and date. Options: start fresh or reuse as is, since a built market can't take new searches. Recommend fresh when the existing market covers a wider field than this company's. Skip the question if nothing matches, and say so in one line.
- **Company to read (C):**
    - **Private company:** "Which listed company's earnings call do you want to see the effect of on [Company]?" Offer the listed companies around it, prepared in Read first, each with how it relates to the company; several can be chosen. Never ask it without them.
    - **Listed company:** "Whose call do you want to read?" Offer the company's own call (Beyond what was said) first, then one to three listed peers, customers or suppliers (Effect on the company).
- **Call (C):** for each company chosen, its latest call with quarter and date (look it up now), and an earlier one if useful. In the same card, ask where the transcript comes from: a connected source that holds transcripts (for example FactSet, S&P Capital IQ, AlphaSense or Quartr), or the web. Recommend a connected source over the web where it has the call.
- **Mode:** Interactive or Run it for me.
- **Output** (Run it for me only): "How do you want the [deliverable]?", naming the journey's deliverable: the competitive threats memo, the comparables memo, the earnings call insights brief, or the threats and comparables memo (see references/presenting.md, Run it for me). Options as in references/data.md, Outputs: Doc (recommended), Deck, Spreadsheet or Dashboard; several can be chosen.

**When the request already names the journey,** skip card 1 and start at its steps.

**Confirm before building, every run.** Build nothing until the user has answered set-up in this run. Answers from an earlier attempt in the conversation don't count unless the user says to reuse them; show them as the recommended options instead.

**Skip what's known.** Skip any question the brief, the mandate or a saved preference already answers. If there is still no mandate because the user declined onboarding, go on without one: ask what size, geography and ownership matter, and say in one line that they can run onboarding at any time. If nobody is there to answer, take your recommendations and say which you took.

## Every time

For Competitive threats and Comparables, work through these steps in order. Earnings call insights follows its own steps (see that journey). Don't skip a step; if one can't be done, say so.

1. **Profile the company:** what it sells, to whom and how it earns, its categories, headcount and headcount trend, funding and owner. Read its website for what Thema doesn't say. List the rivals and comparables you already know, including those that win the same budget with a different product, such as software against a service, or doing it in-house.
2. **Build the market, visibly,** or use the existing one if the user chose to reuse it. Say you are creating or reusing it and what it is called. Searches: a 'similar_to' search on the company, a query on its customers and business model, and its own categories. With Comparables, add a query on the business model and scale if the others are narrow. Write the objective as the company's field. Build it with 'skill' assess-company and empty 'filters' (see references/data.md, Filters at the build): competitors and comparables can sit anywhere, at any size. Note where each is based.
3. **Check, type and show the market.** Read the segments with 'market_segments', set the market's segment types (see references/data.md, Segments and Reading and correcting), and say in two or three sentences where the company's field sits. Don't show the market map yet: it appears once, in step 5, when the segments carry the journey's final labels.
4. **Run the journey:** Competitive threats, Comparables, or Competitive threats then Comparables. With both, keep the two sets and tables apart.
5. **Label the map by the finding.** Once the journey's groups are final, set the market's segment types with 'replace_segment_types' so the map reads at a glance (it shows in the card at step 8): for Competitive threats, the layer most of a segment's rivals fall in (Direct today as core, Indirect and Future threat as adjacent, segments with no rival as peripheral, grey); for Comparables, Direct ring (core), Adjacent ring (adjacent) and Not used (peripheral, grey); for Earnings call insights, see that journey's step 5. Keep to these types, four at most plus Thema's Other, with plain names: what defines a group (for example AR software peers in the direct ring) goes in the shortlist and the text, never in the label.
6. **Find the owners** of the companies shown, with 'market_ownership'. Leave out companies under the company's own owner, and point out owners holding several: they are consolidators and likely buyers.
7. **Set out who owns the company,** and since when (see references/data.md, Ownership), and which owners are consolidating its field.
8. **Present the assessment.** Save first: each set as its own shortlist named after the company (see references/presenting.md, Shortlists), every column filled and read back, in Interactive as in Run it for me: on Competitors a **Threat layer** column (see references/presenting.md, Shortlists) with the company itself as the first row; on Comparables a **Ring** column (Direct, Adjacent), the kind of price, the multiple and its date. Then save the charts (see references/charts.md) and show the market as one card (see references/data.md, Showing it in chat). Never end a reply on an offer to save. Then read references/presenting.md and check the output against its checklist before showing it. Lead with the answer.
9. **Save** is already done in step 8: each saved shortlist is a chip in the card's Shortlists tab; give its link, so the user sees what was saved.
10. **Offer the next journey** in Interactive: after Competitive threats, offer Comparables on the same market, and the other way round.
11. **Learn** (see Learn).

In Run it for me, run steps 1 to 11 without stopping, except for the confirmations in Learn.

**Follow-up questions.** A question after the journey runs the matching journey's steps on the same market, never a shortcut around them. Valuing the company, or comparables for a report, is the Comparables journey, with its two rings, its ranges and its comparables shortlist saved before the answer (see references/presenting.md, Shortlists). More or different competitors is Competitive threats, added to its shortlist. Regrouping a set the user has already seen, such as comparables by type of company, adds the grouping as a column on its shortlist, or saves each group as its own shortlist (see references/data.md, Shortlists).

## Journey: Competitive threats

1. **Find the competitors.** Run 'competitors' with the market. In Interactive, read at least two pages, then keep going until a page adds no company you would keep, and show the first 10 per layer with "next 10". In Run it for me, read every page and review every company returned: the order follows similarity, not how directly a company competes. Check each rival you listed with 'find_company', and list the ones that hold up beside the set, marked as added by hand.
2. **Group them by threat,** from their customer and business model descriptions ('companies'), compared with the company's:
    - **Direct today:** the same customers and business model, selling a similar product.
    - **Indirect:** the same customers, reached with a different product or business model, such as a service against software, or a platform that bundles the company's product.
    - **Future threat:** young companies (founded in the last five years), funded and growing, that could become direct rivals.
3. **Price them** where a price exists: listed companies their EV/revenue ('public_comparables'), acquired companies the multiple they were bought at and when ('transaction_comparables', one call for the market, then split), funded companies their last round's valuation. Never mix deal multiples with trading multiples. Give each layer a one-line range, for example "Direct today: 3 priced, 3.1 to 6.8x revenue", and call it indicative with fewer than five prices.
4. **Score every company,** the company itself and each competitor, on the position scorecard (see Position scores), with deeper evidence for the company than a screen gives: its website and product, headcount trend, funding, filings where they exist ('financials', 'filings'), recent deals and news, and the user's sources (see Enrichment).
5. **Apply the lens the user chose** in set-up:
    - **Competitive position:** the scores above.
    - **AI disruption:** see Lens: AI disruption.
    - **Both:** the scores, then the AI disruption reading on the same table.

    Once the competitors are shown, offer the other lens in one line.

## Journey: Comparables

Comparables come in two rings, and the journey shows both, to give the breadth of how the space is priced:

| Ring | What it is | What it tells the user |
|---|---|---|
| **Direct** | Same offering, customers and model as the company, at a similar scale. | Where the company is priced today. |
| **Adjacent** | Same customers or space, with a different or broader offering: a platform rather than a point product, a data asset, a different revenue model, a further step in the value chain. | What the company could be priced at if its offering moved that way. |

The finding is the gap between the two rings and the differences in offering that explain it.

1. **Define both rings** in one line each, before any search. Direct: business model, customers, scale, growth and margins, for example "vertical SaaS sold to banks, 200 to 800 staff, recurring revenue". Adjacent: the offerings next to it that a buyer would price higher or lower, for example "data and analytics platforms sold to the same banks". Choose comparables for value, not for rivalry.
2. **Find them.** In the market, the direct ring sits mostly in the company's own segments and the adjacent ring in the neighbouring ones, so type the segments that way (references/data.md, Segments). Run each price tool on the company for the direct ring, and on one or two companies that typify each adjacent offering for the adjacent ring.
3. **Price them** with the tool for each kind of price:
    - 'public_comparables' for trading multiples.
    - 'transaction_comparables' for precedent deals. Also run it priced on 'announcement_date': most deals disclose no value, so look on the web for the price of those you keep, marked [web]. A deal whose price is known but whose target's revenue isn't, common when a strategic buys an AI-native company, has no multiple: list it by price in its own row, never in a multiple range.
    - 'funding_comparables' for private rounds.
    - If few carry the multiple the answer needs, price on enterprise value.
4. **Read past the first page:** in Interactive, at least two pages, then keep going until a page adds no company you would keep, showing the first 10 per ring with "next 10"; in Run it for me, every page, reviewing every company returned. The order follows similarity, not comparability. Check each comparable you know that Thema didn't return with 'find_company'.
5. **Clean the set:**
    - Drop companies under the company's own owner.
    - For deals, say whether the buyer was a sponsor or a strategic, and drop minority stakes: they say nothing about a control price.
    - Drop distressed companies and those with near-zero earnings.
    - Say which you dropped and why.
6. **Keep the ones you would defend:** five to ten direct and three to eight adjacent, each with a one-line reason it is in. For each adjacent comparable, also name the difference in offering from the company, such as "sells the data, not just the ratings" or "platform across the workflow, not one module".
7. **Build a range per ring and per kind of price:**
    - **One multiple, one period and one currency.** Use last twelve months or forward. Choose the multiple for the business: EV/EBITDA where earnings are meaningful, EV/revenue for growth companies.
    - **Never mix kinds of price.** Deal multiples carry a control premium, so keep them apart from trading multiples, and both apart from funding rounds.
    - **Never mix rings.** The direct and adjacent ranges stay separate.
    - **Prefer recent deals,** from the last three to five years, and say when the market was unusual, such as the 2021 highs.
    - **Use the median and interquartile range,** not the mean, with the count each rests on.
    - **Treat outliers as a ceiling or floor.** A comparable whose size, growth or margins differ materially from the rest of its ring is a ceiling or a floor, not part of the range.
    - **Below five prices, call the range indicative.** Show the prices as a list with their range, and say what would firm it up.
8. **Explain the gap.** Compare the direct and adjacent medians. Then name the two or three differences in offering that drive the gap, from Thema's descriptions of what the companies sell and how they earn, and from growth and margins where disclosed. For each difference, say whether the company already has part of it, could build or buy it (link to the Find add-ons journey), or is far from it. Mark each explanation as evidenced or as a hypothesis.
9. **No verdict on value.** Give the range a buyer would start from today (direct ring), what a move into the adjacent offering could support (adjacent ring), and what each rests on. Never give a single price for the company.

## Journey: Earnings call insights

A journey of its own. A call supplies the context; Thema maps the space it points to; the insight is what the map shows that the call didn't say. The calls are a starting point, not claims to test. The journey has two versions, set by whose call the user picks in set-up: a private company always gets Effect on the company; a listed company gets Beyond what was said for its own call, or Effect on the company for a peer's.

| Version | When | The question | Read the call for |
|---|---|---|---|
| **Effect on the company** | The company is private, or the user wants another company's call | How does a listed company's call affect this company? | The reporting company's strategy, how it competes, its pricing, products, deals and what it says about customer demand, wherever they touch the company. |
| **Beyond what was said** | The company is listed and the call is its own | What does its call mean beyond what it said? | Who and what it named (companies, products, customers, partners, suppliers), its themes and its strategy, as starting points for the map. |

**Talk to the user in plain words.** Say "the company", "the call", "what it means for [Company]". Never use internal terms such as anchor, second-order relationships, retrieval or index.

1. **Use the calls confirmed in set-up** (see Set-up: Company to read, then Call). Read only those calls, from the source the user chose, and name the source beside everything taken from them. If set-up was skipped, ask those two cards now, before reading anything.
2. **Read the call.** Keep each point with its call and date, and a short quote under fifteen words where the wording matters.
    - **Effect on the company:** what the reporting company said about its strategy, how it competes, its pricing, products and launches, deals, and customer demand, keeping the points that touch the company's segments, customers or channels.
    - **Beyond what was said:** the companies, products, customers, partners, suppliers and competitors it named; the markets, technologies and demand shifts it discussed; and where it says it is investing, building, buying or pulling back.
3. **Map it in Thema, visibly.** Resolve each named company with 'find_company'. Build one market, named after the company and the call, with the objective written as the space the call points to (see references/data.md). Say in one line that you are building it and what it is called, but don't show the map yet: it appears in step 5, once its segments carry this journey's labels.
    - **Effect on the company:** a 'similar_to' search on the company and on the reporting company, a query on each area where the reporting company is moving towards the company's customers, and the categories they share.
    - **Beyond what was said:** a 'similar_to' search on each named company, a query on each theme, and the categories they sit in ('search_categories', 'similar_categories').

    Read its companies, owners ('market_ownership'), funding ('funding') and deals ('exits', 'acquisitions').
4. **Read what the map shows:**
    - **Effect on the company:** for each point from the call, read what Thema shows around it:
        - **Where they overlap:** the segments, customer types and products the two share, and whose position is stronger in each.
        - **Where demand is moving:** headcount growth, funding growth and new entrants in the segments the call talked about.
        - **The money:** who is funding the space and whether rounds are growing.
        - **Deals and prices:** who is buying, the reporting company's own deals, deal multiples and its trading multiple.
        - **Rivals the call didn't name:** young, funded companies in the same segments.
        - **Partners and supply chain:** shared suppliers, channels and customers.
        - **AI pressure:** the AI disruption reading for those segments (see Lens: AI disruption).

        Call each finding a threat, an opportunity, or one to watch.
    - **Beyond what was said:**
        - **Competitors it didn't name:** companies in the same space as the named rivals, especially young, well-funded ones.
        - **Investor activity:** who funds the space, investors backing several companies in it, and where rounds are growing.
        - **Ownership links:** groups owning companies across the themes, consolidators, and links between named partners and rivals.
        - **Customer demand:** where funding, hiring and deals grow or shrink in a theme.
        - **Supply chain:** suppliers, enablers and customers of the named companies, and companies on both sides.
5. **Label the map and show it.** Set the market's segment types with 'replace_segment_types', then show the market as one card (see references/data.md, Showing it in chat), for the first time in the journey:
    - **Effect on the company:** **Head-to-head with [reporting company]** (core): segments both companies are in. **Where [reporting company] is heading** (adjacent): segments the call talked about, or where demand is moving towards the company's customers. **Not affected** (peripheral, grey): the rest.
    - **Beyond what was said:** **What [company] talked about** (core): segments of the companies, products and themes the call named. **What [company] didn't mention** (adjacent): segments with rivals, investors or demand shifts the call left out. **Not affected** (peripheral, grey): the rest.

    Always use the company's real name in place of the brackets. Keep to these three types plus Thema's Other, with plain names: the theme (for example accounting suites or e-invoicing) goes in the text, never in the label. Every segment goes in exactly one, and Thema's Other stays Other.
6. **Write the insights.** Three to six, strongest first. Each: what the call said (with the call and date), what Thema's map shows (a table), and what it means for the company and for the user as investor or seller. Mark Thema's data and your inference apart, and drop any that rest on inference alone.
7. **Save** the companies the insights point to as a shortlist named "[Company] call insights", each note giving the insight it came from, then **Learn** (see Learn).

If the call names nothing Thema can map, say so and stop.

## Lens: AI disruption

A lens on Competitive threats, chosen in set-up (see Set-up) and offered again once the competitors are shown. Read references/lenses.md for the columns. In what the user sees, call it the AI disruption lens and name the signals in plain words; don't describe how Thema computes them.

1. **Read Thema's AI disruption columns** for the company's segments with 'market_segments' (see references/lenses.md). Use only these columns: don't work out splits from the segment's companies yourself, so every reading rests on the same figures in every run.
2. **Call each segment** at risk, durable or no clear signal from those columns, ranked against the market's other segments, not fixed cut-offs. Where a column the reading needs isn't computed yet, say which, and call the segment no clear signal rather than estimate.
3. **Read the competitors through it:** a rival in an at-risk segment, young and growing, is a sharper future threat; one in a durable segment is a steadier direct rival.
4. **Add an AI view (judgement)** for the company itself: whether AI could do what its product does, and what protects it (regulated work, proprietary data, a system of record, physical assets).

## Position scores

Score every company in the competitor set, and the company itself, on the same three criteria, each 1 to 5, so the table compares them row by row. There is no verdict: this is context, not a decision to pursue.

| Criterion | What it measures |
|---|---|
| **Market position** | Its place in the field: how many direct rivals are larger, its differentiation, its distribution, and who is consolidating around it. |
| **Scale and growth** | Its size and headcount growth against the direct rivals' median. |
| **Business quality** | Recurring revenue, unit economics and the 30-day switch-off test: what breaks for customers if the product disappears for 30 days (1 nothing, 2 a minor inconvenience, 3 workflows disrupted, 4 revenue or a regulatory obligation at risk, 5 operations stop). The switch-off score is judgement from the product descriptions: label it so. |

**Scoring rules**

- Score relative to the field: the direct rivals' median is a 3.
- A value on a boundary takes the higher band.
- Use the full 1 to 5 range.
- Score the level, not the quality of the evidence: missing evidence lowers the confidence, not the score. Every company gets a score, even a rival with little public evidence.
- Count each strength or weakness under one criterion only.
- Move a score only when new evidence supports it, not because someone disagrees.
- A company inside a larger group (a unit of a listed major) is scored as that unit, with its parent's reach counted under market position.

**Showing scores.** In the Competitors shortlist, as one rubric column of the three criteria (see references/presenting.md, Shortlists), with the confidence in its reason: High for primary sources (company materials, filings, the firm's own work), Medium for data providers and public sources, Low for estimates and inference. Keep each score's one-line reason and source, and show them when the user asks about a company, or in the memo for the company itself and the direct rivals.

## Enrichment

Run it on the company, and on the direct competitors and comparables where it sharpens the read, from the user's connected sources:

| Source | What it adds | Shown as |
|---|---|---|
| **CRM** | Whether the firm knows the company, has met it or passed on it, and any live deal. | "Your coverage" |
| **Portfolio** (from the mandate's notes, '## Portfolio') | Whether the firm owns it, or a competitor, now or before. | A flag |
| **Documents and notes** | Earlier work on the company or its space. | "Your view" |
| **Data providers** | Revenue, EBITDA, valuation, ownership and deal history. | Labelled with its source |
| **Web** | Owner, deal and news facts Thema and the connectors lack. | Marked [web] |

- **Scores:** facts from the user's connectors can move any criterion here, since the assessment is meant to go deeper than a screen. Cite the source of every fact that moved a score.
- **Sources:** name the source of every enriched fact and keep it apart from Thema's figures. When sources disagree, say so and mark the fact unverified.
- **Conflicts:** point them out, such as "Thema shows it growing faster than its rivals, but PitchBook shows revenue flat".

## Learn

At the end of every run, note which journey the user chose, what they kept or ruled out and why. Ask when the pattern isn't clear ("You kept the founder-owned ones and dropped the venture-backed ones: is that a rule?"). Then propose the change in one line (for example "add: prefers founder-owned businesses") and save it under '## Learnings' in the mandate's notes, rewriting 'notes' whole with 'create_mandate', only after the user says yes, keeping the rest of the mandate unchanged.

Save the user's preferred output format under '## Preferences' in the notes the same way, once they've chosen it.

## References

Read each when its step says so:

- **references/charts.md:** each journey's chart menu and the rules for charts. Read before saving the charts.
- **references/lenses.md:** the AI disruption columns. Read before applying the AI disruption lens.
- **references/presenting.md:** the tables for each journey, the shortlists and the Run it for me memo. Read before presenting (step 8).
- **references/data.md:** searches, geography and filters, segments, reading and correcting, triage, ownership, the missing figure, showing it in chat, writing and honesty. Read when building the market (step 2).
