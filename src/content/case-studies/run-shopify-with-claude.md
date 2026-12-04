---
title: "Running a Shopify store by talking to Claude"
summary: "A custom Shopify app and a Claude connector let me create products, set discounts, add languages, rearrange Markets and rewrite policies in plain English, on a live store."
status: production
statusLabel: "In daily use on silkroute.se"
category: "AI + Shopify operations"
order: 3
stack:
  - "Custom Shopify app (Kadak)"
  - "Shopify Admin API"
  - "Claude (connector)"
  - "Notion knowledge base"
stats:
  - label: "Interface"
    value: "Plain English"
  - label: "Languages managed"
    value: "4"
  - label: "Access"
    value: "Scoped app"
publishDate: 2026-12-03
tags: ["shopify", "claude", "ai-agent", "operations"]
---

## The problem

A Shopify store needs dozens of small edits: a new product, a discount code, a translation fix, a change to the shipping policy when the shipping countries change. Each one is a few minutes in the admin, and each is easy to do inconsistently. On a four-language store the copy and the settings drift apart over time.

## What I built

- **A custom Shopify app (Kadak)** that gives an AI assistant authenticated, scoped access to the store through the Admin API, instead of sharing a staff login.
- **A Claude connector** on top of it, so the work happens in conversation.

## What it does in practice

- **Products and discounts.** Create or update products, set up discount codes and add minimum-order rules.
- **Languages.** Add or correct translations directly, including keeping product and flavour names consistent across Swedish, English, German and Polish.
- **Markets.** Rearrange countries, languages and currencies without clicking through every setting.
- **Policies.** Update the shipping policy and keep it in line with the countries and rates the store really ships to.
- **A knowledge base behind it.** Brand rules, such as which words are never translated, live in Notion, so the assistant follows the same rules every time.

## Guardrails

The app only has the permissions it needs. Edits to live content are reviewed before they go out, and anything that touches theme layout is done on a duplicate theme and published by a person.

## What this looks like for other stores

Most small stores don't need a new platform. They need the repetitive admin work to stop eating the owner's week. This setup can be built on a store of any size, with the permissions scoped to the jobs you want to hand over.
