---
name: vet-mcp-server
description: "Checks an MCP server before connecting or installing it. Use when the user wants to add a connector or MCP server."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Developer"
  kind: "essential"
  connectors: "mcp-registry-scout"
---

# Vet an MCP server

Checks an MCP server before connecting or installing it.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Server name or address
- What data it will see

## Steps

1. Find it in the official registry.
2. Check owner, address, age and source link.
3. Check its packages for advisories.
4. List the access it wants.
5. Suggest the least access that works.

## Give back

Use, review first or do not use, with reasons.

## Limits

- This is not a code review.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **MCP Registry Scout**: Find MCP servers in the official registry and check the warning signs before you connect or install one. MCP address `https://mcp-registry-scout.connectorbay.com/mcp`, no key needed
