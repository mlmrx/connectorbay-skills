---
name: topic-alerts-with-restraint
description: "Sorts incoming events into handle, draft, tell now or leave alone. Use when several things arrive at once or the agent is watching in the background. For example \"Handle what you can and do not bother me tonight\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Agent habits"
  kind: "essential"
  connectors: "inboxzero focusblock"
---

# Decide when to interrupt

Sorts incoming events into handle, draft, tell now or leave alone.

## When to use it

- "Handle what you can and do not bother me tonight"
- "Only interrupt me if it is urgent"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- The user's quiet hours and people who always matter

## Steps

1. Ask of each event: what happens if nobody acts tonight.
2. Handle small reversible jobs already allowed, such as checking a late parcel.
3. Prepare a draft for anything important but unclear and hold it.
4. Leave social messages for the user unless they asked for help.
5. Interrupt only for safety, money at risk, travel or a deadline before morning.
6. Group the rest into the next summary.
7. Stop at once if told to stop.

## Give back

One quiet summary: handled, drafted, waiting for you.

## Limits

- Never answer the user's boss or friends unasked.
- Silence is a valid result.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Inbox Zero**: Named email-triage methods (Inbox Zero, the 4 D's, batching) plus a decision tree for one email. MCP address `https://inboxzero.connectorbay.com/mcp`, no key needed
- **Focus Block**: Computed Pomodoro/deep-work/timebox schedules, plus honest explanations of focus techniques. MCP address `https://focusblock.connectorbay.com/mcp`, no key needed
