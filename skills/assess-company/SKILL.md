---
name: assess-company
description: "Understand one company in its market: who threatens it, what peers are worth, and what earnings calls mean for it. Three journeys - competitive threats (through the lens the user chooses: competitive position, AI disruption or both), direct and adjacent comparables with a range for each (alone or with competitors), and earnings call insights: for a private company, how a listed company's call affects it; for a listed company, what its own call means beyond what it said. Use when asked to assess, profile, value or look into a company, or for its competitors, rivals, competitive landscape, AI disruption risk, comparables, comps, multiples, precedent transactions, or what listed players' earnings calls and reports say about its market, whether the company is a target or already owned."
---

# Assess a company

Answer questions about one company, whether a target or one the firm already owns. Whether to pursue it is a question for Find targets. Read references/data.md first and follow it throughout.

Competitors fight for the same customers' budget and need no price. Comparables are companies a buyer would price this one against, and must have a price. Keep them as separate sets and tables, even when a company is in both.

## Set-up

Read the mandate with 'get_mandate'. If the call fails, the Thema tools are missing, or the mandate is blank, tell the user you'll get them set up first, run the `onboarding` skill with their request as the first task, then return here. If they decline onboarding, ask what size, geography and ownership matter.

If the request names no company, ask for it first. Then, before asking anything else:

- Find the company, and check 'list_markets' and 'list_shortlists' for existing work on it.
- Work out whether it is listed, without asking the user.
- Check Thema's last acquired date and search the web for a completed or pending sale, because Thema can still show a sold company as independent. If there is one, open with the buyer, date and any price, and frame Comparables as the range around that price.
- Note the listed companies around it, using 'competitors' and 'company_investors'.

If the mandate's investor type is an adviser's client, first ask whether to use that client's mandate or work for a different one. For a different client, ask for their name and brief, and pass the brief as the mandate setting in 'create_market'. Only offer to save it if they will be working for that client from now on.

Ask with your question tool, recommending an answer to each question with a one-line reason. Offer only answers the user can tap, and say where to type their own. Skip anything the request, mandate or saved preferences already answer. Build nothing until the user has answered set-up in this run, showing answers from an earlier attempt as recommendations. If nobody is there to answer, take your recommendations and say which.

1. **Journey.** Describe the company in one line, then offer Competitive threats, Comparables, Earnings call insights (naming the calls you could read), or Competitive threats and Comparables together. Recommend the last for "assess", "profile" or "look into".
2. **The journey's own questions:**
   - **Competitive threats, Comparables or both:** ask on one card for the lens (Competitive position, AI disruption or both; not for Comparables alone), whether to reuse the closest existing market or start fresh, and the mode. Recommend Competitive position unless the request mentions AI, and a fresh market if the existing one covers a wider field.
   - **Earnings call insights:** ask whose call to read, offering the listed companies around it and how each relates to it. If the company is listed, offer its own call first. Then ask on a second card which call, with its quarter and date, where to get the transcript, and the mode. Recommend a connected source over the web.
3. **Mode.** Interactive is the default: work step by step, showing the first 10 companies in each group. Run it for me works without stopping, reviews every company, gives the counts in scope, reviewed, kept and dropped, and produces a memo. Recommend it for big jobs, and ask for the output format straight after.

## Steps for Competitive threats and Comparables

1. Profile the company from Thema and its website. List the rivals and comparables you already know, including different products that win the same budget and doing the work in-house.
2. Tell the user which market you are creating or reusing. Write its objective as the company's field, not the user's request. Build it with 'skill' set to assess-company, empty 'filters', a 'similar_to' search on the company, a query on its customers and business model, and its own categories. For Comparables, add a query on business model and scale if the others are narrow.
3. Say where the company's field sits, but don't show the map until the end.
4. Run the journey or journeys, starting with Competitive threats.
5. Set the final segment types. For Competitive threats, use Direct today (core), Indirect and Future threat (both adjacent), and a peripheral type for segments with no rival. Give each segment the type most of its rivals fall in. For Comparables, use Direct ring (core), Adjacent ring (adjacent) and Not used (peripheral).
6. Find the owners of the companies shown with 'market_ownership', and say who owns the company and since when. Leave out companies with the same owner as this one, and point out owners holding several as consolidators and likely buyers.
7. Read references/presenting.md, save each set as its own shortlist named after the company, save four to seven charts chosen from references/charts.md, and present the assessment. Both start with a Status column, "1 Included" or "2 Dropped". The Competitors shortlist has a Threat layer column and the company as its first row. The Comparables shortlist has a Ring column, the kind of price, the multiple and its date.
8. In Interactive mode, offer the other journey on the same market.

Answer follow-up questions with the matching journey's steps on the same market. Add any further competitors to the existing Competitors shortlist. If the user wants a set regrouped, add the grouping to its shortlist as a column.

## Competitive threats

1. Run 'competitors' on the market. In Interactive mode, read at least two pages and stop when a page adds nobody you would keep. In Run it for me, read every page. Results are ordered by similarity, not by how directly a company competes. Look up any known rivals that are missing.
2. Group them as **Direct today** (same customers and business model, similar product), **Indirect** (same customers, different product or model, including platforms that bundle the product) or **Future threat** (founded in the last five years, funded and growing).
3. Price them where you can: EV/revenue from 'public_comparables' for listed companies, the deal multiple and date from 'transaction_comparables' for acquired ones, and the last round's valuation for funded ones. Give each group a one-line range for each kind of price, never mixing trading, deal and funding prices.
4. Score the company and every competitor from 1 to 5 on each criterion, using the direct rivals' median as 3:
   - **Market position:** larger direct rivals, differentiation, distribution and consolidation around it.
   - **Scale and growth:** size and headcount growth.
   - **Business quality:** recurring revenue, unit economics, and what breaks if the product disappears for 30 days, from 1 (nothing), 2 (minor inconvenience), 3 (workflows disrupted) and 4 (revenue or a regulatory duty at risk) to 5 (operations stop). Label that last score as judgement.

   Use the full range, and count each strength or weakness once. Missing evidence lowers the confidence, not the score: High for primary sources, Medium for data providers and public sources, Low for estimates. Change a score only for new evidence. Score a unit of a larger group as that unit, counting its parent's reach under market position.
5. Show the chosen lens, then offer the other.

**AI disruption lens.** Read references/lenses.md, then call each segment at risk, durable or no clear signal, using only Thema's AI disruption columns from 'market_segments' and ranking against the market's other segments. If a column is missing, say so and call it no clear signal. Name the signals in plain words, without describing how Thema computes them. A young, growing rival in an at-risk segment is a sharper future threat. Add an "AI view (judgement)" on whether AI could do what the company's product does, and what protects it.

## Comparables

1. Define two rings in a line each before searching. **Direct** has the same offering, customers and model at a similar scale, and shows where the company is priced today. **Adjacent** has the same customers or space with a different or broader offering, and shows what it could be priced at if it moved that way.
2. Run 'public_comparables', 'transaction_comparables' and 'funding_comparables' on the company for the direct ring, and on one or two typical companies per offering for the adjacent ring. Page through them as for competitors. Run 'transaction_comparables' again priced on 'announcement_date', and look for undisclosed prices on the web. List deals with a price but no revenue separately, outside any multiple range. If few companies have the multiple you need, use enterprise value.
3. Drop minority stakes, distressed companies and those with near-zero earnings, and say which and why. Say whether each buyer was a sponsor or a strategic.
4. Keep five to ten direct and three to eight adjacent comparables, each with a reason, and name how each adjacent one's offering differs.
5. Give the median, interquartile range and count for each ring and each kind of price, never mixing rings, or trading, deal and funding prices. Use one multiple, period and currency: EV/EBITDA where earnings are meaningful, EV/revenue for growth companies. Prefer deals from the last three to five years. Leave a comparable out of the range if its size, growth or margins differ materially from the rest, and show it as a ceiling or floor. With fewer than five prices, list them and call the range indicative, here and in Competitive threats.
6. Explain the gap between the rings with two or three differences in offering, each marked as evidenced or a hypothesis. Say whether the company has each one, could build or buy it (link to Find add-ons), or is far from it. Never give a single price for the company.

## Earnings call insights

Use **Beyond what was said** for the company's own call, and **Effect on the company** for anyone else's.

1. Read only the chosen calls. Keep each point with its call and date, and quotes under fifteen words. If a call names nothing Thema can map, say so and stop.
2. Build one market named after the company and the call, with the space the call points to as its objective. For Effect on the company, search for companies similar to both, their shared categories, and each area where the reporting company is moving towards this one's customers. For Beyond what was said, search on each company and theme it named, and their categories.
3. Read the market's companies, owners, funding and deals. For Effect on the company, look at overlap, demand, funding, deals and prices, unnamed rivals, shared partners and AI disruption, and call each finding a threat, an opportunity or one to watch. For Beyond what was said, look for unnamed competitors, investor activity, ownership links, demand and supply chain.
4. Set the segment types, using real company names:
   - **Effect on the company:** "Head-to-head with [reporting company]" (core), "Where [reporting company] is heading" (adjacent) and "Not affected" (peripheral).
   - **Beyond what was said:** "What [company] talked about" (core), "What [company] didn't mention" (adjacent) and "Not affected" (peripheral).
5. Write three to six insights, strongest first: what the call said, what Thema shows, and what it means for the company and the user. Separate data from inference, and drop any that rest on inference alone.
6. Save the companies behind them as a shortlist named "[Company] call insights", with the insight each came from.

## The user's own sources

Check the user's connected sources for the company and its closest competitors and comparables. Show CRM history as "Your coverage", earlier work as "Your view", and flag anything in the mandate's '## Portfolio' notes. These facts can change any score if you cite them.

## Learn

At the end of every run, propose in one line any rule you see in what the user kept or ruled out, asking if the pattern isn't clear. Once they say yes, save it under '## Learnings' in the mandate's notes with 'create_mandate', which rewrites 'notes' whole, so keep everything else unchanged.
