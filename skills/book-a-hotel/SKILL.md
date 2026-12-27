---
name: book-a-hotel
description: "Finds, checks and books a hotel within a price cap and cancellation rule. Use when the user asks to book a room, a hotel or a stay. For example \"Book me a hotel near the station for Friday\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Bookings and calls"
  kind: "essential"
  connectors: "roomtype"
---

# Book a hotel stay

Finds, checks and books a hotel within a price cap and cancellation rule.

## When to use it

- "Book me a hotel near the station for Friday"
- "Find a room under 200 with free cancellation"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Town or area, dates and guests, if not already given
- Top price per night and whether that includes taxes
- Payment method to use, by name only

## Steps

1. Turn words like next Friday into full dates and repeat them back once.
2. Search with the exact dates, guests and area.
3. Drop any room over the cap once taxes and fees are added.
4. Open the rate details and read the cancellation deadline in the hotel's local time.
5. If nothing fits, say so and show the three nearest misses with what each one breaks.
6. Show hotel, room, dates, total and cancellation deadline and wait for a yes.
7. Book, then open the confirmation page or email and copy the number.

## Give back

Confirmation number, hotel, dates, total charged or due, and the last free-cancellation time.

## Limits

- Never call a rate refundable until the rate details say so.
- Never say booked without a confirmation number.
- Stop before paying if the total changed.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Room Type Glossary**: A hotel-brand-agnostic room-type and rate-plan glossary: BAR, BB/HB/AI, suite tiers, and more. MCP address `https://roomtype.connectorbay.com/mcp`, no key needed
