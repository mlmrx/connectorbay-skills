---
name: shopping-list
description: "Builds a grocery list from meals, leaving out what is at home. Use when the user is going shopping or planning meals."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Shopping"
  kind: "essential"
  connectors: "groceryunit kitchen"
---

# Make a shopping list

Builds a grocery list from meals, leaving out what is at home.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Meals
- People
- What is already there

## Steps

1. Take ingredients from the meals and scale them.
2. Remove what is at home.
3. Combine the same items.
4. Group by shop section.
5. Mark items that can be swapped for cheaper ones.

## Give back

List by section with amounts.

## Limits

- Respect allergies stated by the user in every item.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Grocery Unit**: Compare every item on your grocery list at once: best picks and a real running total. MCP address `https://groceryunit.connectorbay.com/mcp`, no key needed
- **Kitchen**: Real recipes with scaled measures, what-can-I-cook, weekly plans, cocktails and substitutions. MCP address `https://kitchen.connectorbay.com/mcp`, no key needed
