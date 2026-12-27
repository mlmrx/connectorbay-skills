---
name: time-zone-helper
description: "Converts times and warns about clock changes and date lines. Use when the user asks what time it is somewhere or when a call is locally."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Calendar and meetings"
  kind: "essential"
  connectors: "tempo meetzone"
---

# Work across time zones

Converts times and warns about clock changes and date lines.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Cities rather than abbreviations

## Steps

1. Use the city's zone, because abbreviations such as CST are ambiguous.
2. State the date in both places.
3. Check whether clocks change before the event.
4. Give the overlap of working hours.
5. Repeat the final time in one line for copying.

## Give back

Local times for each place with weekday.

## Limits

- Never assume the offset stays the same across seasons.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Tempo**: Time zones, meeting slots, holidays and business days: exactly. MCP address `https://tempo.connectorbay.com/mcp`, no key needed
- **Meeting Fairness**: Is this meeting time actually fair across your distributed team? Rotate it if it isn't. MCP address `https://meetzone.connectorbay.com/mcp`, no key needed
