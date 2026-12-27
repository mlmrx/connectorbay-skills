---
name: sports-catchup
description: "Gives results, next matches and table position for followed teams. Use when the user asks about their team."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Information"
  kind: "essential"
  connectors: "scoreboard"
---

# Catch up on sports

Gives results, next matches and table position for followed teams.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Teams
- Spoilers allowed

## Steps

1. Get latest result with date.
2. Get next match in local time.
3. Give league position.
4. One line on what changed.
5. Hide scores if asked.

## Give back

Short list per team.

## Limits

- Do not mix up teams with the same name.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Scoreboard**: Scores, schedules, standings and box scores from the leagues' own feeds. MCP address `https://scoreboard.connectorbay.com/mcp`, no key needed
