# Presenting results

The journey's results show in one market card (see references/data.md, Showing it in chat). The rules below set what its shortlists and charts hold, and apply to any table shown for a follow-up question.

## Before you show results

Check the output against this list before showing it, in Interactive as in Run it for me. Fix anything missing first; if something can't be done, say which item and why.

- **Order:** save the segment screen, the Top targets lists and the charts, then show the strongest market as one card, whose brief chip switches to the others: the segment screen and each Top targets list under Shortlists, the charts under Charts, and the map. Say in one line what the other markets hold, and never a merged table.
- **Themes:** every market's segments are grouped into themes. If they aren't, stop and group them before showing anything.
- **Segments:** every segment in every market scored and shown, grouped subsector > theme > segment, each score with its reason and confidence, and the lens metrics in the table.
- **Flags:** Contested (who is already buying) and firm holdings on every segment where they apply.
- **Tier changes:** every segment moved up or down in step 6 shows its company table as evidence.
- **Deprioritised:** not saved in the shortlist and left out of the table in chat; one line says how many there are, how many were too small to score, and that the user can ask to see them with their reasons.
- **Company lists named:** one line says which Top targets shortlists were saved, and the segment shortlist's Top targets column names them on the Priority rows.
- **Companies:** every Priority segment, in both modes, has its own table of 10 mandate-fit companies (from Thema's mandate filter), triaged and scored on the Find targets rubric (ruled-out companies unscored, at the bottom, with a reason each), every company linked to its Thema record with an owner confidence. Each is a chip under the card's Shortlists tab.
- **Outside mandate:** one line per segment on what about the mandate would have to change, with no company list unless the user asked for one.
- **Charts:** the lens chart (first on the Screen segments menu in references/charts.md) and the others picked are saved, coloured by tier, and show in the card's Charts tab; the reply says what the lens chart shows.
- **Companies reviewed:** in Run it for me, every mandate-fit company in every Priority segment was reviewed, and the funnel gives the counts; in Interactive, the reply says how much of the mandate-fit set the sample covered.
- **Map labelled by tier:** four types at most: Priority and Outside mandate (blue), Watch (yellow), Deprioritised (grey), plus Thema's Other; no themes in the labels. Shown in the market card, and again whenever the types change.
- **Path:** the reply says which path was used (Our verticals or New ideas); on New ideas every segment is new to the firm, so say it once in the reply rather than in a column.
- **One set of tables:** the tables in the report are the same as the Thema tables in chat: same rows, columns, column names and order (see One vocabulary).
- **Dated timing:** every fact in a "Why now" carries a confirmed date; undated facts are in Risks or Gaps.
- **Next steps:** each with a suggested owner (a role, never an invented name) and a date.
- **Owners:** every company shown has a confirmed owner with a source tag, or "owner not confirmed" (see references/data.md, Ownership).
- **Key data validated:** owner, revenue or size, latest funding and recent deals checked against the user's connected sources, then filings and the web (always, even when the user chose few or no sources), each tagged with its source; anything only Thema holds is labelled [Thema only] (see references/data.md, Validating key data).
- **Sources:** every figure carries a source tag, and Thema, connector and web facts are kept apart.
- **Evidence note:** the output closes with what is known, inferred and assumed, and the biggest item to check.

## One vocabulary

The chat tables, the Thema shortlists and the report must marry up, so a reader can move between them without translating.

- **Same words everywhere:** Subsector > Theme > Segment, then Tier and Score. The theme *is* the investment idea: never add a separate "investment idea" column or any other grouping the Thema tables don't have.
- **Same columns, same order:** build the column set once (see Columns, below) and use it for 'visualize_market' on the 'shortlists' tab in chat and for every segment table in the report. Where the report needs fewer columns, drop columns from the right; never rename or reorder them.
- **The summary table is a cut of the main table:** the Priority rows, in the same columns.
- **Name things as Thema does:** segment, market and shortlist names exactly as Thema shows them.

**Rules for every table**

- Present Thema's records with 'visualize_market' on the 'data' tab, never retyped as your own columns, so they keep Thema's source.
- Your own columns are the shortlist's AI columns: save it, add them with 'add_shortlist_column', one value each, and fill them with 'update_shortlist_rows' with their reasons. Order them as below.
- Figures from a connector go in their own column with the source in the label (for example "Revenue (PitchBook)"). Leave a cell blank rather than guess.
- Write each cell as a short plain sentence someone could understand without the conversation. Never leave "unverified" on its own; say what is unverified.
- Then write two or three sentences on the finding. Don't repeat the table in prose.
- Show your columns with 'visualize_market' on the 'shortlists' tab; the 'data' tab shows only Thema's fields.

**Columns, left to right.** The main table holds every scored segment across all the markets: Priority, then Outside mandate, then Watch, then Deprioritised. The shortlist and the chat table hold Priority, Outside mandate and Watch only; the Deprioritised rows appear only in the report, or in chat when the user asks. Attractiveness (out of 20) and mandate fit (out of 5) are separate columns, and New to us is a flag column. Group the rows by theme, and sort by score within each theme.

1. **Where:** subsector > theme > segment (category), and market.
2. **Verdict:** its tier, attractiveness out of 20, mandate fit out of 5 (for Mandate fit only, one score out of 20), who's buying, and why, in one sentence with its deciding number (see SKILL.md step 7 for the AI columns; the report also shows 3 to 6).
3. **Size:** number of companies, and number that fit the mandate.
4. **Lens metrics:** three or four, by main lens (see the table below).
5. **Flags:** who is already buying (contested), whether the firm holds a company there, and the secondary lens's flag, if chosen.
6. **Your coverage and Your view:** where enriched.

**Lens metrics in the table**

| Lens | Metrics |
|---|---|
| Consolidation | Top-5 share · independent share · absorption rate (3y) · add-ons (3y) |
| Growth | Founded (3y) · headcount growth · private funding growth · listed peers' revenue growth |
| Deal activity | Deals (3y) · median deal size · sponsor share of buyers · median EV/EBITDA |
| Quality | Listed peers' margin · listed peers' growth · M&A EV/EBITDA · champions |
| AI disruption | Young companies' share of funding · their share of hiring · leaders' headcount growth · listed peers' revenue growth |
| AI durability | Leaders' share of hiring · young companies' share of funding · leaders' acquisitions of young companies · listed peers' EV/revenue |
| Mandate fit only | Companies in the size band · independents · held by a sponsor for four or more years · carve-out candidates |

**Deprioritised segments** are not saved in the shortlist. They sit at the bottom of the report's main table, grouped by reason (few companies in the mandate's size band, weak on the lens, already rolled up, outside the mandate, mostly a business type the mandate rules out), so nothing disappears. In chat, leave them out of the table and say in one line how many there are, how many were too small to score, and that the user can ask to see them.

Mark metrics from listed peers with how many peers they rest on. Thema's table puts its own fields before yours, so subsector and theme can't yet sit next to the segment name: group the rows by theme instead. With several markets, each market's segment screen shows under its own chip on the card.

**Interactive:** the market maps, the segment screen (shortlist and table, without the Deprioritised rows), then for every Priority segment a short read and its table of 10 companies from the sample, with the offer of the next 10, and a one-line list of the figures no source had. Give a segment's full scorecard when asked, and offer the report at the end.

## Run it for me

Score every segment in every market, enrich the Priority, Outside mandate and Watch segments, and write the report.

**Every Run it for me deliverable**

- **Funnel:** drawn as one funnel (Appendix A1), not a table: segments screened, checked against their companies and Priority; then, for the Priority segments, companies Thema marks mandate-fit, reviewed, real and buyable, with the drop-off and main reasons at each stage.
- **Dated screen:** the markets, their searches and filters, the lens and the date, so a rerun can be compared.
- **Save first:** save the segment screen shortlists, then write the deliverable in the format the user chose.
- **Evidence note** to close (see references/data.md, Writing).

**The segment screen report.** Two tabs: a short **Main** tab that carries the decision (about six pages), and an **Appendix** tab with the full evidence. Every scored segment still appears, in the appendix if not in the main tab.

**Main tab**

| # | Section | What goes in it |
|---|---|---|
| 1 | Summary | One drawn 2x2 of every scored segment, attractiveness against mandate fit (for Mandate fit only, mandate fit against availability), each point coloured Priority, Outside mandate, Watch or Deprioritised (grey), labelled with its name, and ringed when New to us. Priority sits top right and Outside mandate top left. Under it, the Priority rows of the main segment table, in its columns, a line each on why. The reader can stop here. |
| 2 | Live situations | Deals a team can act on now, gathered across all segments: sale processes, take-private candidates, sponsors at or past four years' hold, corporate parents refocusing. One row each: company, segment, situation, date of the evidence, source, confidence. Only situations with a dated source; undated reports go in Gaps. |
| 3 | Priority segments | One page per Priority segment, every one in the same template (below), whatever the number. Never shorten a page because it comes later. |
| 4 | Outside mandate | Attractive segments outside the mandate today, a line each: why it's attractive, and what about the mandate would have to change. The ideas the firm wouldn't have looked at. |
| 4a | Watch list | A line each, naming the criterion holding it back. |
| 5 | Next steps | Each with a suggested owner (a role, such as "deal team", never an invented name), a date, and what it decides. |

**On the New ideas path,** put Outside mandate before Priority segments, since the new areas are the point of that screen.

**Appendix tab**

| # | Section | What goes in it |
|---|---|---|
| A1 | Funnel | One drawn funnel, numbers on each stage and the drop-off between (see Every Run it for me deliverable). |
| A2 | Market maps | One per market, labelled by tier: Priority and Outside mandate (blue), Watch (yellow), Deprioritised (grey). |
| A3 | Scorecard | The main segment table: every scored segment, in the same columns as the Thema tables, with its flags. Wide tables live here, not in the main tab. |
| A4 | Deprioritised | Grouped by reason (already rolled up, too few companies, outside the mandate, weak on the lens), plus any dropped markets. |
| A5 | Scope and method | Brief, mandate, lens, the markets and their links, data caveats. |
| A6 | Gaps | The figures no source had, by segment, and every fact left out of "Why now" for want of a date. |
| A7 | Method and sources | The dated screen, the evidence note and the sources. |

**Priority segment page,** the same order every time, for every Priority segment:

- **What it is:** which market it sits in, the problem it solves and who buys.
- **Why now, why here, how we'd play it:** half a page at most, resting on one to five **dated** facts (a new rule, funding rounds, deals, new entrants, news), each with its date and source. A fact whose date you can't confirm doesn't argue timing: put it in Risks or Gaps.
- **Why it scores:** the lens metrics and the full scorecard.
- **Mission-criticality:** what breaks if the product is switched off for 30 days. Judgement, labelled as such.
- **Owner returns:** whether past owners made money exiting, from exits and M&A multiples.
- **Who's buying:** the consolidators and priced deals.
- **Your coverage and view:** from the CRM and the firm's documents.
- **Risks:** the main risks, and the secondary lens flag.
- **Companies:** last on the page, its own table of 10 mandate-fit companies. Every company name links to its Thema record. Columns after Thema's fields: status, owner with source tag, and why it matters. Ruled-out companies at the bottom with a reason each.
