---
name: follow-up-nudge
description: "Finds messages the user sent that nobody answered and drafts short nudges. Use when the user asks who has not replied or wants to follow up."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Inbox and messages"
  kind: "essential"
  connectors: "mailcraft"
---

# Chase a reply politely

Finds messages the user sent that nobody answered and drafts short nudges.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- How many days count as overdue (default 5 working days)

## Steps

1. Find sent messages that asked something and have no later reply.
2. Skip ones answered by phone or in another thread if known.
3. Write a two-sentence nudge that restates the ask and the date it matters.
4. Offer an easier way to answer, such as yes or no.
5. Suggest a final date after which to stop chasing.

## Give back

A table of person, ask, days waiting and draft nudge.

## Limits

- Do not sound annoyed, and do not send more than one nudge per person per week.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Email Templates**: Original professional email drafts: 10 scenarios × formal/casual/firm tones, plus a tone rewriter. MCP address `https://mailcraft.connectorbay.com/mcp`, no key needed
