---
name: fix-risky-dependencies
description: "Finds vulnerable packages and plans upgrades by urgency. Use when the user shares a lockfile or asks if packages are safe."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Developer"
  kind: "essential"
  connectors: "dep-risk-check"
---

# Fix risky dependencies

Finds vulnerable packages and plans upgrades by urgency.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Lockfile or package list

## Steps

1. Call the manifest check with the whole file.
2. Handle malicious packages first, then exploited ones, then severe ones.
3. Read the changelog for major upgrades.
4. Upgrade one group at a time and run tests.
5. Check again after.

## Give back

Upgrade plan by urgency.

## Limits

- Say no known issues, never safe.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Dependency Risk Check**: Is this package version safe, is it being attacked, and what should you upgrade to? One answer from OSV, CISA KEV and EPSS. MCP address `https://dep-risk-check.connectorbay.com/mcp`, no key needed
