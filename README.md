# GLP1Prices.co plugin

Ask your assistant what a GLP-1 medicine costs without insurance. It looks up today's cash prices, adds the fees, and links the page each price stands on.

Covers Zepbound, Wegovy, Ozempic, Mounjaro, Foundayo, Glemway, and compounded tirzepatide and semaglutide, at US telehealth clinics, pharmacies and the makers' own programs, plus a Canadian list. Every price was read on the provider's own page and carries the day it was read.

## Try

- "What does Zepbound cost without insurance?"
- "Which clinics ship compounded tirzepatide to Texas at 10 mg without a membership fee?"
- "What would six months of compounded semaglutide cost in Ohio, going from 0.25 to 1 mg?"
- "Which clinics take my FSA card?"
- "Every Monday, tell me if tirzepatide at 7.5 mg got cheaper in Florida."
- "Someone on Telegram offered me semaglutide. Can you check the seller?"

## Connect

Server: `https://glp1prices.co/api/mcp/grok` (Streamable HTTP). No account and no key.

- **Grok Bot and Cursor:** add this plugin, or add the server address above.
- **Grok:** Settings, Connect Apps, then "Add a custom connector" at the end of the list. Paste the server address.
- **Claude:** the connectors page, "+ Add", "Add custom connector", with `https://glp1prices.co/api/mcp/claude` and no sign-in.
- **Perplexity:** Plugins, "Add custom", "Add MCP connector", Remote, with `https://glp1prices.co/api/mcp/perplexity` and no authentication.
- **Claude Code:** `/plugin install glp1prices --marketplace founden-bot/glp1prices-plugin`, or only the server: `claude mcp add --transport http glp1prices https://glp1prices.co/api/mcp/claude`
- **OpenClaw:** the skill in [`openclaw/glp1-prices`](openclaw/glp1-prices/SKILL.md), which needs only `curl`.
- **Anything else that takes a remote MCP server:** paste the address, with your assistant's name as the last part.

## Tools

Eight, and all of them only read:

| Tool | Answers |
| --- | --- |
| `find_prices` | Prices of one medicine, lowest first |
| `compare_plans` | Plans for a dose and state, fees counted in |
| `plan_dose_costs` | 3, 6 or 12 months as the dose goes up |
| `provider_prices` | Everything one provider charges |
| `current_offers` | Codes, sales and first-month prices |
| `hsa_fsa_providers` | Who takes HSA or FSA money |
| `check_seller` | What is on record about a seller |
| `canada_prices` | Canadian prices in Canadian dollars |

Inputs, answers, errors and limits: https://glp1prices.co/developers/connector

## Two skills

- `glp1-prices`: which tool answers what, and what belongs beside a price.
- `weekly-price-check`: a scheduled task that reports only when the price at your dose in your state changed.

## Good to know

- For adults. Every medicine here needs a prescription, and nothing here is medical advice. Compounded medicines are not FDA-approved.
- The plugin is free and sells nothing. Some of the links are from our partners. We might earn a commission if you click one.
- What reaches the server is the question: a medicine, and a dose, state or seller where you gave one. It is answered and not kept. [Privacy](https://glp1prices.co/legal/privacy) · [Terms](https://glp1prices.co/legal/terms)
- Questions or a wrong price: hello@glp1prices.co

GLP1Prices.co is run by O-mega Enterprise, Inc. It is not connected with any medicine maker. MIT license.
