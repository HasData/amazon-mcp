---
description: What one Amazon listing looks like to a buyer, who sells it, and how it sits among its competitors
---

Audit a single Amazon product and tell me what a buyer sees.

Ask me for the ASIN and the marketplace if I have not given them. Default to `www.amazon.com` only after saying so.

Then:

1. Call `hasdata_amazon_product_getProductDetails` for the ASIN. Report title, brand, current price and any discount, rating, review count, availability and who holds the buy box.
2. Read `otherOfferQuantity` from that same response and say how many other sellers offer the item. Leave `otherSellers` off unless I ask for the offers themselves, because it raises the call from 10 credits to 15.
3. Take the seller ID from `sellerUrl` and call `hasdata_amazon_seller_getSellerDetails` on the same marketplace. Report the business name, then set the lifetime rating against the one-month rating, each with its vote count. If the response carries no `sellerUrl`, skip this step and say so.
4. Call `hasdata_amazon_search_getSearchResults` with the product's main keyword on the same marketplace. Say where this ASIN sits in the results, if it appears, and how its price and rating compare with the listings around it.
5. Close with the gap: what the listing promises, and what the price, the seller's record and the competing results say about it.

If the price is missing from the payload, say the listing carries no price rather than inventing one. If a call comes back empty, report that instead of filling the space.
