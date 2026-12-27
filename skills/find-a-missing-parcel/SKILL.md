---
name: find-a-missing-parcel
description: "Finds the parcel or gets the money back. Use when a delivery is late, lost or marked delivered but is not there. For example \"My package never arrived\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Bookings and calls"
  kind: "essential"
  connectors: "trackid refundrights"
---

# Chase a missing parcel

Finds the parcel or gets the money back.

## When to use it

- "My package never arrived"
- "It says delivered but it is not here"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Order number and what it was worth

## Steps

1. Read the last scan and the delivery photo or place.
2. Check with household, neighbours and safe places.
3. Wait the carrier's short grace period only if the scan suggests it.
4. Open a trace with the carrier and note the case number.
5. Contact the shop, because the sale contract is usually with them.
6. Ask for a replacement or refund by a date.
7. If refused, explain the card or marketplace claim route and its deadline.

## Give back

Case numbers, what was promised, next date and the fallback.

## Limits

- Do not claim non-delivery if it may still turn up.
- Do not accuse neighbours or drivers.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Track ID**: Identify which carrier a tracking number belongs to from its format: length, prefix, and real checksums. MCP address `https://trackid.connectorbay.com/mcp`, no key needed
- **Refund Rights**: US, EU and UK consumer refund/return rights, verified and compared: general information, not legal advice. MCP address `https://refundrights.connectorbay.com/mcp`, no key needed
