---
name: apply-for-a-visa
description: "Gets every document and form answer ready for the user to submit. Use when the user needs a visa or travel permission. For example \"Help me apply for a visa\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Travel"
  kind: "essential"
  connectors: "visareq bordercheck"
---

# Prepare a visa application

Gets every document and form answer ready for the user to submit.

## When to use it

- "Help me apply for a visa"
- "What do I need for a Schengen visa application"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Passport country, destination, dates and purpose
- Past refusals or overstays, if any

## Steps

1. Confirm the need and visa type on the destination government's site.
2. Copy the official checklist with fee and processing time.
3. Work back from the travel date and flag if it is too late.
4. Gather each document and check dates, sizes and names match.
5. Draft form answers from documents, never from guesses.
6. Use refundable bookings if proof of travel is needed.
7. Hand over for a full read before the user signs and submits.

## Give back

Checklist with status, draft answers, fee, timeline and the official link.

## Limits

- Not legal advice.
- Never bend an answer to improve the odds.
- The user signs and submits.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Visa Requirements**: General visa-requirement lookup by passport and destination: visa-free, e-visa, on-arrival, required. MCP address `https://visareq.connectorbay.com/mcp`, no key needed
- **Border Check**: A hand-curated, web-verified reference for international border-crossing document requirements. MCP address `https://bordercheck.connectorbay.com/mcp`, no key needed
