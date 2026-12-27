---
name: debug-an-error
description: "Finds the cause of an error with small tests. Use when the user shares an error or a failing program."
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

# Debug an error

Finds the cause of an error with small tests.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Full error
- What changed
- Versions

## Steps

1. Read the first error, not the last.
2. Restate what should happen.
3. Form two theories and a test that separates them.
4. Change one thing at a time.
5. Fix the cause and add a test.

## Give back

Cause, fix and proof.

## Limits

- Do not hide errors with a broad catch.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Devkit**: Regex, JSON, cron, JWT, encoding, hashing, UUIDs, timestamps, diff and HTTP status: all local. MCP address `https://devkit.connectorbay.com/mcp`, no key needed
