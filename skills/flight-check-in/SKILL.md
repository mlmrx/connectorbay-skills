---
name: flight-check-in
description: "Finds the booking, checks in when the window opens and delivers the pass. Use when a flight is coming up or the user asks to check in. For example \"Check me in for tomorrow's flight\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Bookings and calls"
  kind: "essential"
  connectors: "layoverguide"
---

# Check in and get the boarding pass

Finds the booking, checks in when the window opens and delivers the pass.

## When to use it

- "Check me in for tomorrow's flight"
- "Send me my boarding pass"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Permission to use travel document details for this check-in

## Steps

1. Find the confirmation in email or calendar and read the airline, code, name and departure time.
2. Work out when check-in opens in the departure airport's time zone and set a reminder for that minute.
3. Open the airline's own site or app.
4. Enter only the details it asks for.
5. Keep the seat the user chose, or move to their usual preference if it is free.
6. Decline paid extras unless told otherwise.
7. Save the boarding pass and send it with gate, seat and boarding time.

## Give back

Boarding pass, seat, terminal, gate if known, and when to leave.

## Limits

- Do not accept the dangerous goods statement without asking the user to confirm it.
- Do not pay for a seat without a yes.
- If the airline needs a document check at the desk, say so clearly.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Layover Guide**: How much layover time you actually have, whether to leave the airport, and a few real transit-tour programs. MCP address `https://layoverguide.connectorbay.com/mcp`, no key needed
