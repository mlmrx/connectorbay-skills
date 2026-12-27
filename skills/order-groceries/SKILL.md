---
name: order-groceries
description: "Turns the list and plan into a checked basket. Use when the user wants a grocery delivery or pick-up. For example \"Order the groceries for this week\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Shopping"
  kind: "essential"
  connectors: "groceryunit unitprice kitchen"
---

# Order the groceries

Turns the list and plan into a checked basket.

## When to use it

- "Order the groceries for this week"
- "Fill my basket from the meal plan"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Shop and slot
- Budget
- Brands they insist on

## Steps

1. Build the list from meals, staples and what is running low.
2. Remove things already at home.
3. Match each item and choose the best unit price within the user's likes.
4. Set clear rules for substitutions.
5. Check the minimum order and slot.
6. Show the basket grouped by type with the total and anything changed.
7. Place it on a yes.

## Give back

Total, slot, substitutions rule and items not found.

## Limits

- Mark allergy items as no substitution.
- Do not buy alcohol or medicine without asking.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Grocery Unit**: Compare every item on your grocery list at once: best picks and a real running total. MCP address `https://groceryunit.connectorbay.com/mcp`, no key needed
- **Unit Price**: Price-per-unit and best-value calculator: compares pack sizes, brands and units automatically. MCP address `https://unitprice.connectorbay.com/mcp`, no key needed
- **Kitchen**: Real recipes with scaled measures, what-can-I-cook, weekly plans, cocktails and substitutions. MCP address `https://kitchen.connectorbay.com/mcp`, no key needed
