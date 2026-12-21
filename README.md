# Offer Stacker

A Claude plugin for Indian online shoppers. Paste a product link and it works out what you
will **actually pay** after stacking coupons, exchange, bank card offers, no-cost EMI and
cashback, and which combination is best.

Works with Amazon.in, Flipkart, Meesho, Croma, Reliance Digital and brand stores.

## Commands

| Command | What it does |
|---|---|
| `/offer-stacker:offer-stack <link> [cards] [exchange]` | Real pay-now and effective price, step by step |
| `/offer-stacker:best-card <link> <your cards>` | Compares every card you own and picks the cheapest |
| `/offer-stacker:emi-check <link or price> [months]` | Shows the hidden GST and fees in "no-cost" EMI |

Commands from an installed plugin start with the plugin's name, so type `/offer-stacker:offer-stack`, not
`/offer-stack`.

You can also just ask: *"What will I really pay for this? <link> I have an HDFC credit card."*

### Example

```
/offer-stacker:offer-stack https://www.flipkart.com/... HDFC credit card, exchanging old phone worth ₹3,000
```

| Step | Amount | Running total |
|---|---|---|
| Selling price | | ₹17,999 |
| Coupon | −₹500 | ₹17,499 |
| Exchange | −₹3,000 | ₹14,499 |
| HDFC 10% (cap ₹1,500) | −₹1,449 | ₹13,050 |

**Pay-now price: ₹13,050**

## How it gets prices

You give a product link; the plugin opens that one page and reads the price, all offers,
seller, rating and key specs itself:

1. **Your Chrome tab** (with the Claude in Chrome extension) — most accurate: the full page,
   with offers for your login and pincode.
2. **A single server fetch** if Chrome isn't available — often blocked, may miss bank offers.
3. If both fail, it asks you to paste the "View all offers" section or attach a screenshot.

It only reads the page you linked: no crawling, no getting around blocks or CAPTCHAs. It
never clicks Buy / Add to Cart and never asks for passwords, OTPs or card details. Logging in
is optional and done by you. It never makes up offers.

## Install

This repo is its own plugin marketplace. In Claude Code:

```
/plugin marketplace add mightybros98/offer-stacker
/plugin install offer-stacker@offer-stacker
```

For local testing: `claude --plugin-dir ./offer-stacker`

## Disclaimer

Results are estimates based on the offers shown. Banks and platforms decide final
eligibility and amounts. Always check the final amount on the payment page before you pay.
