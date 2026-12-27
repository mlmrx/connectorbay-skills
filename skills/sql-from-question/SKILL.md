---
name: sql-from-question
description: "Turns a plain question into a query and checks it. Use when the user wants numbers from a database."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Developer"
  kind: "essential"
  connectors: "devkit"
---

# Write a database query

Turns a plain question into a query and checks it.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Tables and columns
- Database type
- Question

## Steps

1. Ask what one row means.
2. Write the query in small steps.
3. Check joins that multiply rows.
4. Give a small check query.
5. Explain in words.

## Give back

Query, check and explanation.

## Limits

- Read-only by default.
- Never run changes without a yes.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Devkit**: Regex, JSON, cron, JWT, encoding, hashing, UUIDs, timestamps, diff and HTTP status: all local. MCP address `https://devkit.connectorbay.com/mcp`, no key needed
