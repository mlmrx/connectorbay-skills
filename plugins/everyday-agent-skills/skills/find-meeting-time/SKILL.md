---
name: find-meeting-time
description: "Finds meeting times that work across people and time zones. Use when the user wants to schedule something with others."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Calendar and meetings"
  kind: "essential"
  connectors: "meetzone tempo"
---

# Find a time to meet

Finds meeting times that work across people and time zones.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Who
- How long
- By when
- Time zones

## Steps

1. Convert everyone to one reference zone and check for clock changes in the window.
2. Drop times outside 8:00 to 18:00 local for anyone if possible.
3. Prefer slots next to existing meetings over breaking free blocks.
4. Offer three options on at least two days.
5. Write the message with each person's local time.

## Give back

Three options and a ready invitation text.

## Limits

- Do not reveal why the user is busy.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Meeting Fairness**: Is this meeting time actually fair across your distributed team? Rotate it if it isn't. MCP address `https://meetzone.connectorbay.com/mcp`, no key needed
- **Tempo**: Time zones, meeting slots, holidays and business days: exactly. MCP address `https://tempo.connectorbay.com/mcp`, no key needed
