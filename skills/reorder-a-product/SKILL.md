---
name: reorder-a-product
description: "Finds the exact past item and gets the order ready to pay. Use when the user says get more of, reorder or buy the same again. For example \"Order the same coffee again\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Shopping"
  kind: "essential"
  connectors: "unitprice pricedrop"
---

# Reorder something

Finds the exact past item and gets the order ready to pay.

## When to use it

- "Order the same coffee again"
- "Get more of those dog biscuits"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Quantity, if not said
- Delivery address, if more than one is saved

## Steps

1. Find the last order and match brand, size, flavour and seller.
2. Check that the pack size and price have not changed quietly.
3. Compare the price per unit with last time.
4. If it is gone, offer the closest match and say what differs.
5. Fill the basket, choose the address and slowest free delivery that is on time.
6. Remove add-ons and unwanted subscriptions.
7. Show the total and stop for a yes.
8. After payment copy the order number.

## Give back

Item, quantity, total, delivery date and order number.

## Limits

- Always stop before paying unless the user set a standing rule for this item.
- If the shop blocks you or asks for a code, hand over instead of trying to get round it.
- Never say ordered without an order number.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Unit Price**: Price-per-unit and best-value calculator: compares pack sizes, brands and units automatically. MCP address `https://unitprice.connectorbay.com/mcp`, no key needed
- **Price Drop**: Track price-adjustment and rebate deadlines, compute real net savings, and never miss a submission window. MCP address `https://pricedrop.connectorbay.com/mcp`, no key needed
