---
name: event-from-text
description: "Extracts date, time, place and details from a message, ticket or poster into an event. Use when the user forwards an invitation, ticket or screenshot."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Calendar and meetings"
  kind: "essential"
  connectors: "tempo"
---

# Make a calendar event from text

Extracts date, time, place and details from a message, ticket or poster into an event.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Which calendar

## Steps

1. Read the date with its year and time zone.
2. Compute the weekday and compare it with any weekday printed.
3. Add address, booking reference and doors time.
4. Add travel time as a separate block.
5. Show the event before saving it.

## Give back

One event to confirm, with doubts marked.

## Limits

- If weekday and date disagree, ask instead of choosing.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Tempo**: Time zones, meeting slots, holidays and business days: exactly. MCP address `https://tempo.connectorbay.com/mcp`, no key needed
