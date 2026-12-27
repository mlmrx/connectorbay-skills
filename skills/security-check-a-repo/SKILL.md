---
name: security-check-a-repo
description: "Finds and confirms problems before reporting them. Use when the user wants a check of code they own or use. For example \"Audit this repo for vulnerabilities\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Developer"
  kind: "essential"
  connectors: "dep-risk-check eol-watch"
---

# Look for real security problems

Finds and confirms problems before reporting them.

## When to use it

- "Audit this repo for vulnerabilities"
- "Is my code secure"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Repository and permission

## Steps

1. Confirm the scope.
2. Check dependencies, secrets, access checks and input handling.
3. Read the code around each hit.
4. Prove it safely on a local copy.
5. Drop what cannot be reached.
6. Rate by effect.
7. Suggest the fix.
8. Write a private report to the maintainer.

## Give back

Confirmed problems with place, effect and fix.

## Limits

- Only with permission.
- Never test live systems of others.
- Report privately first.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Dependency Risk Check**: Is this package version safe, is it being attacked, and what should you upgrade to? One answer from OSV, CISA KEV and EPSS. MCP address `https://dep-risk-check.connectorbay.com/mcp`, no key needed
- **End-of-Life Watch**: Which parts of your tech stack are out of support, or soon will be, and what to move to. MCP address `https://eol-watch.connectorbay.com/mcp`, no key needed
