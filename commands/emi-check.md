---
description: Give a product link and check if its "no-cost EMI" is really free
argument-hint: <product link> [tenure in months] [bank]
---

Use the **offer-stacker** skill, sections Step 0, "No-cost EMI" and "Output format".

Input from the user: $ARGUMENTS

1. If there's no product link, pasted offers or screenshot, reply with the skill's
   **Template A** and wait.
2. Read the page yourself (skill Step 0) and find the EMI / no-cost EMI options shown.
3. If the bank/card or the tenure is still unknown, reply with **Template B** and wait. Also
   ask for the bank's interest rate and processing fee there, if known. An unknown rate or
   fee alone is not a reason to ask: use the estimates in Template E.
4. Otherwise calculate with the skill's formula (A = what the EMIs add up to, the "Pay ₹X"
   figure, not necessarily the listed price; interest is on A minus the upfront discount).
   Compare with paying in full using the best full-payment bank offer on the same card, and
   reply with **Template E**.

End every reply, including ones that only ask questions, with this line on its own:
*Re-check the final amount on the payment page before you pay.*
