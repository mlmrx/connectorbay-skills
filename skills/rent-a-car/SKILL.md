---
name: rent-a-car
description: "Finds a rental with the true total and no surprise at the desk. Use when the user needs a hire car. For example \"Rent me a car at the airport\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Bookings and calls"
  kind: "essential"
  connectors: "roadtripkit insureglossary"
---

# Rent a car

Finds a rental with the true total and no surprise at the desk.

## When to use it

- "Rent me a car at the airport"
- "I need a van for the weekend"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Pick-up and return place and time
- Driver age and licence country
- Car size and price cap

## Steps

1. Search by total price with taxes, airport fee and young-driver fee.
2. Check what card and deposit the desk needs.
3. Check fuel policy, mileage limit and return hours.
4. Check what the user's own card or insurance covers before pricing extra cover.
5. Offer the best and one cheaper off-airport option.
6. Confirm and book on a yes.
7. Add desk address and documents to the calendar event.

## Give back

Confirmation number, total, deposit, fuel rule and what to bring.

## Limits

- Do not tell the user they are insured, only what their policy says.
- Decline extras by default and say so.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Road Trip Kit**: A platform-agnostic road-trip and overlanding planning reference with real driving/fuel/budget calculators. MCP address `https://roadtripkit.connectorbay.com/mcp`, no key needed
- **InsureGlossary**: 48-term insurance glossary, a real out-of-pocket cost calculator, and a policy-type comparison. MCP address `https://insureglossary.connectorbay.com/mcp`, no key needed
