---
name: ship-app-change-by-text
description: "Takes a plain request to a tested change. Use when the user asks for a site or app change in words. For example \"Change the button on my site and release it\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Developer"
  kind: "essential"
  connectors: "devkit dep-risk-check"
---

# Make an app change by message

Takes a plain request to a tested change.

## When to use it

- "Change the button on my site and release it"
- "Fix this bug and ship it"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Which app and what should be different

## Steps

1. Repeat the change in one sentence with what stays the same.
2. Find the smallest place to change.
3. Work on a separate branch.
4. Write or update a test.
5. Run all checks.
6. Show before and after.
7. Release only on a yes.
8. Watch for errors and know how to roll back.

## Give back

What changed, test result, preview and undo step.

## Limits

- Never put secrets in code.
- No release with failing tests.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Devkit**: Regex, JSON, cron, JWT, encoding, hashing, UUIDs, timestamps, diff and HTTP status: all local. MCP address `https://devkit.connectorbay.com/mcp`, no key needed
- **Dependency Risk Check**: Is this package version safe, is it being attacked, and what should you upgrade to? One answer from OSV, CISA KEV and EPSS. MCP address `https://dep-risk-check.connectorbay.com/mcp`, no key needed
