---
description: Give a product link and get the real final price after stacking all its offers
argument-hint: <product link> [your cards] [exchange device]
---

Use the **offer-stacker** skill.

Input from the user: $ARGUMENTS

1. If there's no product link, pasted offers or screenshot in the input, reply with the
   skill's **Template A** and wait.
2. Read the page yourself (skill Step 0): browser tab first, then a single server fetch, then
   ask for a paste/screenshot only if both fail.
3. If anything needed is still missing, reply with **Template B** (what you found + the
   questions) and wait.
4. Otherwise calculate with the skill's calculation order and reply with **Template C**.

End every reply, including ones that only ask questions, with this line on its own:
*Re-check the final amount on the payment page before you pay.*
