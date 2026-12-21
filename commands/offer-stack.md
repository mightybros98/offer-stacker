---
description: Give a product link and get the real final price after stacking all its offers
argument-hint: <product link> [your cards] [exchange device]
---

Use the **offer-stacker** skill.

Input from the user: $ARGUMENTS

1. If there's no product link in the input, ask: "Please share the product link (Amazon /
   Flipkart / Meesho / other)." and wait.
2. Read the page yourself (skill Step 0): browser tab first, then a single server fetch, then
   ask for a paste/screenshot only if both fail.
3. Show what you found: product + variant, price / MRP, all offers (cap, minimum, card type),
   exchange, EMI, fees, seller.
4. Ask in one message only what's still missing: cards owned, exchange (model + condition)
   or not, full payment or EMI, Prime / Flipkart Plus.
5. Calculate with the skill's calculation order and output format: step table, pay-now
   price, effective price after cashback, savings, comparison of options, warnings.

End every reply, including ones that only ask questions, with this line on its own:
*Re-check the final amount on the payment page before you pay.*
