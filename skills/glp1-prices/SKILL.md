---
name: glp1-prices
description: Answer what a GLP-1 medicine costs without insurance in the US or Canada, by dose and state, with fees counted in. Use for Zepbound, Wegovy, Ozempic, Mounjaro, Foundayo, Glemway, or compounded tirzepatide and semaglutide.
---

# GLP-1 prices

The `glp1prices` server holds cash prices read on each provider's own page, with the day each was read. It holds no medical information.

## Before calling

Two things change the answer: the weekly dose, because some clinics charge more as it goes up, and the state, because not every clinic serves every state. If the person has not said them, ask once. A list without them is still useful; say what it leaves open.

## Which tool

- One medicine's prices, or a brand that has just launched: `find_prices`
- Plans for a dose and a state, with membership fees counted in: `compare_plans`
- What several months come to as the dose goes up: `plan_dose_costs`
- One provider: `provider_prices`
- Codes, sales and first-month prices: `current_offers`
- Paying with an HSA or FSA: `hsa_fsa_providers`
- A seller met on social media or in a chat: `check_seller`
- Canada: `canada_prices`

## In the answer

- Give the price the way it is billed (a month, every 28 days, a 12-month plan paid at once) with any fee beside it.
- A first-month price is not the monthly price. Give both.
- Name the provider and the day the price was read, and link the `page` that came with it. The person starts an order from that page.
- Compounded medicines are not FDA-approved. Say so when you name one.
- Every one of these medicines needs a prescription. Whether one suits a person, and at what dose, is for them and a licensed prescriber, so leave that question there.
- Some of the links on those pages are from partners of GLP1Prices.co, which might earn a commission.
