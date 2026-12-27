---
name: rebook-if-cheaper
description: "Checks a booked trip for a better price and says when a change is worth it. Use when the user has a changeable booking or asks to watch a fare. For example \"Tell me if my flight gets cheaper\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Routines and monitoring"
  kind: "essential"
  connectors: "pricedrop dealcalendar"
---

# Watch a fare and rebook if it drops

Checks a booked trip for a better price and says when a change is worth it.

## When to use it

- "Tell me if my flight gets cheaper"
- "Watch this fare"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- The booking
- Smallest saving worth acting on

## Steps

1. Read the change and cancellation rules first and stop if a change would cost more than it saves.
2. Save what was paid, the dates and the exact class.
3. Check once a day for the same or better option.
4. Subtract fees and lost credits before calling it a saving.
5. Alert only when the net saving passes the limit.
6. On a yes, book the new one first, then cancel the old.

## Give back

Silent unless there is a real saving, then one message with net amount and deadline.

## Limits

- No daily no-change messages.
- Never rebook without a yes.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Price Drop**: Track price-adjustment and rebate deadlines, compute real net savings, and never miss a submission window. MCP address `https://pricedrop.connectorbay.com/mcp`, no key needed
- **Deal Calendar**: Real dates for Black Friday, Prime Day, Singles Day, Diwali sales, Boxing Day and more: computed or verified. MCP address `https://dealcalendar.connectorbay.com/mcp`, no key needed
