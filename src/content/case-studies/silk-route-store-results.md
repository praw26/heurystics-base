---
title: "Silk Route: tuning a Shopify store for its first Christmas peak"
summary: "Bundles, shipping, a sign-up offer, cart fixes and session replays on a small Swedish D2C store. Orders went from 13 in September to 195 in November; conversion from 1.4% to 5.2%."
status: production
statusLabel: "Live store, real numbers"
category: "Store optimisation"
order: 1
stack:
  - "Shopify (Basic)"
  - "Shopify Markets (sv, en, de, pl)"
  - "Shopify Email and automations"
  - "Propel Replays"
  - "EA Sticky Cart"
  - "Claude"
stats:
  - label: "Orders, Sep to Nov"
    value: "13 to 195"
  - label: "Conversion, Sep to Nov"
    value: "1.4% to 5.2%"
  - label: "Bundles, share of net product sales"
    value: "~42%"
publishDate: 2026-12-03
tags: ["shopify", "conversion", "bundles", "email", "e-commerce"]
---

## The situation

Silk Route sells premium instant chai in Sweden, with customers in Germany, Poland and elsewhere. Through the first half of 2026 the store got roughly 3,000 visits a month and converted at 0.2 to 0.5%. Christmas was the first real peak, and the plan was to use it to fix what held the store back instead of only buying more traffic.

## What changed, and why

- **Bundles.** An Experience Bundle (three flavours), a Christmas Luxury Bundle and a Christmas Selection gave customers a ready answer to "what should I buy?". Bundles averaged 235 to 273 kr per unit, against about 90 to 113 kr for a single pack, and they now make up about 42% of net product sales.
- **A sale tag on bundles.** The tag shows the saving on the product card, where the buying decision is made.
- **Shipping.** Shipping is shown as "from 29 kr" before checkout. Free shipping starts at 499 kr, and the announcement bar and cart meter say so in every language. Hidden shipping costs are one of the most common reasons carts get abandoned.
- **A sign-up offer with a minimum order.** The pop-up trades a discount for an email address. A 150 kr minimum, added on 22 November, keeps the discount from eating margin on tiny orders. The goal is a list to market to, not just a discount.
- **Abandoned-checkout and welcome emails.** Both are set up in Shopify automations and customised. The abandoned-checkout email is being split by customer language, since about 95% of customers are Swedish.
- **Session replays (Propel).** Replays showed where visitors got stuck: only 16% of homepage visitors viewed a product, and sessions with JavaScript errors (about 10% of all sessions) reached checkout at 1.8% against 4.9% for clean sessions.
- **Cart fixes.** The free-shipping meter and the shipping-cost display in the sticky cart were corrected.
- **Markets and languages.** Swedish, English, German and Polish, with Markets set up per country and a direct currency conversion for Germany.

## What the numbers show

| Metric | Sep 2026 | Oct 2026 | Nov 2026 |
|---|---|---|---|
| Orders | 13 | 43 | 195 |
| Sessions | 552 | 1,443 | 3,272 |
| Conversion rate | 1.4% | 1.8% | 5.2% |
| New customers | 7 | 20 | 172 |
| Average order value | 220 kr | 309 kr | 272 kr |

December 1 to 3 added another 71 orders at a 6.7% conversion rate. Fulfilment held up under the load, with a median of under a day from order to fulfilled.

Since 1 November, search traffic converted at 8.2% and social at 5.8%, both well above the 0.2 to 0.5% seen in the first half of the year. Over October to early December, 174 orders used the sign-up code, which cost about 8,600 kr in discounts against about 50,500 kr of sales on those orders.

## The honest note on attribution

This is a store-wide result, not a controlled test. November also had Christmas demand and paid social campaigns, and many changes went live in the same weeks, so I can't credit any single fix with a precise share. What I can show is the direction and size of the change, and which changes are the ones every Shopify store should make first. The next step is to run the remaining changes as proper before/after tests.

## What I'd do for your store

Start with a short audit: replays, funnel numbers, shipping, bundles, and your email flows. Fix the biggest leaks first, then measure each change.
