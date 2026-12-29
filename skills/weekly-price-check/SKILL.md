---
name: weekly-price-check
description: Check once a week whether a GLP-1 medicine got cheaper at someone's dose in their state, and tell them only when something changed. Use when a person wants to be told about price drops, a new code, or a launch.
---

# Weekly GLP-1 price check

For someone who pays for a GLP-1 medicine themselves and wants to hear when a better price appears.

## Set it up

Ask for the medicine, the weekly dose, the state, and what they pay now (all in, per month). Save them with the task. Prices change at most once a day, so once a week is enough; Monday morning works well.

## Each run

1. `compare_plans` with the medicine, dose and state (brands other than Zepbound and Wegovy: `find_prices`).
2. `current_offers` for a compounded medicine.
3. Compare with last week's saved lowest price and with what they pay now.

## What to report

- Something changed: the provider, the new price and how it is billed, last week's price, any fee or plan length, the day it was read, and the link that came with it.
- Nothing changed: one line, or nothing if they asked for silence.
- A price on a longer plan is not a drop from a monthly one. Say which plan it is.
- Compounded medicines are not FDA-approved, and changing provider, medicine or dose needs a prescriber.
