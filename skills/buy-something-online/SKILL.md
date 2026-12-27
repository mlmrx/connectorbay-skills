---
name: buy-something-online
description: "Takes one purchase from request to order with a stop before payment. Use when the user names something and asks to buy it. For example \"Buy me a phone charger\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Shopping"
  kind: "essential"
  connectors: "sellercheck fakespotter returnship"
---

# Buy a product online

Takes one purchase from request to order with a stop before payment.

## When to use it

- "Buy me a phone charger"
- "Order a kettle under 40"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Must-haves, top price and needed-by date

## Steps

1. Turn the request into must-haves and nice-to-haves.
2. Compare three real options with total delivered cost.
3. Check seller, returns and warranty.
4. Recommend one.
5. Put it in the basket and check size, colour and quantity.
6. Show everything with the total and wait.
7. Pay with the saved method only after a yes.
8. Save order number and return deadline.

## Give back

Order number, total, arrival date and last return date.

## Limits

- Stop if the total is higher than agreed.
- Do not create accounts or accept marketing without asking.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Seller Check**: Marketplace seller-reputation red flags, a computed risk score, and where this stops (not products, not sites). MCP address `https://sellercheck.connectorbay.com/mcp`, no key needed
- **Fake Spotter**: Counterfeit-product red flags by category: hand-curated, educational. MCP address `https://fakespotter.connectorbay.com/mcp`, no key needed
- **Return Ship**: Is shipping it back even worth it? A cost estimate and a real keep/return/donate decision. MCP address `https://returnship.connectorbay.com/mcp`, no key needed
