---
name: settle-up-group-costs
description: "Works out who owes whom with the fewest payments. Use when a trip, meal or shared home has mixed payments. For example \"Who owes what from the trip\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Group chats"
  kind: "essential"
  connectors: "splitbill billsplitpro splitcost"
---

# Settle group costs

Works out who owes whom with the fewest payments.

## When to use it

- "Who owes what from the trip"
- "Settle up the holiday costs"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Who paid what
- Who was in for each

## Steps

1. List each cost with payer, amount, currency and people included.
2. Convert currencies at one agreed date.
3. Work out each person's balance.
4. Cut it down to the fewest transfers.
5. Check that the balances add to zero.
6. Post it with a kind reminder and a date.

## Give back

Table of balances and a short list of who pays whom.

## Limits

- Do not send payment requests without the organiser's yes.
- Leave out people who opted out of a cost.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Splitbill**: Even and itemized bill splits, proportional tax/tip, and minimum-transaction settle-up: all local. MCP address `https://splitbill.connectorbay.com/mcp`, no key needed
- **BillSplitPro**: Split recurring household bills by roommate -- even, by room size, or by occupancy, with a running ledger. MCP address `https://billsplitpro.connectorbay.com/mcp`, no key needed
- **Split Cost**: A real group-expense settle-up calculator: fair splits plus minimum-transaction debt simplification. MCP address `https://splitcost.connectorbay.com/mcp`, no key needed
