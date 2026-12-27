---
name: spending-review
description: "Finds what changed in spending and which charges need a question. Use when the user shares a statement or asks why they spent so much."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Money"
  kind: "essential"
  connectors: "subtracker"
---

# Review my spending

Finds what changed in spending and which charges need a question.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Period to compare

## Steps

1. Group charges by merchant and category.
2. Compare with the previous period.
3. List duplicates, unknown merchants and price rises.
4. Show the five biggest changes.
5. Suggest two changes with the yearly effect.

## Give back

Five changes, charges to check, two suggestions.

## Limits

- Mask account numbers.
- Do not call a charge fraud without the user checking.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Subtracker**: Subscription spend by category, cost-per-use, and cancellation-savings projections: all local. MCP address `https://subtracker.connectorbay.com/mcp`, no key needed
