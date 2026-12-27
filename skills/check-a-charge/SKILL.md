---
name: check-a-charge
description: "Identifies an unknown card charge and says what to do. Use when the user does not recognize a transaction."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Money"
  kind: "essential"
  connectors: "scamshield"
---

# Work out a strange charge

Identifies an unknown card charge and says what to do.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Text on the statement
- Amount
- Date

## Steps

1. Search the merchant text as printed, since billing names differ from shop names.
2. Compare with receipts, trials and family purchases.
3. Check for small test charges before it.
4. If still unknown, tell the user to call the number on the card.
5. List what to say and ask for.

## Give back

Likely source and confidence, then next step.

## Limits

- Never ask for the full card number or a one-time code.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Scam Shield**: Online-shopping scam red flags: checkout tells, payment safety, fake storefronts. MCP address `https://scamshield.connectorbay.com/mcp`, no key needed
