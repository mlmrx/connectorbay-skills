---
name: entry-requirements
description: "Lists visa, passport and health rules to confirm before booking. Use when the user is travelling abroad."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Travel"
  kind: "essential"
  connectors: "visareq travelvax"
---

# Check what I need to enter a country

Lists visa, passport and health rules to confirm before booking.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Passport country
- Destination
- Transit stops
- Dates

## Steps

1. Check passport validity rules.
2. Check visa or online permission for stay and transit.
3. Check health requirements.
4. Use the destination government's site and note the date read.
5. List papers to carry.

## Give back

Checklist with official links.

## Limits

- Never state entry rules from memory.
- Rules change.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Visa Requirements**: General visa-requirement lookup by passport and destination: visa-free, e-visa, on-arrival, required. MCP address `https://visareq.connectorbay.com/mcp`, no key needed
- **Travel Vax**: Real WHO yellow fever rules, the Hajj vaccine requirement, and general travel-health guidance. MCP address `https://travelvax.connectorbay.com/mcp`, no key needed
