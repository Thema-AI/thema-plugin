# Lenses

The main lens ranks the segments. A secondary lens isn't scored: it adds a column and a flag (for example, Consolidation ranks and AI durability flags the exposed segments). Metrics come from 'market_segments' unless another tool is named.

| Lens | Use it for | Metrics |
|---|---|---|
| **Consolidation** | Buy-and-build and platform themes | **Fragmentation:** top-5 share, number and share of independents.<br>**Progress:** absorption rate (3y, 5y), consolidators, consolidators' share of headcount, add-ons (3y).<br>**Margins:** listed peers only ('public_comparables'). |
| **Growth** | Breakout and emerging markets | **Formation:** founded (1y, 3y) and their share.<br>**Momentum:** headcount growth, median company growth, private funding and its growth.<br>**Revenue growth:** listed peers only. |
| **Deal activity** | Where buyers are active and what they pay | **Volume:** deals (1y, 3y, 5y), disclosed value, median deal size.<br>**Buyers:** top-3 acquirers' share, sponsor against strategic, add-ons (1y).<br>**Pricing:** M&A comparables ('transaction_comparables'), EV/EBITDA and EV/revenue, median and range, sponsor against strategic.<br>**Check:** exits ('exits'). |
| **Quality** | Durable, well-priced businesses | **Listed peers:** margin and growth ('public_comparables').<br>**What buyers pay:** M&A EV/EBITDA.<br>**Champions:** companies that are independent, established, well funded, growing headcount and already acquiring. |
| **AI disruption** | Where young companies are winning | **Entrant pull:** young companies' share of funding (3y) and of net hiring.<br>**Formation:** founded (1y, 3y) and their share.<br>**Leader strain:** headcount growth of the ten largest private companies.<br>**Listed strain:** listed peers' revenue and headcount growth. |
| **AI durability** | Where the leaders hold on | **Leader strength:** the ten largest private companies' share of net hiring, and their headcount growth.<br>**Low entrant pull:** young companies' share of funding, and founding counts (low is good).<br>**Leaders absorbing entrants:** their acquisitions of young companies.<br>**Listed resilience:** listed peers' revenue growth, and EV/revenue against comparable segments. |

**AI lenses**

- "Young" means founded in the last five years. It is used as a guide to AI-native companies.
- Work out the young-versus-leader splits from the segment's companies ('market_segment_companies').
- Add a short "AI view (judgement)": is AI the cause? For durability, what protects the segment (regulation, proprietary data, systems of record, physical assets)?
- Judgement is used nowhere else.

**Mandate fit only**

- No lens ranks the segments: they are scored on fit to brief, mandate fit, depth and availability, out of 20 (see Scorecard in SKILL.md).
- Metrics in the table: companies in the mandate's size band, independents, companies held by a sponsor for four or more years, and carve-out candidates.
- Count companies in the band only after triage has removed the ones that don't belong, such as services firms in a software segment.
