---
name: crossly-today
description: Today's Crossly sales, orders to ship, open offers and anything that needs a decision (read-only)
---

Use the Crossly tools to give a short status for today. Call `get_analytics_today` for the checklist, `get_analytics_summary`
with `days` 1 (and my time zone as `tz`) for today's sales, `list_delist_outcomes` with status `failed` for sold items
still live elsewhere, `get_listing_issues` for listings that need attention, and `list_crossly_offers` with status
`pending` for open offers. Totals first, then a list of what needs a decision. Do not change anything.
