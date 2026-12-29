# Mandate format

Write every mandate in this structure. 'create_mandate' takes each part as its own field, not one 'mandate' object: the six texts 'firmAndThesis', 'sectorsAndThemes', 'dealTerms', 'situations', 'businessQuality' and 'exclusions', plus 'countryCodes', 'continents', 'minNumEmployees', 'maxNumEmployees', 'minFoundedYear', 'maxFoundedYear' and 'notes'. 'get_mandate' returns the same fields with underscores ('firm_and_thesis'), the names used below. If the tool's own field names differ from these, follow the tool. Fields you leave out stay as they were; to clear a text, pass it as an empty string. Thema scores companies against the six texts, so they hold only the firm's profile and criteria: leave out a line the sources don't settle, and leave a text empty rather than writing that it is unknown. Everything else (sources, how a band was worked out, Thema lookups, holdings, gaps) goes in the notes. When updating a mandate saved before this rule, rewrite every text that has "not set" or unknown lines, band working, a Thema investor record or named holdings: move them to the notes and save the cleaned text.

**Hard limits.** The bands (countries, headcount, founded year) and the total raised, funding stage and market cap lines in deal terms are hard limits: every Thema journey rules out a company that breaks one, whatever Thema's mandate filter says. So every band has both a floor and a cap ("20 to 200 staff", never "under 200" or "200+"), except founded year for a buyout firm or family office, which needs only a latest year, and each investor type fills the limits that define its stage:

| Investor type | Hard limits to set |
|---|---|
| Venture capital | Headcount, founded year, total raised, funding stage |
| Growth equity | Headcount, total raised, funding stage; revenue where disclosed |
| Buyout | Headcount for platforms; founded year (latest year only, such as founded 2021 or earlier) |
| Credit | Headcount; revenue or EBITDA where disclosed |
| Family office | Headcount; founded year where the family backs established businesses (latest year only) |
| Hedge fund and public markets | Market cap; listed only |
| Corporate development | Headcount of targets |
| Adviser's client | Whatever the client's brief sets, with a floor and a cap |

A limit the sources and the user don't settle stays unset, and journeys don't apply it; but headcount (or market cap for public markets) must always be set, with both ends. Founded is a calendar year, so turn an age ("0 to 5 years old") into years ("founded 2021 to 2026"), and keep the age in deal terms with the date it was set. The age is the rule: journeys work the years out from it again when the year changes.

```
Bands (structured fields)
- country_codes: [Thema's three-letter country codes, such as GBR, USA, DEU]
- continents: [whole continents, such as Europe, instead of listing every country in them; a company in either list counts]
- min_num_employees / max_num_employees: [floor and cap]
- min_founded_year / max_founded_year: [calendar years, or unset]

firm_and_thesis
- Investor type: [buyout, growth equity, venture capital, hedge fund and public markets, credit, family office, corporate development, or adviser's client]
[Who the firm is, the strategy and the fund it invests from: two or three sentences. For an adviser: the adviser, the client, and the kind of work (sell-side, buy-side, strategy or diligence).]
Value creation: [the levers it uses, its buy-and-build ambition and its holding period. For public markets: the catalysts it invests around.]

sectors_and_themes
[The sectors and themes it targets, and where it has domain knowledge, in the firm's words.]
- In: [the kinds of business it backs, in plain words; the holdings go in the notes' Portfolio]
- Adjacent: [neighbouring kinds of business the user chose to include; a starting point for searches, not a filter]
- Out: [kinds of business it doesn't back]

deal_terms
[Use the set for the investor type, plus the hard limits that have no band:]
- Total raised: [floor to cap, currency, for example £0 to £5M]
- Funding stage: [for example pre-seed to seed, or Series A to C]
- Market cap: [floor to cap, currency, for public-markets investors]
- Founded age: [the age behind the founded band and the date set, for example 0 to 5 years (set Dec 2026)]
Buyout:
- Equity cheque: [range, currency]
- Enterprise value: [range, currency]
- Revenue: [range, currency, LTM or NTM]
- EBITDA: [range, currency, LTM or NTM]
- Control: [majority, minority or either]
- Platform target size: [range]
- Add-on target size: [range]
- Buy-and-build: [how far cumulative investment could go]
Growth equity:
- Revenue and growth: [for example ARR $10M to $50M, growing 30%+]
- Round size: [range, currency]
- Stake: [minority or majority]
- Profitability: [for example near break-even]
Venture capital:
- Cheque size: [initial cheque, range, currency]
- Target ownership: [for example 10% to 20%]
- Lead or follow: [lead, co-lead or follow]
- Follow-on reserves: [for example 1:1 reserves for later rounds]
Credit:
- Loan size: [range, currency]
- Instrument: [for example senior, unitranche, second lien, mezzanine]
- Leverage: [for example up to 5x EBITDA]
- Borrowers: [sponsor-backed, non-sponsored or both]
- Tenor: [for example 5 to 7 years]
Family office:
- Cheque size: [range, currency]
- Stake: [minority or majority]
- Holding period: [for example 10 years or more, or permanent]
- Co-investment: [alone, or alongside funds]
Hedge fund and public markets:
- Market cap: [range, currency]
- Liquidity: [minimum average daily traded value]
- Direction: [long, short or both]
- Position size: [range, or share of the fund]
- Holding period: [for example 6 to 24 months]
Corporate development:
- The company: [what it sells, to whom, its size]
- What it would buy and why: [capabilities, customers, geographies]
- Deal size: [range, currency]
- Integration: [standalone or integrated]
Adviser's client:
- The work: [sell-side, buy-side, strategy or diligence]
- What the client wants: [in the client's words]
- Size: [range, currency]
- Timetable: [when the work is due]

situations
[For example founder succession, first institutional round, sale by a smaller sponsor, carve-out; the ownership it buys from, such as founder-owned, family-owned, sponsor-owned 4+ years; and the horizon, such as 12 to 24 months.]

business_quality
[What it looks for: market position, revenue model, unit economics, management.]

exclusions
[What it avoids, and the business types never in scope, for example public bodies, housing associations, charities, listed companies for a private investor.]

notes (markdown, not scored)
## Portfolio
Thema investor record: [the investor's name as Thema holds it, or not found]
- Current: [company (kind of business; year acquired, who it was bought from; "not in Thema" if Thema couldn't find it); for a hedge fund, its current positions; for corporate development or an adviser's client, the company's own acquisitions]
- Exited: [company (kind of business; year, buyer)]

## Platform briefs
- [portfolio company] ([date]): [what it wants to buy, set by the user in an add-on search]

## Learnings
- [date]: [learning]

## Preferences
- Output format: [memo, Excel, deck or PDF]
- Outreach packs: [yes or no]

## Data sources
[The providers the user works with, each marked connected or not connected here.]
- Public company data: [for example FactSet, S&P Capital IQ, Bloomberg, LSEG Workspace, Quartr]
- Private company and investor data: [for example PitchBook, Capital IQ, Orbis, Grata, Gain.pro, SourceScrub, Harmonic, Specter, Inven, Crunchbase, Dealroom, Beauhurst, Grasp, Preqin]
- Expert networks and transcripts: [for example AlphaSense (including Tegus), Third Bridge, GLG, AlphaSights, Guidepoint]
- News and research: [for example Bloomberg News, Financial Times, Mergermarket, Factiva, Gartner, IBISWorld]
- CRM and documents: [for example DealCloud, Affinity, Salesforce, SharePoint, Google Drive]

## Where this came from
[What each section was drawn from, with dates, marking which facts came from the web; how each band and target size was worked out; and what the sources left open, listing only the lines that apply to the investor type.]
```

## Example

```
Bands
- country_codes: GBR, IRL
- min_num_employees / max_num_employees: 80 / 400
- min_founded_year / max_founded_year: unset / 2021

firm_and_thesis
- Investor type: buyout
Example Capital is a UK mid-market buyout investor, investing from Fund III (£600M). It takes majority stakes in founder-owned and family-owned businesses and builds platforms through acquisitions.
Value creation: professionalising management, pricing, and add-on acquisitions. Holds for four to six years.

sectors_and_themes
Business services and software-enabled services, with deep experience in compliance, testing and inspection.
- In: compliance software, testing and inspection services, health and safety consulting
- Adjacent: environmental monitoring services, fire safety inspection
- Out: construction contractors

deal_terms
- Founded age: 5 years or more (set Dec 2026)
- Equity cheque: £20M to £75M
- EBITDA: £3M to £10M LTM
- Control: majority
- Platform target size: EBITDA £3M to £10M
- Add-on target size: 10 to 80 staff, control

situations
First institutional rounds, founder succession and secondary buyouts from smaller sponsors, which it can reach ahead of a wide auction. Buys founder-owned, family-owned and sponsor-owned 4+ years. Expects deals to become actionable within 12 months.

business_quality
Recurring or repeat revenue, a defensible market position and a management team it can back.

exclusions
Turnarounds, capital-intensive models, and any customer above 20% of revenue. Never public bodies, charities or listed companies.

notes
## Portfolio
Thema investor record: Example Capital
- Current: Company A (health and safety consulting; 2023, from its founders), Company B (testing and inspection services; 2022, carved out of a corporate parent), Company C (compliance software; 2024, from a smaller sponsor; not in Thema)
- Exited: Company D (compliance software; 2025, sold to a strategic buyer)

## Platform briefs
- Company A (2026-12-18): add environmental monitoring; add-ons of 10 to 60 staff in the UK and Ireland.

## Learnings
- 2026-12-17: Prefers founder-owned businesses over venture-backed ones.

## Preferences
- Output format: memo
- Outreach packs: yes

## Data sources
- Public company data: not set
- Private company and investor data: PitchBook (connected)
- Expert networks and transcripts: Third Bridge (not connected)
- News and research: Mergermarket (not connected)
- CRM and documents: DealCloud (not connected), SharePoint (connected)

## Where this came from
- Firm and thesis: Fund III LP presentation (Sept 2026), Example Capital website (read 17 Dec 2026)
- Sectors and themes: Fund III LP presentation, Thema categories of the holdings
- Deal terms: Fund III LP presentation, Thema headcount of the holdings. Bands: platforms from EBITDA £3M to £10M, based on 46 compliance and inspection companies that disclose both; every platform was at least 7 years old when bought. Add-ons: 10 to 80 staff when bought, from 9 add-ons by Company A and Company B. Open: enterprise value, revenue, buy-and-build
- Situations: DealCloud pipeline (2023 to 2026)
- Business quality: Example Capital website
- Exclusions: Fund III LP presentation
```
