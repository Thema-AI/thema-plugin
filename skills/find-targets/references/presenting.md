# Presenting results

The journey's results show in one market card (see references/data.md, Showing it in chat). The rules below set what its shortlists and charts hold, and apply to any table shown for a follow-up question.

## Before you show results

Check the output against this list before showing it, in Interactive as in Run it for me. Fix anything missing first; if something can't be done, say which item and why.

- **Market:** the market shown, with three short sentences on the segments that matter (step 3).
- **Targets:** every company shown is scored on the scorecard, with its tier and each score's reason and confidence.
- **Flags:** the firm's own holdings and former holdings flagged, and who is already buying in the space.
- **Exclusions:** ruled-out companies shown with a reason each, including ones the user looked at before, at the bottom of the same table and saved in the shortlist.
- **Mandate filter and review:** companies were read with Thema's mandate filter on, not a size or ownership range of your own. In Run it for me, every mandate-fit company in the relevant segments was reviewed and the funnel gives the counts; in Interactive, the reply says how much of the mandate-fit set the sample covered.
- **One set of tables:** the tables in the deliverable are the same as the Thema tables in chat: same rows, columns, column names and order.
- **Links and confidence:** every company name links to its Thema record ('company_links'), and every owner carries a source tag and a confidence.
- **Dated situations:** every situation used to argue timing carries a confirmed date; undated reports go in Risks or Gaps.
- **Next steps:** each with a suggested owner (a role, never an invented name) and a date.
- **Owners:** every company shown has a confirmed owner with a source tag, or "owner not confirmed" (see references/data.md, Ownership).
- **Key data validated:** owner, revenue or size, latest funding and recent deals checked against the user's connected sources, then filings and the web, each tagged with its source; anything only Thema holds is labelled [Thema only] (see references/data.md, Validating key data).
- **Sources:** every figure carries a source tag, and Thema, connector and web facts are kept apart.
- **Charts:** the charts picked from this journey's menu in references/charts.md are saved, grouped by the market's labels, and show in the card's Charts tab; the reply names what the most useful one shows.
- **Evidence note:** the output closes with what is known, inferred and assumed, and the biggest item to check.

## One vocabulary

The chat tables, the Thema shortlist and the deliverable must marry up, so a reader can move between them without translating. Build the column set once (see Columns, below) and use it for 'visualize_market' on the 'shortlists' tab in chat and for every company table in the deliverable. Where a deliverable needs fewer columns, drop columns from the right; never rename or reorder them. Ruled-out companies sit at the bottom of the same table, not in a separate one. Name companies, segments, markets and shortlists exactly as Thema does.

**Rules for every table**

- Present Thema's records with 'visualize_market' on the 'data' tab, never retyped as your own columns, so they keep Thema's source.
- Your own columns are the shortlist's AI columns: save it, add them with 'add_shortlist_column', one value each, and fill them with 'update_shortlist_rows' with their reasons. Order them as below.
- Figures from a connector go in their own column with the source in the label (for example "Revenue (PitchBook)"). Leave a cell blank rather than guess.
- Write each cell as a short plain sentence someone could understand without the conversation. Never leave "unverified" on its own; say what is unverified.
- Then write two or three sentences on the finding. Don't repeat the table in prose.
- Show your columns with 'visualize_market' on the 'shortlists' tab; the 'data' tab shows only Thema's fields.

**Columns, left to right**

1. **Thema fields:** segment (primary category), country, employees, employee growth, founded year, acquisitions made, total raised.
2. **Your columns:** status, tier, who owns it (with source tag), platform or add-on, why it matters for a deal.
3. **Connector columns,** where you have them: revenue, EBITDA, valuation, deal history, whether the firm knows the company.

Order: Recommended first, then add-ons and Check, then Not a fit, then Outside mandate. Leave out revenue, EBITDA and margins unless most companies have them, and Thema's scores. Put parent company, last acquired date and funding stage into the ownership sentence.

**Interactive:** show the first 10 from the sample with status, tier and reason in the table, then "next 10" when asked; give a target's full scorecard when asked.

### Shortlists

Save one Targets shortlist with 'create_shortlist' under a clear name. It holds every company reviewed, Not a fit and Outside mandate included, so the user can see what was discounted and why. Record each company in columns, not notes (see references/data.md, Shortlists): status, role (Platform or Add-on), score where scored as a rubric of the five criteria out of 25 whose bands are the tiers (Tier 1 20 to 25 green, Tier 2 15 to 19 amber, Tier 3 under 15 grey), owner and last round with its source, last round and total raised as currency, why it is or isn't a target as one sentence with its deciding number; a note holds only what the user said about it. Mark ownership as unverified when no source confirms it, and prefer primary sources such as company or sponsor announcements.

## Run it for me

Review every company in the market's relevant segments that Thema marks as mandate-fit (read with 'in_mandate' on). Triage all of them with Thema's data, run the full checks on everything that reaches Recommended or Check, and score those.

**Every Run it for me deliverable**

- **Funnel:** drawn as one funnel, not a table: companies in the market, mandate-fit, reviewed, real, buyable, checked and recommended, with the drop-off and main reasons for exclusion at each stage.
- **Dated screen:** the markets, their searches and filters, the lens and the date, so a rerun can be compared.
- **Save first:** save the Targets shortlist, then write the deliverable in the format the user chose.
- **Evidence note** to close (see references/data.md, Writing).

**From a theme: a deep dive.** The reader may not know the space, so teach it, give a verdict, then the targets.

| # | Section | What goes in it |
|---|---|---|
| 1 | Verdict | Whether the space is worth pursuing for this mandate, target richness, and the two or three names to call first. The reader can stop here. |
| 2 | The space | What is in scope, adjacent and out, and where it sits in the value chain. |
| 3 | Why now, why here, how we'd play it | Half a page at most: what makes the next 12 to 24 months the window, what earns this space effort over the next one, and the single most credible entry move with the first action. |
| 4 | Competitive structure | Consolidators, scaled players, challengers and the long tail. |
| 5 | Targets | Platforms, add-ons and carve-outs, grouped and ranked by tier, using the template below. |
| 6 | Not a fit and outside mandate | Who and why, the two kept apart, with the funnel. |
| 7 | Network and outreach | Who the firm already knows, from its CRM and documents, and the advisers on recent deals. Never invent names. |
| 8 | Risks and next steps | The strongest counter-case, what would change the verdict, what to verify. Next steps each with a suggested owner (a role) and a date. |
| 9 | Method and sources | The dated screen, the evidence note and the sources. |

**From a company: a targets memo.** The reader knows the space through the reference company, so lead with targets.

| # | Section | What goes in it |
|---|---|---|
| 1 | Verdict | The verdict and the names to call first. |
| 2 | What makes a company comparable | One short paragraph. |
| 3 | Targets | Using the template below. |
| 4 | Not a fit and outside mandate | Who and why, the two kept apart, with the funnel. |
| 5 | Network and outreach | As in the deep dive. |
| 6 | Risks and next steps | As in the deep dive, with owners and dates on the next steps. |
| 7 | Method and sources | As in the deep dive. |

**Target entry,** in the same order every time:

- **Situation:** what makes it actionable now, resting on dated facts, each with its date and source. A fact without a confirmed date goes in Risks or Gaps, not here.
- **Owner:** who owns it and since when.
- **Size:** headcount and amount raised.
- **Scorecard:** the five scores with reasons, total and tier.

**Target richness**

| Richness | Tier 1 | Tier 2 | Ways in |
|---|---|---|---|
| **High** | Five or more | Ten or more | Several |
| **Medium** | Two to four | Five to ten | One or two |
| **Low** | One or none | Few | One, if any |

**Outreach packs,** if asked: one per Recommended target, three or four slides (the market, why the firm likes the company, what they could do together), written for the founder so they read as considered rather than generic.
