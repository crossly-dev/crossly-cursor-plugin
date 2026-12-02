---
name: crosspost-listing
description: Crosspost an existing Crossly listing to more marketplaces, checking each marketplace's required fields first
---

# Crosspost a listing

1. Find the listing: `list_listings` (search by title or SKU) or `get_listing` if the user gave an id.
2. Show the title, price, quantity and the marketplaces it is already live on.
3. Ask which marketplaces to add. Only offer marketplaces the store has connected.
4. Check for missing required fields (category, size, condition, brand). Fill gaps with `listing_magic_fill` only if the
   user agrees, then `update_listing`.
5. Confirm, then call `crosspost_listing`. For many listings, use `bulk_crosspost_listings` and poll
   `bulk_check_listing_status`.
6. Report each marketplace's result. A failed marketplace keeps its error message; offer to fix and retry it.
