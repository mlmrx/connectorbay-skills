---
name: invoice-writer
description: "Prepares an invoice with every required field. Use when the user must bill a client."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Small business"
  kind: "essential"
  connectors: "invoicecraft invoiceterm"
---

# Write an invoice

Prepares an invoice with every required field.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Seller
- Buyer
- Items
- Country

## Steps

1. Check what the country requires on an invoice.
2. Number it in sequence.
3. Compute tax and totals and check them.
4. Give due date and payment details.
5. Write the covering message.

## Give back

Invoice text and a check of totals.

## Limits

- Confirm bank details with the user by another route before sending.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Invoicecraft**: Line-item invoices with computed tax, discount, and due dates from real payment-terms presets. MCP address `https://invoicecraft.connectorbay.com/mcp`, no key needed
- **Invoiceterm**: Net 30/60/90, 2/10 net 30 economics, late-fee accrual, and milestone billing: with real math. MCP address `https://invoiceterm.connectorbay.com/mcp`, no key needed
