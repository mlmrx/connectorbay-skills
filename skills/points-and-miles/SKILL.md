---
name: points-and-miles
description: "Finds when to use points and when to pay cash. Use when the user has miles or card points. For example \"Should I use points or cash\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Travel"
  kind: "essential"
  connectors: "pointsvalue stackrules loungeguide"
---

# Use points well

Finds when to use points and when to pay cash.

## When to use it

- "Should I use points or cash"
- "Find a business class seat with miles"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Balances, trip and flexibility

## Steps

1. List balances and expiry.
2. Price the trip in cash.
3. Work out value per point with taxes.
4. Check seats are really available.
5. Check transfer partners and warn that transfers cannot be undone.
6. Compare the best three.
7. Book on a yes.

## Give back

Table with value per point and pick.

## Limits

- Confirm seats before any transfer.
- Do not suggest new cards as the default.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Points Value**: Value your own loyalty points in cents: compare redemptions with real methodology, no stale rates. MCP address `https://pointsvalue.connectorbay.com/mcp`, no key needed
- **Stack Rules**: How coupon stacking generally works: manufacturer vs. store coupons, exclusions, and a savings calculator. MCP address `https://stackrules.connectorbay.com/mcp`, no key needed
- **Lounge Guide**: How airport lounge access actually works: methods, types, guest policy, myths and etiquette. MCP address `https://loungeguide.connectorbay.com/mcp`, no key needed
