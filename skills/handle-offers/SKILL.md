---
name: handle-offers
description: Review open buyer offers in Crossly and accept, counter or decline them with the seller's approval
---

# Handle offers

1. List open offers with `list_crossly_offers`.
2. For each, show the item, the listed price, the offer, the percentage off and when it expires.
3. Suggest an action per offer (accept, counter at a price, or decline) and say why. Use the seller's floor price if
   they gave one.
4. Wait for the seller to approve each action, then call `respond_to_crossly_offer`.
5. Report what was sent and anything that failed.
