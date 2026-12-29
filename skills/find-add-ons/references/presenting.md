# Presenting results

The journey's results show in one market card (see references/data.md, Showing it in chat). The rules below set what its shortlists and charts hold, and apply to any table shown for a follow-up question.

## Before you show results

Check the output against this list before showing it, in Interactive as in Run it for me. Fix anything missing first; if something can't be done, say which item and why.

- **Segments:** every segment scored, in one segment table with its tier (Priority, Watch, Deprioritised), each score with its reason and confidence, with the Priority and Watch ones saved in the segment shortlist.
- **Map labelled by overlap:** the kind of overlap with the platform (same product, same customer; new product, same customer; same product, new customer; outside the platform's reach), with no tier in the labels, shown in the market card, and again whenever the types change.
- **Add-on tables:** one per Priority segment, however many there are, each company linked to its Thema record with an owner, source tag and confidence.
- **Review:** in Run it for me, every mandate-fit company in the Priority segments was reviewed and the funnel gives the counts; in Interactive, the reply says how much of the mandate-fit set the sample covered.
- **One set of tables:** the memo's tables are the same as the Thema tables in chat: same rows, columns, names and order.
- **Dated situations:** every situation used to argue timing has a confirmed date; undated ones go in Risks or Gaps.
- **Next steps:** each with a suggested owner (a role, never an invented name) and a date.
- **Flags:** Contested (who is already buying, from 'market_ownership') and firm holdings (from the mandate's portfolio) on every segment where they apply.
- **Tier changes:** every segment moved up or down in step 6 shows its company table as evidence.
- **Baseline:** the platform's baseline and the add-ons you knew before reading Thema's results (steps 1 and 2).
- **Add-ons:** every add-on shown is scored on the add-on scorecard, with its tier.
- **Synergies:** evidenced synergies kept apart from hypotheses that need diligence.
- **Context and exclusions:** companies the platform already owns shown as context, the firm's other holdings flagged, and ruled-out companies shown with a reason each.
- **Owners:** every company shown has a confirmed owner with a source tag, or "owner not confirmed" (see references/data.md, Ownership).
- **Key data validated:** owner, revenue or size, latest funding and recent deals checked against the user's connected sources, then filings and the web, each tagged with its source; anything only Thema holds is labelled [Thema only] (see references/data.md, Validating key data).
- **Sources:** every figure carries a source tag, and Thema, connector and web facts are kept apart.
- **Charts:** the charts picked from this journey's menu in references/charts.md are saved, grouped by the market's labels, and show in the card's Charts tab; the reply names what the most useful one shows.
- **Evidence note:** the output closes with what is known, inferred and assumed, and the biggest item to check.

**Rules for every table**

- Present Thema's records with 'visualize_market' on the 'data' tab, never retyped as your own columns, so they keep Thema's source.
- Your own columns are the shortlist's AI columns: save it, add them with 'add_shortlist_column', one value each, and fill them with 'update_shortlist_rows' with their reasons. Order them as below.
- Figures from a connector go in their own column with the source in the label (for example "Revenue (PitchBook)"). Leave a cell blank rather than guess.
- Write each cell as a short plain sentence someone could understand without the conversation. Never leave "unverified" on its own; say what is unverified.
- Then write two or three sentences on the finding. Don't repeat the table in prose.
- Show your columns with 'visualize_market' on the 'shortlists' tab; the 'data' tab shows only Thema's fields.

**One vocabulary.** Build each column set once and use it for the chat tables ('visualize_market' on the 'shortlists' tab), and for every table in the memo. Where the memo needs fewer columns, drop columns from the right; never rename or reorder them. Name segments, companies and shortlists exactly as Thema does. Ruled-out companies sit at the bottom of the same table.

**Segment table.** Every scored segment: Priority, then Watch, then Deprioritised, grouped by overlap label within each, then sorted by score. Columns, left to right:

1. **Where:** subsector, then Thema's segment.
2. **Verdict:** the overlap label, tier, score out of 25.
3. **Supply:** companies within the add-on parameters, and how many could be bought.
4. **Lens metrics:** fragmentation and progress for Consolidation; growth for Expansion.
5. **Flags:** who is already buying (Contested), and whether the firm holds a company there.

**Deprioritised segments** are not saved in the segment shortlist; they appear only in the memo's segment table, each with its reason. In chat, leave them out of the table and say in one line how many there are and that the user can ask to see them.

**Add-on table.** Grouped by overlap (same product and same customer first, then new product for the same customer, then the same product for new customers), Add-on before Check before Not a fit before Outside mandate. Columns, left to right:

1. **Thema fields:** segment, country, employees, employee growth, founded year, acquisitions made, total raised.
2. **Your columns:** status, tier, overlap, who owns it (with source tag), why it matters, and what it adds to the platform. Every company name links to its Thema record ('company_links').
3. **Connector columns,** where you have them: revenue, EBITDA, valuation, whether the firm or the platform knows the company.

Leave out revenue, EBITDA and margins unless most companies have them. Put parent company, last acquired date and funding stage into the ownership sentence. Confirm each owner before showing it (see references/data.md, Ownership).

**Interactive:** the market map, the segment table, then one add-on table per Priority segment from the sample, with the offer of the next 10 in each. Give an add-on's full scorecard when asked.

### Shortlists

Save a segment shortlist named after the platform holding the Priority and Watch segments with their tiers, and one Add-on Targets shortlist with 'create_shortlist', named after the platform, holding every add-on reviewed, Not a fit and Outside mandate included. Record each add-on in columns, not notes (see references/data.md, Shortlists): status ("1 Add-on", "2 Check", "3 Not a fit", "4 Outside mandate"; see references/data.md, Shortlists), score as a rubric of the five add-on criteria out of 25 whose bands are the tiers (Tier 1 20 to 25 green, Tier 2 15 to 19 amber, Tier 3 under 15 grey), overlap with the platform, owner and last round with its source, last round and total raised as currency, why it matters as one sentence with its deciding number, and what it adds to the platform; a note holds only what the user said about it. Mark size as unconfirmed where no source establishes it.

## Run it for me

Review every company in the Priority segments that Thema marks as mandate-fit against the add-on brief, triage them all with Thema's data, run the full checks on everything that reaches Recommended or Check, and score those.

**Every Run it for me deliverable**

- **Funnel:** drawn as one funnel, not a table: segments scored and Priority; then companies mandate-fit, reviewed, real, buyable, checked and recommended, with the drop-off and main reasons at each stage.
- **Dated screen:** the markets, their searches and filters, the lens and the date, so a rerun can be compared.
- **Save first:** save the Add-on Targets shortlist, then write the deliverable in the format the user chose.
- **Evidence note** to close (see references/data.md, Writing).

**The add-on memo.** Lead with the answer, then the evidence.

| # | Section | What goes in it |
|---|---|---|
| 1 | Summary | One drawn 2x2 of every scored segment (overlap with the platform against add-on supply), coloured Priority, Watch and Deprioritised; the two or three add-ons to pursue first. The reader can stop here. |
| 1a | Live situations | Add-ons a team can act on now: sale processes, founder succession, sponsors at or past four years' hold, carve-outs. Company, segment, situation, date of the evidence, source, confidence. |
| 2 | The platform | Its baseline: products, customers, capabilities and gaps. |
| 3 | Where to look | The market map and the segment scorecard. |
| 4 | Add-ons | One section per Priority segment, every one in the same template, each ending with its add-on table; entries ranked by tier, using the entry template below. |
| 5 | Not a fit and outside mandate | Who and why, the two kept apart, with the funnel. |
| 6 | Network and outreach | Who the firm and the platform already know, from the CRM and documents. Never invent names. |
| 7 | Risks and next steps | Integration risks, what is evidenced and what is a hypothesis, what to verify. Next steps each with a suggested owner (a role) and a date. |
| 8 | Gaps | The figures no source had. |
| 9 | Method and sources | The dated screen, the evidence note and the sources. |

**Add-on entry,** in the same order every time:

- **What it adds:** to the platform, and whether that is evidenced or a hypothesis.
- **Situation:** what makes it actionable now, resting on dated facts with their source. A fact without a confirmed date goes in Risks or Gaps.
- **Owner:** who owns it and since when.
- **Size:** headcount and amount raised, or unconfirmed.
- **Scorecard:** the five scores with reasons, total and tier.

**Outreach packs,** if asked: one per Recommended add-on, three or four slides (the market, why the platform fits, what they could do together), written for the founder.
