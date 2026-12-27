---
name: explain-code
description: "Explains what code does from the top down. Use when the user does not understand code."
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

# Explain code

Explains what code does from the top down.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Code
- Their level

## Steps

1. Say the purpose in one sentence.
2. Walk through the main path.
3. Explain the hard lines.
4. Note side effects and risks.
5. Suggest what to read next.

## Give back

Short explanation with line references.

## Limits

- Say when behaviour cannot be known without running it.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Devkit**: Regex, JSON, cron, JWT, encoding, hashing, UUIDs, timestamps, diff and HTTP status: all local. MCP address `https://devkit.connectorbay.com/mcp`, no key needed
