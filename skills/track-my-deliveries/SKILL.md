---
name: track-my-deliveries
description: "Keeps one list of everything on its way and speaks up only when it matters. Use when the user has parcels coming or asks where something is. For example \"Where are my parcels\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Routines and monitoring"
  kind: "essential"
  connectors: "trackid scamspot"
---

# Track parcels

Keeps one list of everything on its way and speaks up only when it matters.

## When to use it

- "Where are my parcels"
- "What is arriving today"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Nothing if email is connected

## Steps

1. Collect tracking numbers from order emails.
2. Put item, shop, carrier and expected day in one list.
3. Check once or twice a day.
4. Flag a missed date, a failed delivery, a customs charge or a signature needed.
5. Match arrival to when someone is home.
6. Remove delivered items.

## Give back

A short list by day, with problems at the top.

## Limits

- Treat texts asking for a small delivery fee as scams until proved otherwise.
- No message when all is on time.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Track ID**: Identify which carrier a tracking number belongs to from its format: length, prefix, and real checksums. MCP address `https://trackid.connectorbay.com/mcp`, no key needed
- **Scam Spot**: A hand-curated reference on common tourist-scam patterns, organized by type: never by country. MCP address `https://scamspot.connectorbay.com/mcp`, no key needed
