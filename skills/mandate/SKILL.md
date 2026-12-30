---
name: mandate
description: "Tell Thema how your firm invests, so every workflow finds companies that fit. Sets up or updates the mandate (the firm's, or for an adviser their client's), which every Thema journey reads. Works for buyout, growth equity, venture capital, hedge fund and public markets, credit, corporate development, family offices and advisers' clients. Drafts it from the firm's own documents, CRM and data providers, translates it into filters Thema can apply, and saves it after the user confirms. Use when the user wants to set up, update or review their mandate or investment approach, or when a Thema journey finds there is none."
---

# Mandate

Thema stores one mandate per user, and every journey reads it. Follow the structure in references/format.md, which gives the deal terms and hard limits for each investor type. Thema scores companies against the six sections, not the notes. An adviser's mandate holds the client they are working for now. A brief for another client is given when starting a journey and doesn't change the saved mandate.

## Steps

1. **Read the current mandate** with 'get_mandate'. If the call fails or the mandate is blank, run the `onboarding` skill, unless it started this one. Otherwise show the mandate and ask whether to update it, rewrite it or leave it. If the investor type isn't known, ask "Which best describes your firm?" with the options in step 2 of `onboarding`. Ask advisers which client it is for.

2. **Ask once which sources you may read:** documents, CRM, data providers, the firm's website and web search. If onboarding has recorded them, use the connected ones, the website and web search without asking.

3. **Gather what the firm says and what it does.** Take the portfolio from the user's own sources first, then Thema ('find_investor' under every name the firm uses, confirmed by website, then 'investor_portfolio'), then the firm's website. For corporate development and advisers' clients, use the company's own 'acquisitions' and 'exits'. For hedge funds, use current positions. Under '## Portfolio' in the notes, save the Thema investor record's name and every holding and exit, with its kind of business, dates, sellers and buyers. For buyout firms, set the add-on target size from the size of the companies its portfolio has bought, at the time they were bought. Base the actionable situations on who the firm has bought from, and note where its practice differs from its documents.

4. **Draft it from the sources only.** Never fill a gap with a typical value. List open points, facts from the web and how you worked out each figure under '## Where this came from'.

5. **Translate it into Thema's terms.**
   - **Sectors:** Look up current holdings and those exited in the last five years by domain, and mark any that are missing "not in Thema". If a holding has no website, match it by name and description and mark it unconfirmed. Describe their categories in plain words under In, without Thema ids or holding names. Suggest neighbouring categories for the user to choose from under Adjacent, and list what the firm doesn't back under Out.
   - **Headcount:** Turn revenue or EBITDA ranges into headcount, using companies in the same categories that disclose both ('segment_companies'). Say how many there were, and if only a handful, suggest the user sets the range. For public markets, use market cap instead.
   - **Hard limits:** Work these out from the holdings when the firm invested. Each needs a floor and a cap, except founded year for buyout firms and family offices, which needs only a latest year. Save countries, headcount and founded year (as calendar years) in the bands. Write the founded age, total raised, funding stage and market cap as text in deal terms.

6. **Confirm with the user.** Show a short summary, then ask up to four questions in a round, most important first, each with your recommendation and a one-line reason. Offer only answers that are ready to tap, and ask for typed answers as text. Ask about any difference between what the firm says and does, and for its core countries if the sources don't settle them. Ask for any missing floor or cap, and never save headcount or market cap without both. Never propose deal terms the sources don't give. Leave out anything the user skips and list it as open. Ask only about the whole firm, and leave the rest to the journeys.

7. **Save it** with 'create_mandate', and tell the user that every journey will now use it and they can edit it on the Mandate page.

## Keeping it current

Journeys propose changes to '## Learnings', '## Preferences', '## Platform briefs' (what a portfolio company wants to buy) and '## Data sources' in the notes. Add each one with the date, only after the user says yes. If the user rules something out or opens a new country, ask whether it applies to that search or the whole firm. If it is the whole firm, save it in 'exclusions' or the bands, not only in the notes. If a learning contradicts the mandate, ask whether to change it.

'create_mandate' leaves alone any field you don't pass, but replaces 'notes' whole, so read them first and pass back every other note unchanged.
