---
name: check-a-supplier
description: "Checks a company before paying or signing. Use when the user deals with a new supplier."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Small business"
  kind: "essential"
  connectors: "us-smb vendorrisk no-company-check"
---

# Check a new supplier

Checks a company before paying or signing.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Company name
- Number
- Country
- Website

## Steps

1. Look up the official register.
2. Compare name, address and bank country with the invoice.
3. Check tax or VAT number.
4. Look for recent changes.
5. Suggest a small first order.

## Give back

Matches, mismatches and unknowns.

## Limits

- A register match is not proof of honesty.
- Confirm bank details by phone.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **US Small Business Hub**: One endpoint for a US small business: what is due, what changed, am I over the line, first hire, vendor, sales tax nexus, funding and late-deposit. MCP address `https://us-smb.connectorbay.com/mcp`, no key needed
- **VendorRisk**: A weighted vendor/third-party risk-scoring framework -- five categories, a real composite score, and a due-diligence escalation map. MCP address `https://vendorrisk.connectorbay.com/mcp`, no key needed
- **Norway Company Check**: Looks up a Norwegian organisation in the Bronnoysund open register: form, status flags, industry code, employees band, VAT-register flag and a. MCP address `https://no-company-check.connectorbay.com/mcp`, no key needed
