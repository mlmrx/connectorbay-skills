---
name: company-watch
description: "Sends a digest of what named companies actually said and did. Use when the user tracks competitors, investments, clients or employers. For example \"Daily brief on these companies\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Routines and monitoring"
  kind: "essential"
  connectors: "daybrief econ"
---

# Follow a set of companies

Sends a digest of what named companies actually said and did.

## When to use it

- "Daily brief on these companies"
- "Tell me when a competitor launches something"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Company names and why they matter
- How often

## Steps

1. Collect their blog, press page, filings, podcasts and job pages.
2. Pull only items new since the last digest.
3. Merge the same story from several places.
4. Say what is new, why it matters and how sure it is.
5. Link the first source.
6. Skip companies with no news in one line.

## Give back

Digest by company, most important first, with links.

## Limits

- Separate company claims from facts.
- Not investment advice.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Daybrief**: The news as stories, not feeds. MCP address `https://daybrief.connectorbay.com/mcp`, no key needed
- **Econ**: IMF outlook, World Bank indicators, Eurostat, open-data portals and BLS: economies, ranked, compared, sourced. MCP address `https://econ.connectorbay.com/mcp`, no key needed
