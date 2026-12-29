# Presenting results

The journey's results show in one market card (see references/data.md, Showing it in chat). The rules below set what its shortlists and charts hold, and apply to any table shown for a follow-up question.

## Before you show results

Check the output against this list before showing it, in Interactive as in Run it for me. Fix anything missing first; if something can't be done, say which item and why.

- **Journey:** the journey chosen in set-up is answered; with Competitive threats and Comparables, each in its own section.
- **Sources for the searches:** the calls and other sources that framed the searches, named.
- **Competitive threats** (when chosen): competitors grouped as Direct today, Indirect and Future threat, in one table with the company itself as the first row, every company scored on the three position criteria with a confidence, each priced with the basis of its price, and a range per group. No verdict on whether to pursue it. The lens the user chose in set-up is applied; with AI disruption: each segment's reading, the signals behind it in plain words, and the AI view labelled as judgement.
- **Comparables** (when chosen): direct and adjacent rings both shown, each comparable with its ring, why it is in, its price and basis and its owner, and adjacent ones with their difference in offering; rings and deal, trading and funding prices never mixed; median and interquartile range with the count per ring, or indicative below five; the gap between rings explained by offering; what was dropped and why.
- **Earnings call insights** (when chosen): the right version for the company (Effect on the company for a private company or another company's call; Beyond what was said for a listed company's own call); the calls read with their source and date; the points taken from them; the market mapped from them; what Thema shows around it (overlap, demand, money, deals and prices, unnamed rivals, partners, AI pressure, skipping any with nothing); three to six insights, each labelled threat, opportunity or watch with a confidence; what it means for the owner or a buyer; what to watch next; with Thema's data and inference marked apart. Plain words, no internal terms.
- **Exclusions:** companies under the company's own owner left out, and consolidators among the owners pointed out. Every company reviewed and dropped (own owner, minority stake, distressed, not comparable) is listed with its reason and saved in the shortlist marked Dropped, so nothing reviewed disappears.
- **Review:** in Run it for me, every competitor or comparable Thema returned was reviewed, with the counts; in Interactive, the reply says how much the sample covered.
- **Map labelled by the finding:** threat layers or comparable rings, shown again since the types changed.
- **One set of tables:** the memo's tables are the same as the Thema tables in chat: same rows, columns, column names and order; where the memo needs fewer columns, drop from the right, never rename or reorder. Every company name links to its Thema record ('company_links') and carries a confidence.
- **Dated facts and next steps:** anything that argues timing has a confirmed date (undated reports go in Risks or Gaps), and each next step has a suggested owner (a role, never an invented name) and a date.
- **Owners:** every company shown has a confirmed owner with a source tag, or "owner not confirmed" (see references/data.md, Ownership).
- **Key data validated:** owner, revenue or size, latest funding and recent deals checked against the user's connected sources, then filings and the web, each tagged with its source; anything only Thema holds is labelled [Thema only] (see references/data.md, Validating key data).
- **Sources:** every figure carries a source tag, and Thema, connector and web facts are kept apart.
- **Run it for me:** the deliverable for the journey, with every section of its template, in the format the user chose.
- **Charts:** the charts picked from this journey's menu in references/charts.md are saved, grouped by the market's labels, and show in the card's Charts tab; the reply names what the most useful one shows.
- **Evidence note:** the output closes with what is known, inferred and assumed, and the biggest item to check.

**Rules for every table**

- Present Thema's records with their 'visualize_' tool, with Thema's fields first, never retyped as your own columns, so they keep Thema's source.
- Your own columns are the shortlist's AI columns: save it, add them with 'add_shortlist_column', one value each, and fill them with 'update_shortlist_rows' with their reasons. Order them as below.
- Figures from a connector go in their own column with the source in the label (for example "Revenue (PitchBook)"). Leave a cell blank rather than guess.
- Write each cell as a short plain sentence someone could understand without the conversation. Never leave "unverified" on its own; say what is unverified.
- Then write two or three sentences on the finding. Don't repeat the table in prose.
- Show your columns with 'visualize_market' on the 'shortlists' tab; the 'data' tab shows only Thema's fields.

**The answer first:** in two or three lines: where the company stands, what it would be priced against, or what the calls reveal, depending on the journey; with the AI disruption lens, whether AI threatens it.

### Competitive threats

**One competitor table:** the Competitors shortlist with 'visualize_market' on the 'shortlists' tab. No separate scores table.

- **First row:** the company itself, its layer shown as "Company assessed", so every rival reads against it.
- **Then by layer:** Direct today, Indirect, then Future threat, most important first within each.
- **Columns, left to right:** Thema's fields (country, employees, employee growth, founded year, total raised), then yours: layer, market position, scale and growth, business quality (each 1 to 5, in one rubric column), who owns it, price (with its basis: listed EV/revenue, deal multiple and year, or last round valuation, or "none disclosed"), and why it matters.

Under the table, one line per layer for its price range, or "no disclosed prices" once for a layer with none. Then two or three sentences on the competitors that matter most and why, and one line on the future threats to watch: what would turn each into a direct rival. Give a score's reason when the user asks about a company.

### Comparables

Keep this apart from the competitor table. Mark a company that is also a competitor rather than leaving it out of either set.

1. **One table per kind of price,** with both rings in it, direct rows first:
    - Deals with 'visualize_exits'.
    - Listed companies with 'visualize_companies'.
    - Private rounds with 'visualize_funding_rounds'.

    Your columns, on the Comparables shortlist:
    - Ring (Direct or Adjacent).
    - Difference in offering from the company (adjacent rows only).
    - Why it is in.
    - The multiple, with its period.
    - Sponsor or strategic buyer (deals only).
    - Owner.
2. **The ranges,** in one small table in the reply: one row per ring and kind of price (for example Direct, deals; Adjacent, listed), with columns for ring, kind of price, median, low (25th percentile), high (75th percentile) and count, numbers only, so the table stays narrow and nothing is cut off. A row with fewer than five prices says "indicative" and gives its lowest and highest price instead. Deals known only by their price, with no multiple, get their own row with the price range in dollars. Introduce the table in one plain line, such as "What buyers have paid for companies like [Company], as a multiple of revenue".
3. **What drives the gap:** two or three lines, one for each difference in offering. Each line gives the difference, how far the company is from it, and whether it is evidenced or a hypothesis.
4. **Where the company sits,** in one or two sentences: where it sits in the direct range today, and what would move it towards the adjacent range. Never give a single price.

### Earnings call insights

Open with one line saying whose call was read and for which company, for example "[Listed company]'s October trading update, read for what it means for [company]". Use plain words throughout (see the journey).

1. **What the call said:** a short table of the points taken from it, each with the company that reported it, the call's date and the source. For Effect on the company, keep only the points that touch the company.
2. **The map:** the market built from them, shown with 'visualize_market', in two or three sentences on what it covers.
3. **What Thema shows,** one short block each, with its 'visualize_' table: where they overlap, where demand is moving, the money, deals and prices, rivals the call didn't name, partners and supply chain, and AI pressure (see Run it for me, C, for what each holds). Skip a block Thema has nothing for, and say so in one line.
4. **The insights,** strongest first, one entry each (see Run it for me, C, Insight entry).
5. **What it means for the owner or a buyer,** and **what to watch next.**

Then one line on the calls read and anything they named that Thema couldn't map.

### AI disruption lens

When the user chose it (alone or with Both): a shortlist of the company's segments with 'visualize_market' on the 'shortlists' tab, showing the columns from references/lenses.md as Thema's fields, then your columns: the reading (at risk, durable or no clear signal) and the signals that drove it, in plain words. Then the competitor table again with a column for each rival's segment reading. Say plainly when a signal the reading needs isn't available yet, without describing how Thema computes it. Then the AI view for the company, labelled as judgement.

**Interactive:** the answer, the market map, then the journey's tables in turn, with the offer to go deeper on any part. At the end, offer the next journey and to write it up as the journey's deliverable (see Run it for me), asking the format.

### Shortlists

Save each journey's set as its own shortlist, named after the company:

- **Competitors:** 'create_shortlist', holding every competitor reviewed, dropped ones included and marked Dropped with the reason, with columns, not notes (see references/data.md, Shortlists): status ("1 Included", "2 Dropped"), threat layer ("Company assessed", "Direct today", "Indirect", "Future threat"), the segment reading with the AI disruption lens, position as a rubric of the three position scores out of 15 (Market position, Scale and growth, Business quality; bands Strong 12 to 15 green, Middling 8 to 11 amber, Weak under 8 red), price as a number with its multiple named in the column ("EV/revenue (x)") and its basis as text, owner and last round with its source, last round and total raised as currency, and why it matters or why it was dropped.
- **Comparables:** 'create_shortlist', named "[Company] comparables", holding every comparable reviewed, dropped ones included and marked Dropped with the reason, with columns: status ("1 Included", "2 Dropped"), comparables ring, price as a number with its multiple named in the column and its basis as text, owner and last round with its source, last round and total raised as currency, and why it is in or why it was dropped; and the deals as a Transactions shortlist with 'create_shortlist' and exit items. 'transaction_comparables' doesn't return the deal ids a shortlist needs, so read them with 'exits' on the comparable companies first.
- **Earnings call insights:** the companies the insights point to, as "[Company] call insights", with columns: the insight, the relationship it came from, owner and last round with its source, and why it matters as one sentence with its deciding number.

## Run it for me

Run the journey, then write the deliverable for it, in the format the user chose in set-up.

**Every Run it for me deliverable**

- **Funnel:** how many companies were screened, how many passed, how many were checked, and how many were kept, per journey, with the main reasons for exclusion.
- **Dated screen:** the market, its searches and filters, the journey and lens, and the date, so a rerun can be compared.
- **Save first:** save the shortlists, then write the deliverable in the format the user chose.
- **Built on Thema:** every section rests on what Thema holds (segment metrics, funding, deals and multiples, owners, company descriptions, the AI disruption columns) and says so, with connector and web facts kept apart (see references/data.md).
- **Evidence note** to close (see references/data.md, Writing).

### A. The competitive threats memo

| # | Section | What goes in it |
|---|---|---|
| 1 | Summary | Where the company stands, the three threats that matter most, and with the AI disruption lens whether AI threatens it. The reader can stop here. |
| 2 | The company | What it sells, to whom, how it earns, its size, growth and owner. |
| 3 | The field | The market map and its segment types, and for the company's segments: headcount growth, funding growth, new entrants and how concentrated they are. |
| 4 | Competitor table | The company first, then every competitor by layer, scored and priced. |
| 5 | Direct rivals | One entry per direct rival (template below). |
| 6 | Indirect threats | Platforms that bundle the company's product and services that substitute for it, with what they would need to win its customers. |
| 7 | Future threats | Young, funded rivals: their rounds, the investors behind them, and what would turn each into a direct rival. |
| 8 | Who is consolidating | Owners holding several companies in the field, recent deals and their multiples, and whether the company is more likely a target or a buyer. |
| 9 | AI disruption lens | When chosen: each segment's reading and the signals behind it, and the AI view for the company, labelled as judgement. |
| 10 | Your coverage | From the CRM and the firm's documents: who the firm knows, earlier work and live deals. |
| 11 | Risks and what to verify | The biggest threats and the checks that would settle what is uncertain. |
| 12 | Gaps | The figures no source had. |
| 13 | Method and sources | The dated screen, the evidence note and the sources. |

**Direct rival entry,** in the same order every time:

- **What it sells:** to whom and how it earns, from Thema's description.
- **Overlap:** the segments, customers and products it shares with the company.
- **Momentum:** headcount growth, latest round and recent deals.
- **Scores:** the three position scores with reasons and confidence.
- **Owner and price:** who owns it, since when, and its price with basis.
- **What would make it a bigger threat:** the move to watch.

### B. The comparables memo

| # | Section | What goes in it |
|---|---|---|
| 1 | Summary | The range a buyer would start from today (direct), what the adjacent offering could support, and the two differences that drive the gap. The reader can stop here. |
| 2 | What makes a company comparable | One line for each ring. |
| 3 | Direct comparables | The table, each with why it is in, its price and basis, and its owner. |
| 4 | Adjacent comparables | The table, each with its difference in offering from the company. |
| 5 | The ranges | Rings by kind of price: median, interquartile range and count, or indicative. |
| 6 | What drives the gap | One entry per difference (template below). |
| 7 | Deal context | Who is buying in the space, sponsor or strategic, how deal timing and unusual markets (such as the 2021 highs) affect the multiples. |
| 8 | Where the company sits | Where it sits in the direct range today, and what would move it towards the adjacent range. Never a single price. |
| 9 | What was dropped | Who and why. |
| 10 | Gaps | The figures no source had. |
| 11 | Method and sources | The dated screen, the evidence note and the sources. |

**Gap entry,** in the same order every time:

- **The difference:** in offering, such as "sells the data, not just the ratings".
- **The evidence:** growth, margins and product descriptions from Thema that show it is priced higher or lower.
- **How far the company is:** already has part of it, could build or buy it, or is far from it.
- **Build or buy:** where buying is plausible, two or three companies in Thema that would add it (a lead into Find add-ons).
- **Evidenced or hypothesis.**

### C. The earnings call insights brief

For Effect on the company (a listed company's call, read for a private company or a peer):

| # | Section | What goes in it |
|---|---|---|
| 1 | Summary | The call in one line, whether it is a net threat or opportunity for the company, and the three things to act on. The reader can stop here. |
| 2 | What the call said | The points that touch the company: strategy, pricing, products, deals and demand, each with its date and a short quote. |
| 3 | Where they overlap | The segments, customer types and products the two share, from Thema's descriptions; their size and growth side by side, and whose position is stronger in each. |
| 4 | Where demand is moving | Headcount growth, funding growth and new entrants in each segment the call talked about: whether demand is rising or falling where the reporting company says it is investing. |
| 5 | The money | Who is funding the space, investors backing several companies in it, and whether rounds are getting larger or more frequent. |
| 6 | Deals and prices | Who is buying in the space, the reporting company's own deals, recent deal multiples and its trading multiple: what the market pays for the space, and what that means for the company's value and exit. |
| 7 | Rivals the call didn't name | Young, funded companies in the same segments that neither side mentioned. |
| 8 | Partners and supply chain | Shared data suppliers, channels and customers, and where a partner of one side works with the other's rival. |
| 9 | AI pressure | The AI disruption reading for the segments the call touches, and whether the reporting company's AI moves point the same way. |
| 10 | Insights | Three to six, one entry each (template below). |
| 11 | What it means for the owner or a buyer | The moves it points to, such as pricing, positioning or add-ons, with leads into Find add-ons or Comparables. |
| 12 | What to watch next | The reporting company's next results date, and the Thema signals to track, such as new rounds or deals in the overlapping segments. |
| 13 | Gaps | What the call or Thema couldn't answer. |
| 14 | Method and sources | The calls read and their source, the dated screen, the evidence note and the sources. |

For Beyond what was said (a listed company's own call), keep the same shape, but organise sections 2 to 9 around who and what the call named, and what Thema shows that it didn't name.

**Insight entry,** in the same order every time:

- **What was said:** the point, with its call and date.
- **What Thema shows:** the evidence, as a table.
- **What it means:** for the company and for the user, labelled as inference.
- **Label:** threat, opportunity or one to watch.
- **Confidence:** High, Medium or Low, with what would raise it.

### D. The threats and comparables memo

One memo: a single summary (where the company stands, the threats that matter most, and the range a buyer would start from), then sections 2 to 11 of the competitive threats memo, then sections 2 to 9 of the comparables memo, then one set of risks, gaps, and method and sources.
