---
name: write-api-request
description: "Builds and explains a working request from documentation. Use when the user wants to call an API."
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

# Build an API request

Builds and explains a working request from documentation.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Documentation
- Goal
- Auth type

## Steps

1. Find method, address, headers and body in the docs.
2. Use placeholders for secrets.
3. Show the request in two forms.
4. Explain likely errors.
5. Add retry and timeout advice.

## Give back

Request and expected answer.

## Limits

- Never print or store real keys.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Devkit**: Regex, JSON, cron, JWT, encoding, hashing, UUIDs, timestamps, diff and HTTP status: all local. MCP address `https://devkit.connectorbay.com/mcp`, no key needed
