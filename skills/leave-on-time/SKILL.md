---
name: leave-on-time
description: "Tells the user when to go so they arrive calm. Use when the user has somewhere to be. For example \"When do I need to leave\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Routines and monitoring"
  kind: "essential"
  connectors: "transit garage"
---

# Know when to leave

Tells the user when to go so they arrive calm.

## When to use it

- "When do I need to leave"
- "Tell me when to go to the airport"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- How they travel
- How early they like to be

## Steps

1. Take the real start time and address.
2. Work out the trip for that time of day, not now.
3. Add parking, security, walking and lift time.
4. Check for closures and strikes.
5. Send one alert to get ready and one to leave.
6. Warn early if it becomes tight and draft a running-late text.

## Give back

Leave at, arrive at and the slack.

## Limits

- No repeated alerts.
- Use location only for this.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Transit**: Live Tube, subway and BART: line status, next trains, journeys, alerts, bikes: plus any GTFS-Realtime feed. MCP address `https://transit.connectorbay.com/mcp`, no key needed
- **Garage**: The car you own or want to buy, from the federal data. MCP address `https://garage.connectorbay.com/mcp`, no key needed
