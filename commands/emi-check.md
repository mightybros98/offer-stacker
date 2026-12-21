---
description: Give a product link and check if its "no-cost EMI" is really free
argument-hint: <product link> [tenure in months] [bank]
---

Use the **offer-stacker** skill, sections Step 0 and "No-cost EMI".

Input from the user: $ARGUMENTS

1. If there's no product link, ask for it first and wait.
2. Read the page yourself (skill Step 0) and list the EMI / no-cost EMI options shown.
3. Ask only for what's missing: tenure, bank/card, and if known the bank's interest rate and
   processing fee. If the rate is unknown, estimate at 15–16% p.a. and label it an estimate.
4. Using the skill's formula (A = what the EMIs add up to, the "Pay ₹X" figure, not
   necessarily the listed price; interest is on A minus the upfront discount), show: EMI
   amount, interest the platform waives, 18% GST on interest, processing fee + GST,
   **true total cost**, and the **true extra cost** over A.
5. Compare with paying in full using the best full-swipe bank offer on the same card (if one
   exists on the page) and say which is cheaper.

End every reply, including ones that only ask questions, with this line on its own:
*Re-check the final amount on the payment page before you pay.*
