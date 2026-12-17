---
name: order-materials
description: "Finds materials in TXM Shop and the supplier price files, puts them in the basket for a project and prepares the order for the user's approval. Use when someone says \"order\", \"we need 20 sheets of plasterboard\", \"order the same as last time\", \"add to the shopping list\" or asks for the best price on an item."
---

# Order materials

1. Find the project (`laes__projekter`) if the user named one; ask only if two match.
2. Find each item: `laes__find-vare` (name, item number or EAN) and, for price questions, `laes__bedste-koeb`.
   Show the match (name, supplier, unit, price) before adding anything when it is not obvious.
3. Add to the basket or a list with `txm_shop` (`shop.laeg-i-kurv`, `shop.liste-linje`; `shop.bestil-igen` for
   "the same as last time"). These run at once and can be undone in TXM.
4. Placing the order is a proposal: `txm_shop_proposals` (`shop.bestil`). The user approves it in TXM; tell them it
   is waiting there and nothing has been sent to the supplier.

Keep quantities and units exactly as the user said; if a unit differs (pack vs piece), say so.
