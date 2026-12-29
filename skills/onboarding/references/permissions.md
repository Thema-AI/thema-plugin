# Thema permissions check

A Thema tool the user has switched off in their connector settings does not appear in Claude's tool list at all, and a workflow that needs it fails halfway. Check before the first task, not during it.

## How to check

1. Load the full Thema tool list. If tools are deferred, search for them by the server name ("Thema"), so every Thema tool comes back in one search.
2. Compare what you found with the groups below. A tool listed here and missing from Claude's tools is switched off.
3. Report by **capability**, not by tool name: the user sees "Saving shortlists is switched off", never `add_shortlist_items`.

Tools that are on but set to ask for approval each time do appear. You can't tell them apart in advance. If an approval prompt comes up during onboarding, say in one line that setting Thema's read-only tools to "Always allow" reduces these prompts, and that scheduled or unattended runs stop at every prompt.

## Capabilities and the tools each needs

**Required: onboarding can't finish without these.**

| Capability | Tools |
|---|---|
| Read and save the mandate | get_mandate, create_mandate |
| Find companies and categories | find_company, companies, keyword_search_companies, semantic_search_companies, find_categories, search_categories, similar_categories, sectors, subsectors |
| Build and read markets | create_market, get_market, list_markets, market_companies, market_segments, market_segment_companies, segment_companies, replace_segment_types |
| Save and update shortlists | create_shortlist, get_shortlist, list_shortlists, add_shortlist_items, add_shortlist_column, update_shortlist, update_shortlist_rows, remove_shortlist_items |

**Needed by the workflows: say which workflows lose what if these are off.**

| Capability | Tools | Used by |
|---|---|---|
| Competitors and comparables | competitors, public_comparables, transaction_comparables, funding_comparables | Assess a company, Find add-ons |
| Owners and investors | ownership, company_investors, find_investor, investor_portfolio, investor_deals, holdings, market_ownership, market_investors, market_holdings | all four |
| Deals, funding and exits | acquisitions, exits, ipos, funding, filings | all four |
| Financials | financials, field_coverage | all four |
| Market statistics | market_distribution, acquisition_distribution, exit_distribution, funding_distribution, financials_distribution | Screen segments, Find targets |
| Company links | company_links | Assess a company |

**Optional: note it, don't hold onboarding for it.**

| Capability | Tools |
|---|---|
| Charts and visual tables | create_chart, visualize_categories, visualize_companies, visualize_exits, visualize_funding_rounds, visualize_investors, visualize_market |
| Delete markets and shortlists | delete_market, delete_shortlist |

## What to tell the user

When anything **required** or **needed** is off, say what is off in plain words and what it stops, then how to fix it:

> Some of Thema's permissions are switched off, so I can't [save shortlists / build markets / …]. Open your connector settings, select Thema, and turn its tools on. You can set the read-only ones to "Always allow" to avoid repeat prompts. Tell me when that's done and I'll check again.

Ask with the question tool: "I've turned them on" (recommended) / "Carry on without them". On "turned them on", search the Thema tools again and repeat the check. On "carry on", record what's off for the set-up check in step 5 and continue.

Apply the same check to each data source the user picks in step 3: a connector that's connected but has its search or read tools switched off counts as **not usable**, and the set-up check names it.
