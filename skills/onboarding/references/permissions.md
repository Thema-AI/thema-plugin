# Thema permissions check

A Thema tool that is switched off doesn't appear in your tool list. Before the first task, search for every tool under the server name "Thema" and see what is missing:

**Required**
- **Mandate:** get_mandate, create_mandate
- **Companies and categories:** find_company, companies, keyword_search_companies, semantic_search_companies, find_categories, search_categories, similar_categories, sectors, subsectors
- **Markets:** create_market, get_market, list_markets, market_companies, market_segments, market_segment_companies, segment_companies, replace_segment_types
- **Shortlists:** create_shortlist, get_shortlist, list_shortlists, add_shortlist_items, add_shortlist_column, update_shortlist, update_shortlist_rows, remove_shortlist_items

**Needed by the workflows**
- **Competitors and comparables:** competitors, public_comparables, transaction_comparables, funding_comparables
- **Owners and investors:** ownership, company_investors, find_investor, investor_portfolio, investor_deals, holdings, market_ownership, market_investors, market_holdings
- **Deals and funding:** acquisitions, exits, ipos, funding, filings
- **Financials:** financials, field_coverage
- **Market statistics:** market_distribution, acquisition_distribution, exit_distribution, funding_distribution, financials_distribution
- **Company links:** company_links

**Optional: mention these and carry on**
- **Charts and visual tables:** create_chart, visualize_categories, visualize_companies, visualize_exits, visualize_funding_rounds, visualize_investors, visualize_market
- **Deleting:** delete_market, delete_shortlist

If anything required or needed is off, tell the user in plain words what it stops, without tool names. Ask them to open Thema in their connector settings, switch its tools on and set all except the delete tools to "Always allow", because scheduled runs stop at every approval prompt. If everything is on but an approval prompt still appears, give the same advice in one line. Offer "I've turned them on" (recommended), then check again, or "Carry on without them", then list what's off in step 5.

Check the data sources chosen in step 3 the same way, and call any without search or read tools "not usable".
