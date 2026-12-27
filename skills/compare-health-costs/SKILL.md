---
name: compare-health-costs
description: "Gets a price before a planned visit, test or medicine. Use when the user is worried about medical cost."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Health and wellbeing"
  kind: "essential"
  connectors: "meds claimkit"
---

# Find the cost before care

Gets a price before a planned visit, test or medicine.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Procedure name or code
- Insurance

## Steps

1. Ask the clinic for the code and a written estimate.
2. Ask the insurer what is covered and what is left to pay.
3. Check that everyone involved is in network.
4. Compare two or three places.
5. Ask about cash price, help and payment plan.
6. Save names and reference numbers.

## Give back

Table of price, share to pay and questions.

## Limits

- Never suggest delaying urgent care for cost.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Meds**: Drug facts from the FDA label, not from memory. MCP address `https://meds.connectorbay.com/mcp`, no key needed
- **ClaimKit**: Claim-filing checklists, denial reasons, and an appeal guide with a real deadline calculator. MCP address `https://claimkit.connectorbay.com/mcp`, no key needed
