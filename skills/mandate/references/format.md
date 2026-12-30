# Mandate format

'create_mandate' takes each part below as its own field, not as one 'mandate' object. 'get_mandate' returns the same fields with underscores, such as 'firm_and_thesis'. If the tool's own field names differ, follow the tool. Fields you leave out stay as they were. To clear a text, pass an empty string.

Thema scores companies against the six texts, so they hold only the firm's profile and criteria. Leave out anything the sources don't settle, rather than writing that it is unknown. Put sources, workings, holdings and gaps in the notes, and move them there when you update an older mandate that has them in its texts.

## Bands

- **'countryCodes'**: three-letter codes, such as GBR.
- **'continents'**: whole continents, instead of listing every country. A company in either list counts.
- **'minNumEmployees'**, **'maxNumEmployees'**, **'minFoundedYear'** and **'maxFoundedYear'**.

## Texts

- **'firmAndThesis'**: a first line "Investor type: [type]", two or three sentences on the firm, its strategy and its fund (or the adviser, client and kind of work), then how it creates value and how long it holds.
- **'sectorsAndThemes'**: its sectors and themes in the firm's words, then In, Adjacent and Out. Adjacent is a starting point for searches, not a filter.
- **'dealTerms'**: one line for each term below, with ranges and currency.
- **'situations'**: the situations and ownership it buys from, and how soon deals should become actionable.
- **'businessQuality'**: market position, revenue model, unit economics and management.
- **'exclusions'**: what it avoids, and the business types never in scope, such as charities.

## Deal terms

Set the hard limits for the investor type, and leave any that nobody settles unset, except headcount or market cap. Write the founded age with the date it was set, such as "0 to 5 years (set Dec 2026)", because journeys work the years out from it again each year. The other terms guide judgement and are never filters, because most private companies don't disclose these figures.

| Investor type | Hard limits | Other terms |
|---|---|---|
| Buyout | Platform headcount, founded year | Equity cheque, enterprise value, revenue, EBITDA (LTM or NTM), control, platform and add-on target size, buy-and-build |
| Growth equity | Headcount, total raised, funding stage, disclosed revenue | Growth, round size, stake, profitability |
| Venture capital | Headcount, founded year, total raised, funding stage | Cheque size, target ownership, lead or follow, follow-on reserves |
| Credit | Headcount, disclosed revenue or EBITDA | Loan size, instrument, leverage, borrowers (sponsor-backed, non-sponsored or both), tenor |
| Family office | Headcount, founded year if it backs established businesses | Cheque size, stake, holding period, co-investment |
| Hedge fund and public markets | Market cap, listed only | Liquidity (minimum average daily traded value), direction, position size, holding period |
| Corporate development | Target headcount | The company, what it would buy and why, deal size, integration |
| Adviser's client | Whatever the brief sets | The work, what the client wants, size, timetable |

## Notes

Write 'notes' in markdown under these headings, in order:

- **'## Portfolio'**: "Thema investor record: [name, or not found]", then Current and Exited.
- **'## Platform briefs'**: "[portfolio company] ([date]): [what it wants to buy]".
- **'## Learnings'**: "[date]: [learning]".
- **'## Preferences'**: Output format, and Outreach packs (yes or no).
- **'## Data sources'**: each provider, marked connected or not connected, under Public company data, Private company and investor data, Expert networks and transcripts, News and research, and CRM and documents.
- **'## Where this came from'**: the dated sources for each section, and what is still open for that investor type.
