---
name: flight-day-watch
description: "Handles the small jobs around a flight without being asked twice. Use when a flight is on the calendar for today or tomorrow. For example \"I fly tomorrow, keep an eye on it\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Routines and monitoring"
  kind: "essential"
  connectors: "flightrights layoverguide airspace"
---

# Look after a flight day

Handles the small jobs around a flight without being asked twice.

## When to use it

- "I fly tomorrow, keep an eye on it"
- "Is my flight on time and when should I leave"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Nothing, unless a detail is missing

## Steps

1. Read the flight from calendar or email and confirm the date and local time.
2. Check in, or offer to, when the window opens.
3. Work out when to leave from the user's actual location and traffic.
4. Check status, terminal and gate at three points: the night before, four hours before and leaving time.
5. Look for clashes with meetings that day.
6. If delayed or cancelled, bring two rebooking options with the news.
7. Stay quiet when nothing changes.

## Give back

At most three short messages: checked in, leave by, and any change.

## Limits

- No generic packing advice.
- Do not change or pay for anything without a yes.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Flight Rights**: A verified EU261 / US DOT / Canada APPR flight delay & cancellation compensation calculator. MCP address `https://flightrights.connectorbay.com/mcp`, no key needed
- **Layover Guide**: How much layover time you actually have, whether to leave the airport, and a few real transit-tour programs. MCP address `https://layoverguide.connectorbay.com/mcp`, no key needed
- **Airspace**: Airport weather decoded, FAA delays, runways and frequencies, live aircraft and flight tracking. MCP address `https://airspace.connectorbay.com/mcp`, no key needed
