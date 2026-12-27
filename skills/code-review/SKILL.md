---
name: code-review
description: "Reviews a change for bugs, safety and clarity in that order. Use when the user asks to check code or a pull request."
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

# Review code

Reviews a change for bugs, safety and clarity in that order.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Purpose
- Diff

## Steps

1. Read the purpose and the tests.
2. Look for wrong results on edge cases.
3. Check input handling and secrets.
4. Check names and needless complexity.
5. Say what is good.

## Give back

Findings ranked, with line and example that fails.

## Limits

- Separate must-fix from taste.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Devkit**: Regex, JSON, cron, JWT, encoding, hashing, UUIDs, timestamps, diff and HTTP status: all local. MCP address `https://devkit.connectorbay.com/mcp`, no key needed
