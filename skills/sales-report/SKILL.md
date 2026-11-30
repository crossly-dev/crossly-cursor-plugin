---
name: sales-report
description: Summarize a Crossly store's sales, revenue and best marketplaces for a period
---

# Sales report

1. Ask for the period if the user didn't give one (default: last 30 days).
2. Use `get_analytics_summary` for totals, `get_analytics_by_platform` for the per-marketplace split and
   `get_analytics_timeseries` for the trend. Use `get_analytics_today` for "today".
3. Present: units sold, revenue, net profit when available, average sale price, the top 3 marketplaces, and the best
   and worst days.
4. Keep the numbers in chat. Write a file only if the user asks for one.
