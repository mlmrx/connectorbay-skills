---
name: log-payments-to-sheet
description: "Reads payment emails and adds one clean row for each. Use when the user wants receipts, invoices or payments recorded. For example \"Put my receipts in the spreadsheet\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Money"
  kind: "essential"
  connectors: "receiptkeep"
---

# Log payments to a spreadsheet

Reads payment emails and adds one clean row for each.

## When to use it

- "Put my receipts in the spreadsheet"
- "Log these payments"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Which sheet and columns
- Start date

## Steps

1. Search for receipts and payment notices since the last entry.
2. Read date, payee, amount, currency, method and category.
3. Skip anything already there by matching date, amount and payee.
4. Add new rows in date order.
5. Mark unclear ones for review instead of guessing.
6. Total the new rows and compare with the emails found.

## Give back

Rows added, total and a short list to check.

## Limits

- Add rows only, never change old ones.
- Refunds go in as negative amounts.
- Leave out card numbers.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Receipt Keep**: Categorize receipts, compute keep-until dates for warranties and returns, and file taxes on time. MCP address `https://receiptkeep.connectorbay.com/mcp`, no key needed
