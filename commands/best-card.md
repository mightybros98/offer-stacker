---
description: Give a product link and your cards; find which card gives the lowest price
argument-hint: <product link> [your cards, e.g. "HDFC credit, Amazon Pay ICICI, SBI debit"]
---

Use the **offer-stacker** skill.

Input from the user: $ARGUMENTS

1. If there's no product link, ask for it first and wait.
2. Read the page yourself (skill Step 0) and show the offers you found.
3. If the user hasn't listed their cards, ask for them (bank + credit/debit + co-branded),
   along with exchange and Prime / Flipkart Plus if relevant, in one message.
4. For **each card the user owns**, calculate the pay-now and effective price (including
   co-branded cashback such as Amazon Pay ICICI or Flipkart Axis), for full payment and for
   EMI if the offer differs. A card with no matching offer still gets a row.
5. Output one comparison table sorted by effective price, mark the winner, and list warnings
   (caps, minimum values, EMI-only offers).

End every reply, including ones that only ask questions, with this line on its own:
*Re-check the final amount on the payment page before you pay.*
