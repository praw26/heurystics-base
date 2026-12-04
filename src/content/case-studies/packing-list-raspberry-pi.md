---
title: "A live packing list for Shopify orders, on a Raspberry Pi"
summary: "Every unfulfilled order becomes one pick-and-pack screen: what to pull from the shelf, what box to use, and a tick when it's packed. It syncs from Shopify every 30 seconds."
status: production
statusLabel: "In daily use at Silk Route"
category: "Fulfilment automation"
order: 2
stack:
  - "Raspberry Pi"
  - "Shopify Admin API"
  - "Small web app"
stats:
  - label: "Sync"
    value: "Every 30 s"
  - label: "Customer data shown"
    value: "None"
  - label: "Hardware"
    value: "Raspberry Pi"
publishDate: 2026-12-03
tags: ["shopify", "fulfilment", "raspberry-pi", "automation"]
---

## The problem

Shopify's order list is built for accounting, not for packing. Around Christmas, with bundles and several flavours per order, packing meant re-reading each order, counting packets in your head, and guessing the box size.

## What it does

<div class="pl-demo" role="img" aria-label="Example of the packing list screen with three sample orders">
  <div class="pl-head"><strong>Packing list</strong><span>5 unfulfilled orders · 5 left to pack · refreshes every 30 s</span></div>
  <div class="pl-total"><b>Still to pick</b> <span><i>4</i> Masala</span> <span><i>6</i> Cardamom</span> <span><i>3</i> Ginger</span> <span><i>6</i> Saffron</span> <span><i>1</i> Christmas Selection</span></div>
  <div class="pl-legend">Box size: <u class="b1"></u> 1–2 packets <u class="b2"></u> 3–6 packets <u class="b3"></u> 7+ packets or Christmas Selection</div>
  <div class="pl-row b3"><span class="pl-no">#1842</span><span class="pl-ordered">1× Experience Bundle, 1× Christmas Selection</span><span class="pl-pack"><em>1 Masala</em><em>1 Cardamom</em><em>1 Ginger</em><em class="dash">1 Christmas Selection</em></span><span class="pl-tick"></span></div>
  <div class="pl-row b2"><span class="pl-no">#1843</span><span class="pl-ordered">1× Christmas Luxury Bundle</span><span class="pl-pack"><em>1 Cardamom</em><em>2 Saffron</em></span><span class="pl-tick"></span></div>
  <div class="pl-row b2"><span class="pl-no">#1844</span><span class="pl-ordered">1× Cardamom Chai, 1× Experience Bundle, 1× Masala Chai, 1× Ginger Chai</span><span class="pl-pack"><em>2 Masala</em><em>2 Cardamom</em><em>2 Ginger</em></span><span class="pl-tick"></span></div>
</div>

- **Bundles are unpacked into individual packets.** "1× Christmas Luxury Bundle" becomes "1 Cardamom, 2 Saffron", so nobody has to remember what is in a bundle.
- **A running "still to pick" total.** It sums the packets across all open orders, so the shelf can be picked in one trip.
- **Box size is colour-coded** by packet count, with special items such as the Christmas Selection flagged.
- **Tick when packed.** The screen shows what is left to pack.
- **Syncs from Shopify.** It refreshes every 30 seconds, or on demand with the "Sync from Shopify" button.
- **No customer names on screen.** The packing station only needs order numbers and items.

## How it's built

A small web app that reads unfulfilled orders from the Shopify Admin API and expands bundles into their contents. It runs on a Raspberry Pi at the packing station and is opened in a browser on any screen nearby. The hardware costs very little, and it stays on without a laptop.

## Why it matters

The aim is fewer packing mistakes and a faster peak season with the same hands. I haven't yet measured time per order, so I'm not claiming a number. The next step is timing a batch of packed orders with and without the screen.

## What this looks like for other stores

Any store with bundles, variants or a physical packing step can have the same thing: a screen shaped around how packing actually works, built on the Shopify API.
