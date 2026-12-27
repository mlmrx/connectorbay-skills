---
name: train-or-bus-ticket
description: "Gets the right ticket with the right restrictions. Use when the user wants to travel by rail or coach. For example \"Get me a train ticket to Boston\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Bookings and calls"
  kind: "essential"
  connectors: "transit"
---

# Book a train or bus

Gets the right ticket with the right restrictions.

## When to use it

- "Get me a train ticket to Boston"
- "What is the cheapest coach on Sunday"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Route, day and time
- Railcards, passes or discounts

## Steps

1. Compare fastest, cheapest and fewest changes.
2. Check whether the ticket is tied to one departure.
3. Allow realistic time for changes.
4. Check luggage, bike and seat reservation rules.
5. Confirm price and restrictions, then buy on a yes.
6. Save the ticket where it works without a signal.

## Give back

Ticket or code, platform if known, changes and what happens if a train is missed.

## Limits

- Say clearly when a cheap ticket cannot be changed or refunded.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Transit**: Live Tube, subway and BART: line status, next trains, journeys, alerts, bikes: plus any GTFS-Realtime feed. MCP address `https://transit.connectorbay.com/mcp`, no key needed
