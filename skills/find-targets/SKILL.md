---
name: find-targets
description: "Find the companies to pursue in a theme, a segment or around a company, checked against your mandate. Starts from a theme, a company or a segment from a screen. Builds a Thema market, screens it against the user's mandate, and recommends targets with reasons, checked against the user's other sources. Use for theme deep dives, buy-and-build or platform targets, carve-out, take-private and exit-window targets, and company look-alikes."
---

# Find targets

Find targets answers "who should we call?". It builds a Thema market, screens its companies against the mandate through one lens, and points the user at the few companies that matter, with reasons they can trust and a shortlist to act on. Screen segments decides where to look; Find targets works one space in depth.

Thema is the map, the lens is the question, the mandate decides fit, and the user's other sources confirm what is actionable. Build each market to hold every company in the space, not only the ones you think matter: its shape is what shows fragmentation and competitive dynamics.

## Starting points

| Start | Example | How to build |
|---|---|---|
| **A theme or brief** | "Benchmark price reporting" | Category and query searches. |
| **A company they like** | "Companies like X" | Describe what it sells, to whom and how it earns. Build from a "similar to" search first and its categories second. Before reading Thema's results, list the comparables you already know and check the ones Thema misses with 'find_company'. |
| **A segment from a screen** | A Priority segment from Screen segments | Reuse that market, narrowed to the segment or to every segment typed Priority; don't rebuild it. Set-up only confirms the lens and asks the mode. Start from the screen's company review: it has already read and triaged the mandate-fit companies in the Priority segments (all of them in Run it for me, a sample in Interactive), so reuse that triage and its reasons rather than redoing it, and go deeper on the companies it found real. |
| **A segment marked Outside mandate in a screen** | A segment Screen segments marked Outside mandate: attractive, but outside the mandate today | Reuse that market. Its Outside mandate line names what about the mandate would have to change (for example a lower size band, or carve-outs): confirm that change with the user in set-up, then pass it as 'create_market''s mandate setting or apply it as the filter for this market only, so the saved mandate stays as it is. Say in every output that the screen used a widened mandate, and how. Offer to save the change to the mandate only if the user wants to pursue the area. |

- **Owned reference company:** if the firm already owns it (see the mandate's '## Portfolio' notes), ask whether the user wants new platforms like it or add-ons for it. For add-ons, hand over to the add-on journey, or stay here with the Consolidation lens and the owned company as the reference platform. Then size targets by the add-on target size in the mandate's deal terms, never its headcount band, which sizes platforms: pass that size as part of 'create_market''s mandate setting, and use it in triage. If the mandate sets no add-on size, suggest one from the platform's own size and confirm it in set-up.
- **Lens from a screen:** Consolidation stays Consolidation; Growth, Quality, AI disruption and AI durability become Thematic; for Deal activity, ask whether the user wants platforms (Consolidation) or exit-window targets (Ownership).

## Lenses

Apply one: **Thematic** (default for a theme), **Look-alike** (default for a company), **Consolidation** (buy-and-build, platform targets) or **Ownership** (carve-out, take-private and exit-window targets). Take it from the request or the mandate, and ask only if neither says. Read references/lenses.md for what each favours and the ownership checks.

Every lens produces targets. Carve-outs, take-privates, exit-window companies, platforms and add-ons go in the same results and the same shortlist.


## Two modes

| Mode | What happens |
|---|---|
| **Interactive** (default) | Review a sample and work in rounds of ten ("next 10"), with the user ruling companies in or out as you go. |
| **Run it for me** | Review every mandate-fit company in the relevant segments without stopping after set-up and produce a finished deliverable (see references/presenting.md, Run it for me). |

The user chooses the mode. Unless they have already said which they want, ask in set-up. When the request sounds like a big job, such as a report or a full analysis, recommend Run it for me, but still let them choose.

## Set-up: confirm before building

**Read first.** Read the mandate with 'get_mandate'. **New user check:** if the call fails, the Thema tools are missing, or it returns no mandate or a blank one (every section empty and no countries or bands set), the user is new to Thema. Stop here, before any other question, say in one line that you'll get them set up first and then come straight back to their request, and run the `onboarding` skill, passing their request as the first task. Onboarding returns to this skill once set-up is done, and this skill then skips the questions onboarding answered. Take the countries, headcount and founded bands from its structured fields; when they are empty, draw them and the ownership from its sections, and offer to restructure it with the `mandate` skill. Check for existing work with 'list_markets' and 'list_shortlists': a market on the same theme or company, earlier shortlists that already hold companies in this space, and segment screen shortlists whose Priority segments cover it.

**Advisers: confirm the client first.** If the mandate's investor type is an adviser's client, ask this before anything else, with the question tool: "Use [client]'s mandate, or work for a different client?" For a different client, ask for the client's name and brief as a text question, and pass the brief as 'create_market''s mandate setting, so it is used for that market only and the saved mandate stays as it is. Take the countries and size limits from that brief too, never from the saved mandate, and ask for the countries if it names none. Offer to save it as the mandate only if they will be working for that client from now on.

**Then ask, in one round when you can.** Confirm the set-up with your question tool (tappable choices) if you have one; otherwise ask as a numbered list. A card can't change its questions based on an earlier answer, so when the request names no brief, ask the brief (question 1) on its own first, with the mode beside it, since the searches and existing work depend on it; then ask questions 2 and 3 in a second card. When the request already names the brief, ask everything in one round of up to four questions, with your recommended answer first in each and a one-line reason. **Typed answers:** never offer a choice that needs the user to type, such as a theme, a company or a thesis: picking it leaves nowhere to type. Offer only answers ready to tap, and end the question with where to type their own ("…or type your own theme"), since the question tool's free-text choice ("Something else") takes it. When an answer can only be typed, such as a company name, ask it as a text question on its own. The questions:

1. **Brief and lens:** the mandate in one line, how you've read the brief (a theme, a company or a segment), and the lens. Options: confirm, change the lens, change the brief. With no brief, offer two or three from the mandate, recommended first, and end the question with "…or type your own theme or company": look-alikes of its portfolio companies, a theme from its categories, or an ownership lens such as carve-outs or take-privates.
2. **Searches and where to look:** the planned searches, and the countries they cover. Options: run them in the mandate's countries, named (recommended for finding targets, since it covers those countries in depth), or run them worldwide (recommended when the user wants the full market and competitive context). End the question with "…or type a search to add or change". When the request already names a geography, use it and don't ask where to look; when neither the request nor the mandate sets countries, run worldwide and say so.
3. **Existing work:** any matching market or shortlist with its size and date, including the Priority segments of an earlier segment screen shortlist; say when the brief matches a segment already screened. Options: reuse as is or start fresh, since a built market can't take new searches. Skip if nothing matches.
4. **Mode:** Interactive or Run it for me.

**Run it for me follow-up:** one short round on the output (see references/data.md, Outputs), whether to include outreach packs, and roughly how many companies the screen will cover.

**Confirm before building, every run.** Build nothing until the user has answered set-up in this run. Answers from an earlier attempt in the conversation don't count unless the user says to reuse them; show them as the recommended options instead.

**Skip what's known.** Skip any question the brief, the mandate or a saved preference already answers. If there is still no mandate because the user declined onboarding, go on without one: ask what size, geography and ownership matter, and say in one line that they can run onboarding at any time. If nobody is there to answer, take your recommendations and say which you took.

## Every time

Work through these steps in order. Don't skip one; if a step can't be done, say so.

1. **Build the market, visibly.** Say you are creating it and what it is called. Use the confirmed searches, with 'skill' find-targets, and pass 'filters' as chosen in set-up: the countries only, or empty for worldwide (see references/data.md, Filters at the build). Apply size and age when reading companies.
2. **Check and type the segments.** Read them with 'market_segments', then set the market's segment types (see references/data.md, Segments and Reading and correcting). If those searches return nothing, build from categories (see references/data.md, Searches).
3. **Describe the market** once step 2 has set its segment types (never Thema's generic Core, Adjacent and Peripheral), in three short sentences; the map itself shows in the card at step 6: which segment types matter, two or three key companies in each, and what that means for the brief. For a company start, say in one line what makes a company comparable.
4. **Rank candidates.** Read the companies with Thema's mandate filter on ('in_mandate'), which puts forward the candidates as a first pass. Then apply the mandate's hard limits (size, stage and age floors and caps, business types out), geography and ownership on top, in triage; never use a range of your own instead of Thema's filter (see references/data.md, Geography and filters). Read past the first page, and triage with Thema's data (see references/data.md, Triage). Judge fit from what each company does, through the lens (see references/lenses.md).
    - **Interactive:** review a sample of the mandate-fit companies, rank the 15 to 25 that fit best and show the top 10; the rest wait for "next 10", with the same checks and no repeats. Say how much of the mandate-fit set the sample covered.
    - **Run it for me:** review every company Thema marks as mandate-fit in the relevant segments, paging until all have been read. Don't stop at a top slice. Count what you read (mandate-fit, reviewed, real, buyable) for the funnel.
5. **Verify and enrich before showing.** Skip companies Thema already shows as recently acquired, sponsor-owned, or clearly above the mandate's range. Confirm every owner (see references/data.md, Ownership), using Thema's ownership, deal and funding data first ('market_ownership', 'company_investors', 'exits'), then enrich them from the user's sources (see Enrichment). Don't carry over a rule-out without checking it against the mandate and a source.
6. **Recommend and discount, with reasons.** Save first: the Targets shortlist (step 8) and its charts (see references/charts.md). Then show the market as one card (see references/data.md, Showing it in chat) and write the recommendation around it. Read references/presenting.md for the table, and check the output against its checklist before showing it.
    - Lead with the one to three companies that genuinely fit, each with a one-line reason naming the situation that makes it actionable (founder succession, a first institutional round, a sale by a smaller sponsor, a carve-out, a take-private), using the mandate's own list.
    - Mark each as a platform or an add-on, using the mandate's size criteria (headcount when revenue isn't known).
    - List the ruled-out companies, each with its reason.
    - Leave out companies the firm owns (the mandate's '## Portfolio' notes) and mark former holdings.
    - Point out companies the user looked at before ("in your shortlist X on 12 Nov") and flag ones the firm hasn't seen.
    - Don't pad: if nothing fits, say so and suggest how to widen the market.
7. **Offer the next 10,** with the same checks. Don't repeat companies already shown, and treat anything the user rules out, and why, as part of the brief.
8. **Save and act.** Save the Targets shortlist, holding every company reviewed, Not a fit and Outside mandate included, each with its status and reason (see references/presenting.md, Shortlists), and a **Portfolio** column naming any holding a target competes with (flag it, never drop it), then offer to push the chosen companies to the CRM (see Act) and outreach packs for the top targets.
9. **Learn** (see Learn).

In Run it for me, run steps 1 to 9 without stopping, except for the confirmations in Act and Learn.

## Scorecard

Score every target on five criteria, each 1 to 5. The total is out of 25.

| Criterion | What it measures |
|---|---|
| **Fit** | How closely it matches the brief and the mandate's thesis, through the lens. For an add-on, how well it fits the platform. |
| **Market position** | Competitive position and differentiation. |
| **Scale and growth** | Size against the mandate's range, headcount growth and headroom. |
| **Business quality** | Recurring revenue, unit economics and the mandate's own quality tests. |
| **Actionability** | The ownership situation and timing: founder succession, a sponsor's hold period, a parent's stance on a carve-out. |

| Tier | Total | Meaning |
|---|---|---|
| **Tier 1** | 20 to 25 | Recommended. |
| **Tier 2** | 15 to 19 | Check: promising, one criterion holding it back. |
| **Tier 3** | 5 to 14 | Not a fit for this brief. |

**Gate:** Fit or Actionability of 2 or below means the company can't be Recommended, whatever its total.

**Scoring rules**

- A value on a boundary takes the higher band.
- Use the full 1 to 5 range.
- Score the level, not the quality of the evidence: missing evidence lowers the confidence, not the score.
- Count each strength or weakness under one criterion only.
- Move a score only when new evidence supports it, not because someone disagrees.

**Showing a score.** In a shortlist, as a rubric column (see references/data.md, Shortlists), so each criterion's score and reason sit in the cell; when the company came from a screen's Top targets list, firm up its existing score rather than starting a new one. Everywhere else, in documents and spreadsheets alike: one row per criterion with its score, a one-line reason, its source and its confidence, then the total and tier. Confidence is High for primary sources (company materials, filings, the firm's own work), Medium for data providers and public sources, and Low for estimates and inference.

Tiers set the order of results and shortlists; status ("1 Recommended" for Tier 1, "2 Check" for Tier 2, "3 Not a fit" for Tier 3, "4 Outside mandate" for a company that breaks a limit and isn't scored, and Add-on where it applies) is the plain-language call beside it.

## Enrichment

Run it on every company that reaches Recommended or Check, from the user's connected sources (for example PitchBook, FactSet, Crunchbase, Grata, DealCloud, Affinity or Attio):

| Source | What it adds | Shown as |
|---|---|---|
| **CRM** | Whether the firm knows the company, has met it or passed on it, and any live deal. | "Your coverage" |
| **Portfolio** (from the mandate's notes, '## Portfolio') | Owned now (leave it out) or a former holding. | A flag |
| **Documents and notes** (Drive, Notion, Granola, Slack) | Earlier work on the company or its space. | "Your view": one line on what the team concluded and when |
| **Data providers** | Revenue, EBITDA, valuation, ownership and deal history. | A column with the source in the label |
| **Web** | Owner and deal facts Thema and the connectors lack. | Marked [web] |

- **Scores:** facts from the user's connectors can move any criterion, for example revenue from PitchBook that puts the company outside the mandate's range. Cite the source of every fact that moved a score.
- **Sources:** name the source of every enriched fact and keep it apart from Thema's figures. When sources disagree, say so and mark the fact unverified.
- **Nothing connected:** many users have no data provider. Use web search, say the checks are lighter, and let Thema's own data carry the check.
- **Conflicts:** point them out, such as "Recommended on the data, but the team passed on it in 2025: here's why".

## Act

Always save the shortlist first. Then, if the user has a CRM connected, offer to add the chosen companies to it. Search the CRM for each company first, so you update existing records rather than duplicate them. Show the records you will create or update, with the status, reason and Thema link for each, and write them only after the user says yes.

## Learn

At the end of every run, note which companies the user chose, which they ruled out and why. Ask when the pattern isn't clear ("You kept the founder-owned ones and dropped the venture-backed ones: is that a rule?"). Then propose the change in one line (for example "add: prefers founder-owned businesses") and save it under '## Learnings' in the mandate's notes, rewriting 'notes' whole with 'create_mandate', only after the user says yes, keeping the rest of the mandate unchanged.

Save the user's preferred output format under '## Preferences' in the notes the same way, once they've chosen it.


## References

Read each when its step says so:

- **references/charts.md:** each journey's chart menu and the rules for charts. Read before saving the charts.
- **references/lenses.md:** what each lens favours and the ownership checks. Read before ranking (step 4).
- **references/presenting.md:** the results table, shortlists and the Run it for me deliverables. Read before showing results (step 6) and saving (step 8).
- **references/data.md:** searches, geography and filters, segments, reading and correcting, triage, the missing figure, writing and honesty. Read when building the market (step 1) and triaging (step 4).
