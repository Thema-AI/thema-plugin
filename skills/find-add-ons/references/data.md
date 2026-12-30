# Data reference

Shared with the other Thema journeys; keep it identical across them.

## Building a market

A market holds only the companies its searches find, and neither searches nor companies can be added once it is built. There are three kinds of search:

- **Category** finds every company with that primary category. Use 'search_categories', then widen with 'similar_categories'. If they return nothing, use 'find_categories'.
- **Similar to** finds companies like a reference company or known comparable.
- **Query** finds companies matching a prose description of 20 to 50 words, one per angle, led by the theme. Never name a company or write "similar to" or "looking for".

In every market, include the four to six closest niche categories and one query describing the firm's kind of company in its countries. If the similar and query searches find nothing, build from the categories of known comparables and tell the user.

Always pass 'filters' to 'create_market', because otherwise they come from the saved mandate. Pass them empty for a worldwide market, or pass only the countries in the brief you are using, as the journey says. Never filter by headcount or founded year at the build, because that drops the larger buyers. When you filter on any field, include companies where it is blank. Sort by revenue rather than filtering on it, because few private companies disclose it. If you build for chosen countries, tell the user that competitors, buyers and metrics from elsewhere are left out.

Look companies up with 'find_company' by website domain. Search by name only when you have no domain, and confirm the match. If a company you expected is missing, say so and rebuild with a search for its angle. If no search finds it, show it beside the results as added by hand.

## Segments

Write the market's objective as the brief in one clear sentence, because Thema uses it to judge how central each segment is. Once the market is built, read 'market_segments' and set your own types with 'replace_segment_types', passing every type each time. Pass 'segment_types' to 'create_market' only when you already know the segments.

Use at most four types, plus Thema's own Other, and give a type only to segments the user would treat differently. Each needs a plain label of two to five words, a one-sentence description based on what the segments do, not their metrics, and a tier: core, adjacent or peripheral. The tier sets the colour, and peripheral segments are hidden by default. Put every segment in one type, because any left out fall into Other. Split a type that holds most of the segments. In Interactive mode, offer to rename types or move segments.

If an important segment came from a category you didn't search, rebuild with that category. Companies count in their primary segment but appear in every segment that matches their categories. Financial totals cover only companies that disclose, and a few listed companies often dominate them, so say what each figure rests on.

## Reading and triage

Read companies with 'market_companies' or 'market_segment_companies', and spreads with 'market_distribution'. Start with 'in_mandate' on, and say so when you turn it off. It judges only the mandate's text, not country, headcount or founded year, so check those yourself. It uses the brief the market was built with, so turn it off or rebuild if you reuse a market built for a different brief. When you judge a segment against the mandate, show its total and its count in the mandate's countries. Read the top, middle and end of each segment: the largest and already-owned companies come first, and those furthest from the objective come last. In Interactive mode, review a sample and then "next 10". In Run it for me, keep paging until you have read every company Thema marks as fitting the mandate. Judge size, age and ownership as you read, rather than filtering on them first, because Thema's data can be blank or wrong.

Before showing any companies, compare each one against the right mandate in full: the firm's, the client's, or the add-on brief for add-on searches. Judge each company by what it actually does: a letting agency isn't a technology company, even if its size and age fit. If a company falls outside the mandate, set its status to "Outside mandate" with a rationale. If the mandate gives a company age, such as "0 to 5 years old", work out the founding years from today's date, not the saved ones. If a good fit has a blank field, check the user's other sources. If it is still blank, judge the company on the rest and say what is missing. Set the status to "Unverified" only when nearly everything is blank. Offer to update the mandate if anything is out of date.

Also put companies that clearly can't be bought at the bottom as "Outside mandate". Don't rule a company out only because it is venture-backed, marked as a subsidiary, or missing revenue or headcount. Drop true duplicates, but keep businesses owned by a larger group as possible carve-outs, once you've checked the parent isn't just the company's own holding company. Thema can't remove companies from a market, so set the status of those that don't belong to "Not a fit" with a reason.

## Checking the data

Before showing any company, confirm its owner and any change of control, latest revenue and EBITDA with their year, headcount, latest round and valuation, and recent deals. Do this yourself without asking the user, in this order:

1. Thema: 'company_investors', 'funding', 'exits' and 'financials'.
2. The user's connected sources. Check what is connected now, because the mandate's '## Data sources' notes can be out of date. Prefer these over Thema and note any difference.
3. Registry filings for UK, German and French companies: 'financials' and 'filings'.
4. The web.

Tag every figure and owner with its source, such as [Thema], [PitchBook], [Companies House] or [web], and use [Thema only] when nothing else confirms it. If sources disagree, show both and call the figure unverified. Thema's independence flag doesn't prove who owns a company. Trust filings and the company's or owner's own announcements over data providers. If no source names an owner, write "owner not confirmed". If revenue can't be found, show headcount, and never convert it into revenue or EBITDA. If no data provider is connected, say so once at the top and name the one that would help most.

## Shortlists

Save every set of companies you show as a shortlist in the same reply, including for follow-up questions, without asking. Add to the existing shortlist if the set is the same. Work out every value first, then fill the columns with 'add_shortlist_column' and 'update_shortlist_rows', and read them back with 'get_shortlist' to fill any blanks.

Put each fact in its own AI column, matching the chat table, and use notes only for what the user said. Leave out columns that Thema already shows, including its mandate fit score, or whose value never varies. Write each reason as one sentence of 12 to 20 words with the deciding number. Name buyers with their deal counts.

Text sorts alphabetically, so number status and tier values ("1 Recommended"). Use these column types, and never change the type of an existing column:

- **Rubric** for scorecards: each criterion scored 1 to 5, with a justification comparing its numbers with the median. Leave it blank if there is too little to score. Add band labels only to company scores.
- **Integer with labels** for single scores: 4 to 5 green, 3 amber, 1 to 2 red.
- **Number** for counts, US dollars, percentages and multiples.
- **Yes or no** for flags.
- **Text** for the rest, with a list of values where they are fixed.

Company shortlists have these columns, in order: Status, Role (Platform or Add-on) where relevant, Score where the journey scores, Owner and last round, Last round ($), Total raised ($), Why it matters, then the journey's own. Number every Status value: the journey's own first, then "Not a fit" for companies within the mandate that score too low or don't match the brief, then "Outside mandate", which are not scored. Segment shortlists use the journey's columns.

## Showing results

Report progress in plain text until everything is final. Save the segment types, shortlists and charts ('create_chart', see references/charts.md), then call 'visualize_market' once at the end, on the 'charts' tab if the reply is about charts. Give two or three findings and say which tab shows each, without repeating the card as tables. If there are several markets, build them with the same 'brief' so the user can switch between them on the card. Show the strongest, tell the user they can switch, and say in a line what the others hold, without merging them into one table.

For follow-up questions, use 'visualize_market' ('data' or 'shortlists' tab), 'visualize_investors', 'visualize_exits' or 'visualize_funding_rounds'. Put figures you assemble yourself in a table of at most six columns. Link every company ('company_links'), market and shortlist, and the Mandate page when it changes. If you have no link, write "the Mandate page in Thema".

## Outputs

In Run it for me, ask once during set-up, "How do you want the [deliverable]?", with several choices allowed: Doc, Deck, Spreadsheet or Dashboard. Recommend Doc, or Doc and Dashboard in Screen segments. Skip the question if the mandate's '## Preferences' notes answer it, and otherwise offer to save the choice there. After a yes, save it with 'create_mandate', which replaces 'notes' whole, so pass back every other note unchanged. Use Claude's own Docs, Slides, Sheets and Dashboard where available, or make the matching file.

Lead with the answer, keep it short and in plain English, and explain Thema's terms when they first appear. Never present your own knowledge as retrieved data. Say that deal and funding figures cover only disclosed deals, and if the data can't answer a question, say which source would. End every deliverable with a short paragraph on what is known, inferred and assumed, naming the unverified item that most needs checking.
