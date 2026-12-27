---
name: send-later
description: "Holds an approved message and sends it at a sensible time. Use when the user writes at night or wants a message to land later."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Inbox and messages"
  kind: "essential"
  connectors: "tempo meetzone"
---

# Send at the right moment

Holds an approved message and sends it at a sensible time.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Send time or let the agent pick

## Steps

1. Get approval on the final text and recipient.
2. Work out the recipient's time zone and working hours.
3. Avoid weekends and holidays there.
4. Re-read before sending in case a new reply changed things.
5. Hold and ask if it did.
6. Send and confirm.

## Give back

Scheduled time in both time zones, then sent.

## Limits

- Never change approved wording.
- Cancel instantly when asked.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Tempo**: Time zones, meeting slots, holidays and business days: exactly. MCP address `https://tempo.connectorbay.com/mcp`, no key needed
- **Meeting Fairness**: Is this meeting time actually fair across your distributed team? Rotate it if it isn't. MCP address `https://meetzone.connectorbay.com/mcp`, no key needed
