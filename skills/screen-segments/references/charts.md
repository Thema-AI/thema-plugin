# Charts

Every journey saves a few charts to the market with 'create_chart', which doesn't show them; they show in the card's Charts tab (see references/data.md, Showing it in chat). This file holds each journey's menu and the rules for all of them. The menus are a starting point, not a script: pick what answers the brief.

## Rules

- **Pick four to seven** from your journey's menu, the ones that answer its question for this brief. For example, "Who is due to raise" only for a venture mandate.
- **Name the market on every chart.** Start the title with the market's short name ("AI security: where new companies are forming"), and say in the subtitle which segments or companies it covers. This applies with one market too. Two charts in a run never share a title. When a reply mentions a chart, it names the market.
- **Enough data or nothing.** Draw a chart only when its data covers at least four rows. Otherwise leave it out without comment.
- **Compare what was saved first.** Chart the shortlist's own companies or segments against each other. Peers and the wider market come after, never instead.
- **Group by the market's labels.** Colour and group by the segment labels set on the market this run (Priority, Watch, Outside mandate; Same product, same customer, New product, same customer; Direct today, Indirect, Future threat; Direct ring, Adjacent ring), never by Thema's core, adjacent and peripheral. A company takes its segment's label. One colour per label on the same chart, never a chart per label; the legend uses the label names.
- **Form.** Ranked horizontal bars by default. A matrix only when two measures explain each other. Stacked bars for this period against the one before. A treemap only to show groups by size. No scatter without labels.
- **Keep it small.** About ten bars at most. When a set is larger, keep the saved items and add a median bar rather than every peer. Label every value; show undisclosed values as labelled rows, never drop them.
- **Words.** Give each chart a plain title, a subtitle saying what the figures cover and what is missing, and a one-line takeaway written from its data. Under five data points, call a range indicative.
- **Ask for a chart.** When the user asks for one, apply the same rules and save it next to the defaults.

## Menus

### Screen segments (rows: the screen's saved segments)
1. How the segments rank on the lens: the main lens measure each segment was scored on, ranked and coloured by tier (for Mandate fit only, companies that fit the mandate). Always include it, and save it first.
2. Where the money went: private funding in the last 3 years.
3. Is funding growing: private funding growth per year over 3 years.
4. How busy are VCs: venture rounds per 100 companies, last 24 months.
5. Already taken: deals in the last 3 years on top of the 2 years before.
6. Hiring growth: 1-year headcount growth.
7. What deals cost: median deal and listed EV/revenue.

### Find targets (rows: the saved targets first)
1. Team size and hiring: staff per target, coloured by 1-year headcount growth (hiring, shrinking, no figure).
2. Money raised by target: total raised, undisclosed rounds labelled.
3. Who is due to raise: months since each target's last round (venture mandates).
4. Biggest rounds: the largest recent rounds in the targets' segments, by stage.
5. Who is buying: acquirers in the targets' segments since the start of last year.
6. Deal comparables: EV/revenue per deal, by comparables group.
7. Listed peers: revenue growth against EBITDA margin when EV is missing for most.

### Find add-ons (rows: the saved add-on targets and Priority segments)
1. Fastest-growing targets: 1-year headcount growth.
2. Segments: money against hiring, a matrix of funding growth and headcount growth.
3. Is buying speeding up: deals in the last 3 years on top of the 2 years before.
4. Most active acquirers: repeat buyers per Priority segment, from deals in the market's own segments.
5. What each add-on brings: targets grouped by their "What it adds" column, sized by staff.

### Assess a company (rows: the company and its saved competitors or comparables)
1. Funding against size: total raised against headcount.
2. M&A against peers: acquisitions each company has made, with the year of the last.
3. Size against growth: headcount against 1-year growth.
4. The field by headcount, grouped by threat layer.
5. Listed comparables: EBITDA margin against EV/revenue, by ring.
6. Deal comparables: EV/revenue per deal with its year, by ring.
