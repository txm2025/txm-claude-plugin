---
name: property-check
description: "Checks a Danish property before a job or a bid with TXM Atlas: address and parcel, BBR (buildings, areas, year, materials), what the local plan and building rights allow, and recent trades in the area, with the parcel on a map. Use when someone gives an address and asks \"what can we build here\", \"look up the BBR\", \"what does the local plan say\", \"show the parcel\" or \"what do houses sell for here\". Requires TXM Atlas."
---

# Property check

1. `atlas__search_address`: let the user pick the address in the picker when there is more than one candidate. Note
   the BFE number.
2. `atlas__get_property_overview` (BBR, parcel, valuation) and `atlas__show_on_map` for the parcel map.
3. Planning: `atlas__get_byggeret` (building rights: coverage, floor-area ratio, height) and `atlas__query_lokalplan`
   for the local plan text on the user's question; `atlas__get_development_constraints` for protections and limits.
4. Market, if asked: `atlas__get_comparable_trades` / `atlas__get_market_stats`.

Answer with numbers and the source (BBR, plan number and section). Building rights are guidance: say that the
municipality decides. If the user has no Atlas tools, say that the property tools need TXM Atlas.
