---
name: packing-list
description: "Creates a packing list for the weather, plans and luggage limit. Use when the user is about to pack."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Travel"
  kind: "essential"
  connectors: "packlist carryonchart"
---

# Make a packing list

Creates a packing list for the weather, plans and luggage limit.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Place
- Days
- Activities
- Bag limit

## Steps

1. Check the forecast close to departure.
2. Count outfits by laundry access.
3. Put documents, medicines and chargers first.
4. Check cabin rules for liquids and batteries.
5. Mark what to buy there.

## Give back

List by bag with counts.

## Limits

- Medicines go in hand luggage in original boxes.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Packlist**: A fully local travel packing-list generator and airline baggage-rule reference. MCP address `https://packlist.connectorbay.com/mcp`, no key needed
- **Carry-On Chart**: Real carry-on size and weight limits across 60 world airlines, plus a will-it-fit checker. MCP address `https://carryonchart.connectorbay.com/mcp`, no key needed
