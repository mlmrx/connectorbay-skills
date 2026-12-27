---
name: check-my-bill
description: "Compares a bill with the contract, meter or visit. Use when a medical, energy, phone or repair bill looks wrong. For example \"This hospital bill looks wrong\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Money"
  kind: "essential"
  connectors: "claimkit invoicecraft"
---

# Check a bill for mistakes

Compares a bill with the contract, meter or visit.

## When to use it

- "This hospital bill looks wrong"
- "Why is my electric bill so high"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- The bill
- Contract, estimate or last bill

## Steps

1. Ask for an itemised bill if there is none.
2. Compare each line with what was agreed and received.
3. Look for doubles, wrong dates, wrong rates and services not used.
4. Compare with the last three bills.
5. Work out the correct total.
6. Draft a short query with line numbers.
7. Say what to pay while it is open.

## Give back

Lines to question, the likely right total and the message.

## Limits

- Do not tell the user to ignore a bill.
- Say what is a guess.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **ClaimKit**: Claim-filing checklists, denial reasons, and an appeal guide with a real deadline calculator. MCP address `https://claimkit.connectorbay.com/mcp`, no key needed
- **Invoicecraft**: Line-item invoices with computed tax, discount, and due dates from real payment-terms presets. MCP address `https://invoicecraft.connectorbay.com/mcp`, no key needed
