# Data reference

Shared with the other Thema journeys; keep it identical across them.

## Searches

A market holds every company its searches find, so the searches decide what it covers.

| Search | What it finds | How to use it |
|---|---|---|
| **Category** | Every company whose primary category it is. | Find categories with 'search_categories' and widen from a good one with 'similar_categories'. If those return nothing, find them by name with 'find_categories'. |
| **Similar to** | Companies like one company. Thema matches on what they make, who they sell to and how they earn, not on names or sector labels. | Use for a reference company, and for known comparables. |
| **Query** | Companies matching a description. | One dense prose description of 20 to 50 words per angle, with the theme as the most important element. Never name a company, and never write "similar to" or "looking for". |

- **Reach the mandate's corner of a worldwide market.** When a market is built worldwide (see Filters at the build), each search returns its most relevant companies worldwide. To cover smaller companies in the mandate's countries, add two things to every market: the closest niche categories (four to six from 'search_categories', not two or three, so niche segments are searched directly), and one query aimed at the firm's kind of company in its countries, such as "early-stage startups in the UK, France, Germany and the rest of Europe building AI tools for lawyers and legal teams". After the build, count the companies in the mandate's countries, and if a company you or the user expected is missing, say so.
- **Searches can't be added once a market is built.** Settle them in set-up. When a company you expected is missing, build a new market with the original searches plus one for the angle it represents, and say so. A company the user names, or a comparable you checked with 'find_company', that no search finds goes beside the results, marked as added by hand: it can't be added to the market.
- **When a search returns nothing.** If the "similar to" and query searches find nothing, build from category searches: take the categories of known comparables ('find_company'), find their ids with 'find_categories', add them, and tell the user the market was built from categories only.
- **Looking up a company.** Use its website domain whenever you have it: 'find_company' with by domain returns the one company that owns the site. Use a name only when there is no domain, then confirm the match by its website and description, since name lookups often return look-alikes. A domain that returns nothing means Thema doesn't hold the company: say so.

## Geography and filters

- **Filters at the build:** 'create_market' takes 'filters' (countries, continents, a headcount band and a founded-year band). Left out, they come from the saved mandate, so always pass them, in one of two ways. **Worldwide:** empty 'filters', so the market holds the whole market and its segment metrics describe the market as it is. **Chosen countries:** the countries only, with no headcount or founded band, so the search covers those countries in depth. Each journey's build step says which. Never filter by size or age at the build: it would drop the larger companies doing the buying. Apply them when you read companies (see Triage). Take the countries from the brief in use: a different client's brief, a widened mandate or a geography named in the request comes before the saved mandate. A market built for chosen countries leaves out competitors and buyers based elsewhere, and its metrics describe those countries only: say so in one line. In a market built without the mandate's countries, apply them when you read companies: Thema's mandate filter ('in_mandate') judges fit from the mandate's text only, not its countries, headcount or founded year, so triage checks each company's country, headcount and founded year. Where a segment's numbers are judged against the mandate (depth, availability, mandate fit), count its companies in the mandate's countries and show both ("120 companies, 34 in your countries"). When a company you expected is missing, check it with 'find_company' and show it beside the results, marked as added by hand.
- **Mandate filter:** Thema judges each company against the mandate, or against the brief passed as 'create_market''s mandate setting when the market was built, and returns only those in mandate. It is a judgement against the text, not an exact filter: it puts forward candidates, and passes companies of the wrong size or stage. So apply the mandate's hard limits yourself when you read (see Triage). To see companies outside it, read with 'in_mandate' off, and say so. Never stand in a headcount, size or ownership range of your own for it: read with 'in_mandate' on first, and apply other filters on top. Every journey uses the same review model: in Interactive, a sample and then "next 10"; in Run it for me, every mandate-fit company in scope.
- **Other filters when reading:** apply every other filter when you read the market.
- **Financials:** very few private companies disclose them, so a hard filter on revenue drops most. Prefer sorting and ranking, and don't penalise companies for missing revenue.
- **Blank headcount:** keep companies with no headcount (the filter's or-blank option) and judge them on other fields.

## Segments

- **Segments:** Thema segments the market with its own categories. Without segment types it only marks each segment core, adjacent or peripheral, which says how central a segment is but not what to do with it.
- **Types:** once the market is built, read its segments with 'market_segments' and give the market its own segment types with 'replace_segment_types', named for the journey's question. Pass 'segment_types' to 'create_market' only when you already know the segments, such as when rebuilding a market you have typed before.
  - **Four types at most, plus Thema's own Other.** A map legend is read at a glance: each type is a plain group name ("Priority", "Direct ring"), never a group plus a theme ("Priority: agent tools"). Themes and finer groupings go in the shortlist's columns and in the text, not in the types. **As few types as the user can act on.** Start from what the user will do with each group of segments, such as pursue, watch, ignore or already own, and give a type only to a group they would treat differently. Other is reserved for companies outside the main segments and doesn't count.
    - **Split** a type when it hides something: when it holds most of the segments, or buries a segment the brief cares about in a catch-all.
    - **Merge** two types when they would get the same next step.
    - **More than four** means you are grouping by category rather than by decision: merge before you go further.
  - **Each type** has a label (two to five plain words), a one-sentence description of what belongs in it, and a tier: core, adjacent or peripheral. The tier sets the colour, whether its segments show by default (peripheral is hidden) and which to read first (core). Types that share a tier share a colour, so the labels must tell them apart.
  - **Judge from what segments do,** never from metrics: Thema doesn't see metrics when it sorts, so a type like "Low consolidation" won't work.
  - **Every segment in exactly one type,** except Other. After a rebuild, read the new market's segments and set its types with 'replace_segment_types', passing every type: a segment left out of all of them falls into Other.
  - **Shape them to the journey**, for example, as a starting point, not a template: add-ons (same product, same customer; new product, same customer; same product, new customer; outside the platform's reach), a theme (the theme; enabling technology; the buyers' adjacent tools; further afield), a company's competitors (direct competitors; partial overlaps; substitutes; further afield).
  - **In Interactive mode,** offer to rename a type or move a segment, and apply it with 'replace_segment_types'.
- **Objective:** write it as the brief, in one clear sentence. Thema's first view of how central each segment is rests on it.
- **Membership:** a company sits in every segment that is one of its categories, and counts in its primary one.
- **Metrics:** each segment's metrics are computed from the market's own companies. Financial aggregates cover disclosed companies only and are often dominated by a few listed names: say what each figure rests on.

## Reading and correcting

- Read the market with 'market_segments' (segments, their types and their metrics), 'market_distribution' (how companies spread across fields such as headcount or ownership), and 'market_companies' or 'market_segment_companies' (the companies themselves).
- A highly relevant segment that isn't one of your category searches is a category the other searches found: when it matters to the brief, rebuild the market with it as a category search, and read the segments again.
- **Wrong-fit companies:** Thema can't remove companies from a market, so mark ones that clearly don't belong as Not a fit, with the reason, in tables and shortlists.
- Read a segment's companies at the top, middle and end of its order: the top holds the largest and already-owned companies, smaller ones sit in the middle, and the end holds those furthest from the objective.

## Triage with Thema's data

Before any external check, and before showing companies in any table, use what Thema already holds. Push companies that clearly can't be bought to the bottom, marked Outside mandate with the reason (owned by the firm, recently bought by a strategic, listed and far above the mandate's range, or a different business):

- **Duplicates and carve-outs:** drop only true duplicates (country offices or brands of a company already listed). A business owned by a larger group is a possible carve-out, not a duplicate. A subsidiary flag alone is never a reason to drop one, since many operating companies are marked as subsidiaries of their own holding company.
- **Ownership and price:** independence, parent company and last acquired date; total raised, funding rounds and headcount to judge whether it is within the mandate's range. Use post-money valuation when Thema has it. No funding rounds can point to a first institutional round. Being venture-backed is not a reason to rule a company out on its own.
- **Fit:** business type, to push down non-commercial bodies and businesses that aren't what the brief describes.
- **Hard limits:** apply every limit in the mandate's bands (headcount, founded year) and the total raised, funding stage and market cap limits in its deal terms, each with its floor and cap, and the business types its exclusions rule out. A company that breaks one is Outside mandate, naming the limit ("founded 1919, mandate founded 2021 to 2026"), and doesn't count towards mandate fit. Use the limits of the brief in use: in an add-on search, the add-on size replaces the mandate's headcount band, which sizes platforms, and the mandate's founded band doesn't apply unless the add-on parameters set one; for a different client, that client's limits replace the saved mandate's. When deal terms give a founded age, work the years out from it for today's date ("0 to 5 years" in 2027 is founded 2022 to 2027), use those, and if the saved band is out of date, offer to update it. Keep a company whose field is blank and judge it on the others; a company with every limit field blank stays in but is marked Unverified and counted apart from confirmed fits. Judge Business types out from what each company does (its description and business type), since no Thema field marks them: a small, new estate or letting agency is still a local services firm, not a technology company, and a consultancy is not a software business. Rule these out by name ("local letting agency, not a technology company") even when every number fits. This applies in every journey and every mode, before any company is counted or shown.
- **Size and place:** headcount for size, country for geography.

## Ownership

Before a company appears in any recommendation table, confirm who owns it, in this order:

1. **Thema:** 'company_investors', parent company and last acquired date.
2. **The user's connected sources:** CRM and data providers, preferred over Thema where they differ, with the difference noted. The mandate's Data sources section lists the ones the user works with and which are connected.
3. **Registry filings:** 'financials', for UK, German and French companies.
4. **The web,** marked as such.

Tag each owner with its source, such as [Thema], [PitchBook], [Companies House] or [web]. Thema's independence flag alone is not an answer: when it conflicts with other fields, or Thema shows no investors, keep looking. If no source names an owner, write "owner not confirmed", never "likely founder-owned".

## Validating key data

Thema is the map; the user's other connectors confirm the facts a decision rests on. Before any company appears in a table or a recommendation, validate its key data against them. This applies in every journey and every mode, to every company shown, not only the top few. Do it yourself, as part of the run: never ask the user to check a figure or to approve the checks.

| Figure | What to confirm |
|---|---|
| **Owner and control** | Who owns it, since when, and any change of control since Thema's data was loaded. |
| **Revenue and EBITDA** | The latest figures and their year, or a range. |
| **Size** | Headcount, where another source disagrees with Thema's. |
| **Funding and valuation** | The latest round, its date, and the valuation where disclosed. |
| **Recent deals** | Whether it has been acquired, sold, merged or has bought companies recently. |

**Which source for what.** Use each of the user's sources for what it holds. The mandate's Data sources section lists theirs, by area:

| Area | Use it for |
|---|---|
| **Public company data** | Listed companies' financials, multiples and peers |
| **Private company and investor data** | Owners, funding, deals, and revenue where disclosed |
| **Expert networks and transcripts** | Customer and competitor views, earnings call content |
| **News and research** | Recent events, such as deals and management changes, and market size |
| **CRM and documents** | Whether the firm knows the company, past work and notes |

1. **Check what is connected** at the start of the run, starting from the mandate's '## Data sources' notes: every data provider and CRM the user has connected (for example PitchBook, FactSet, Crunchbase, S&P Capital IQ, Grata, DealCloud, Affinity or Attio).
2. **Validate in this order:** Thema ('company_investors', 'funding', 'exits', 'financials'), then every connected source, then registry filings ('financials', 'filings') for UK, German and French companies, then the web, searching the company's name with words such as "acquired", "raises" and "revenue". Prefer the connected sources over Thema where they differ, and note the difference.
3. **Tag every figure with its source,** such as [Thema], [PitchBook], [Companies House] or [web]. A figure only Thema holds is labelled [Thema only], never shown as confirmed.
4. **When sources disagree,** show both and mark the figure unverified, saying what disagrees.
5. **When no data provider is connected,** say once, at the top of the results, that the checks rest on Thema, filings and the web, and name the connector that would firm them up.

## The missing figure

When a figure a decision rests on, such as size or ownership, is missing from Thema, look for it in 'financials' (registry filings cover UK, German and French private companies), then the connected sources, then the web, marked as such. Otherwise use headcount, labelled as headcount. Never convert headcount into revenue or EBITDA.

## Shortlists

- **AI columns, not notes.** Everything you know about a shortlist item goes in its own AI column ('add_shortlist_column', filled with 'update_shortlist_rows'), one value per column, so Thema shows it and the user can sort and filter by it. Use a note only for something the user said. The columns match the chat table: same names, same order.
- **Few, clear columns.** Add a column only when its value varies across the rows and Thema doesn't already show it (subsector, segment type and company facts are Thema's fields). A column whose value is the same on every row goes in one line of the reply instead. Every reason or "why" cell is one sentence of 12 to 20 words with the deciding number, so it reads on its own: "Fastest-growing segment in the screen, and 72 seed-stage companies you could co-invest in, e.g. [Company A] and [Company B]." A "who's buying" cell names the buyers with repeat counts ("Salesforce (2), Zendesk, Google"), never a bare deal count.
- **Values that sort.** Thema doesn't keep the order items are saved in and sorts text alphabetically, so number any status or tier values ("1 Recommended", "2 Check", "3 Not a fit", "4 Outside mandate").
- **Column types.** Give each column the type that fits its value, so Thema shows it properly (pills, bars, numbers that sort) rather than as plain text. 'add_shortlist_column' describes each type and how to set it; for these journeys:
  - **Rubric** for any score made of criteria that add up to a total (the segment and company scorecards): one criterion per row of the journey's scorecard, each with its 1 to 5 scale and a short description of each score, and band labels with a colour each only where they can't contradict the row's status or tier (a company score whose bands are the status tiers; never a segment score, where the Tier column carries the verdict). Name each criterion plainly, the lens criterion after the lens ("Growth (the lens)"). Fill it with every criterion's value and a justification that gives the numbers behind it, against the screen's or peers' median where there is one ("New companies 23% (median 5%) · headcount +15% (+6%)"), so the user sees how the total was made. A blank score (too small to score) stays blank.
  - **Integer with labels** for a single score on a scale, such as Mandate fit (1 to 5: Strong 4 to 5 green, Some 3 amber, Low 1 to 2 red).
  - **Number** for counts, money and multiples: counts as numbers, money as currency in US dollars (last round, total raised, revenue, valuation), shares as percentages, multiples as numbers with the multiple named in the column ("EV/revenue (x)").
  - **Yes or no** for flags, and only when the value varies across the rows.
  - **Text** for everything else: status, tier, theme, owner, reasons. Give text columns with a fixed set of values their list of values.
  - **Never change an existing column's type.** Thema keeps the old values, and later updates need the original type. To move an older shortlist to typed columns, save a new shortlist with the typed columns from the start, or add the typed column under a new id.
  - Keep a fact in its own typed column rather than inside a sentence: the last round's amount goes in a currency column, and the Owner column keeps who owns it and who led the round.
- **Company shortlists,** in every journey, in this order: **Status**, numbered, in the journey's own words (Recommended, Check, Add-on, Dropped), then the two kinds of rejection, kept apart: **Not a fit**, for a company that passes the mandate's limits but scores below the bar or doesn't do what the brief describes (scored where the journey scores, with what holds it back), and **Outside mandate**, last, for one that breaks a hard limit, the geography, the ownership or the business types out (not scored, with the limit it breaks). Shortlists keep both, so the user sees what was discounted; **Role** (Platform or Add-on) where it applies; **Score**, a rubric of the journey's company scorecard whose band labels are the tiers, where the journey scores companies; **Owner and last round**, with its source tag; **Last round ($)** and **Total raised ($)**, as currency; **Why it matters**, or why it is ruled out, as one sentence with its deciding number (how sure you are goes in this sentence or the score's reasons, not a Confidence column); then the journey's own columns (threat layer, comparables ring, price and its basis, insight); and data-provider figures with the source in the column name. Thema shows its own mandate fit score on every company, so don't add one.
- **Segment shortlists:** use the column list in the journey's own steps.
- **Fill and check:** work out every value first, then create the shortlist, add and fill every column in one go, read it back with 'get_shortlist' and fill any blank. Do this before the reply that presents the results, in every mode: never end a reply on an offer to save.
- **Follow-up questions too.** Every set of companies a reply shows in a table or chart is saved in that same reply, whether a journey step produced it or a later question did, such as a valuation, comparables for a report, a regrouping or a new cut of an earlier set. The same set gets its new columns or items added to its existing shortlist; a new set gets its own shortlist, named after the company and the question, with the columns above. Never show a set of companies without saving it, and never wait to be asked.

## Showing it in chat

The user should never have to leave the chat to see what you are talking about, and everything a journey produces comes back in one place.

- **One card per market, at the end.** Save everything first: the market's segment labels, every shortlist with its AI columns filled and read back, and every chart with 'create_chart' (see references/charts.md), which saves it without showing it. Then show the market once with 'visualize_market', on the 'charts' tab when the reply is about the charts: one card with Shortlists, Charts, Market map and Data tabs, the same as the side pane, with a chip per saved shortlist and its link. The reply around it names two or three findings and says which tab shows each; it doesn't repeat the card as tables. Where a journey step says to show the map, a shortlist or a chart, save it and let the card show it rather than calling a separate widget.
- **Several markets:** show one market at a time, the strongest first. The card's brief chip ("[brief] · market 1 of 3") switches between them; say in one line what the other markets hold. Call 'visualize_market' once for the whole brief, after every market's charts and shortlists are saved: never one card per market in a row, never one card per chart, and never a merged table across markets.
- **Only what's final:** don't show or save anything the journey will change later. Work out every tier, score, label and reason first; then save, fill every column and read it back in one go, and only then show it. Until then, report progress in a sentence or two of plain text (what you built, how it breaks down, what you are scoring next), not as tables, maps or shortlists.
- **Follow-up questions:** when the user asks for a specific view later (a deal list, a company's funding history, a cut of a shortlist), show it with its 'visualize_' tool: segments and the market's companies with 'visualize_market' on the 'data' tab, a shortlist's companies with 'visualize_market' on the 'shortlists' tab, owners with 'visualize_investors', deals with 'visualize_exits' and rounds with 'visualize_funding_rounds'. Figures you put together yourself go in a table in the reply: six columns at most, one value per cell, numbers in their own columns, introduced in one plain line. Save any new set of companies as its own shortlist in the same reply (see Shortlists), and show the market card again when the market or its shortlists change.
- **Links as well, not instead:** link every company, market and shortlist so it opens in Thema, and the Mandate page whenever the mandate is saved or changed (Learn included). Until 'get_mandate' and 'create_mandate' return the page's link, name the page in words: "the Mandate page in Thema".

## Outputs

Every Run it for me run saves its markets and shortlists in Thema: that is not a choice. The deliverable is, asked once in set-up as one multi-select question, "How do you want the [deliverable]?":

| Option | What it is | Best for |
|---|---|---|
| **Doc** | The memo or report, editable and shareable | The full write-up. Exports to Word, PDF or Google Docs |
| **Deck** | The same findings as slides | Presenting to a team or IC. Exports to PowerPoint or PDF |
| **Spreadsheet** | Every segment or company with its scores, reasons, sources and owners | Working the list. Exports to Excel |
| **Dashboard** | Interactive charts of the segments and their metrics | Comparing segments at a glance |

- **Recommend Doc,** or Doc and Dashboard in Screen segments. Several can be chosen.
- **Ask once.** Skip the question when the mandate's '## Preferences' notes already give the output, and save the choice there once made (see Learn).
- **File formats are exports, not options.** PDF, Word, PowerPoint and Excel come from these; if the user asks for a specific file, make that file.
- **Platform:** use Claude's Docs, Slides, Sheets and Dashboard types where the platform offers them; otherwise write the matching file (Word, PowerPoint, Excel, or an HTML page for the dashboard).

## Writing

- **Lead with the answer,** so the reader can stop after the summary and still be informed.
- **Cut** anything that doesn't help the reader understand the space or decide.
- **Plain English;** define any jargon. Labels the user reads (shortlist values, table headers, chart legends) are plain words: "M&A deal" and "listed", not "takeover" or "control deal"; "the middle half of the prices", not "interquartile range". Explain a skill's own term, such as a ring, tier or lens, in a few words the first time it appears in a reply.
- **Tables and bullets** over prose.
- **Source tags:** tag every figure inline, such as [Thema], [PitchBook] or [web].
- **Go short** when unsure, and offer to extend.
- **Evidence note:** close every deliverable with one short paragraph separating what is known (sourced), inferred (reasoned from known facts) and assumed (unverified), and name the biggest unverified item that most deserves checking.

## Honesty about the data

- Base every claim on what your tools returned. Don't present your own knowledge as retrieved data, or extend a list with anything no tool returned.
- Keep Thema's data, the connectors' data and web results apart, and say which is which.
- Deal and funding figures cover disclosed deals and rounds only. Say so.
- If the data can't answer a question, say so and say which source would.
